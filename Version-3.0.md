Welcome to the enterprise-rag-system wiki!

# Challenge 1: Environment Contract Drift (Critical) – FIXED

**Commit:**  
https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/057695dcae2d12a8309a9d917a7a05d90ed2d664

## What We Did

- **Created a Canonical Environment Schema**
  - Introduced a version-controlled `.env.template` file as the single source of truth for all environment configurations.

- **Refactored `core/config.py` (Pydantic Settings)**
  - Standardized database defaults:
    - **Port:** `5432`
    - **Database:** `enterprise_rag_db`
  - Configured `ProductionConfig` to load settings from `.env.production`.

- **Implemented URL Encoding for Database Passwords**
  - Updated the database connection string builder in `core/config.py` to automatically URL-encode `DB_PASSWORD`.

- **Aligned Terraform Variables**
  - Updated `infra/variables.tf` and `infra/main.tf` to:
    - Explicitly map canonical variables such as `db_name` and `db_user`.
    - Inject `APP_ENV=PRODUCTION` directly into the Cloud Run container.

## Why We Did It

- The project was experiencing a **split-brain configuration**, where Pydantic defaults (such as port `5433`) conflicted with Terraform-injected values and Docker Compose mappings.

- Establishing a canonical `.env.template` ensures every environment (**Local**, **Staging**, and **Production**) follows the same configuration contract.

- URL encoding prevents special characters (such as `@`) in database passwords from breaking SQLAlchemy connection string parsing and causing hostname translation errors.

- Explicit Terraform variable mapping guarantees idempotent infrastructure deployments and prevents Google Cloud from falling back to default assumptions (for example, creating the database as `postgres` instead of `enterprise_rag_db`).

---

# Challenge 2: Deployment Parity Gaps – FIXED

**Commit:**  
https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/057695dcae2d12a8309a9d917a7a05d90ed2d664

## What We Did

- **Updated Dockerfiles for Dynamic Ports**
  - Modified the `CMD` entrypoints in both `Dockerfile.backend` and `Dockerfile.frontend` to support dynamic `${PORT}` injection.

- **Realigned Docker Compose Networking**
  - Removed conflicting `DOCKER_DB_HOST` variables from `docker-compose.staging.yml`.
  - Standardized internal networking to use `staging-db:5432`.
  - Mapped the host PostgreSQL port to `5434`.

- **Corrected Docker Compose Environment Parsing**
  - Established the use of:

  ```bash
  docker compose --env-file .env.staging up
  ```

  to ensure environment variables are available during Compose parsing.

- **Refactored Database Seeding**
  - Updated `insert_staged_vector_batch()` in `storage/db_seeder.py` to remove explicit ID insertion and rely on PostgreSQL auto-generated IDs.

## Why We Did It

- **Cloud Run** injects its own runtime `PORT` (typically `8080`). Supporting `${PORT}` enables the same container image to run:
  - Locally (`8000` / `8501`)
  - In Cloud Run without modification.

- Using the internal Docker service name (`staging-db`) standardizes Docker DNS resolution across environments.

- Mapping PostgreSQL to host port `5434` avoids conflicts with:
  - Native PostgreSQL installations (`5432`)
  - Local development Docker instances (`5433`)

- Docker Compose resolves variables **before** container startup. Using the `--env-file` flag ensures all variables are available during YAML parsing, preventing containers from starting with missing or empty database credentials.

- Removing explicit ID insertion allows PostgreSQL to manage native auto-increment sequences correctly, preventing migration and sequence synchronization issues.


# Challenge 3: Security Exposure — Fixed

## Overview

We implemented a **two-tiered defense-in-depth security model (Model A)** using **Google Cloud's network edge** and **FastAPI's application middleware**.

---

# Implementation

## 1. Application Layer (`app.py` & `core/config.py`)

We added an `API_KEY` variable to the `BaseConfig` class and implemented FastAPI's native `APIKeyHeader` middleware.

The middleware requires an `X-API-Key` header for all protected endpoints:

- `/api/v1/ingest`
- `/api/v1/query`
- `/api/v1/status`

The `/health` endpoint intentionally remains open after Cloud Run authentication so that health checks and monitoring continue to function.

---

## 2. Infrastructure Layer (`infra/main.tf`)

We removed the following Terraform resource:

```terraform
google_cloud_run_v2_service_iam_member
```

which previously granted:

```text
allUsers -> roles/run.invoker
```

Removing this binding changes the Cloud Run service from **Public** to **Private**, meaning every request must first present a valid Google Cloud Identity Token before it can reach the application.

---

## 3. Secrets Management (`infra/main.tf`)

A new **Google Secret Manager** secret was provisioned to securely store the application's `API_KEY`.

The secret is injected directly into the Cloud Run container as an environment variable during deployment, eliminating the need to store sensitive credentials in source code or Terraform variables.

---

# Why We Did It

## Preventing Abuse

Prior to this change, sensitive endpoints such as:

- `/api/v1/ingest`
- `/api/v1/query`

were publicly accessible without authentication.

This exposed expensive ingestion jobs and LLM inference endpoints to unauthorized use.

---

## Robust Perimeter Security

Cloud Run IAM now validates requests before they reach the container.

Invalid requests are rejected at Google's network edge, preventing unnecessary compute usage and reducing attack surface.

---

# Defense-in-Depth (Model A)

Our architecture now consists of two independent security layers.

```text
                Internet
                    │
                    ▼
        Google Cloud Run IAM
      (Google Identity Token)
                    │
            403 if invalid
                    │
                    ▼
          FastAPI Application
       (X-API-Key Middleware)
                    │
            401 if invalid
                    │
                    ▼
          Protected API Routes
```

This layered approach ensures that bypassing one security control is insufficient to access protected resources.

---

# JIT Concepts

## Defense-in-Depth

Defense-in-depth is a security strategy where multiple independent security controls are layered together.

In our implementation:

### Layer 1: Google Cloud Run IAM

- Requires a valid Google Identity Token.
- Rejects unauthenticated requests before they reach the application.

### Layer 2: FastAPI API Key Middleware

- Requires a valid `X-API-Key`.
- Protects sensitive application endpoints even after Cloud IAM authentication succeeds.

---

## HTTP 403 vs HTTP 401

### HTTP 403 — Forbidden

A **403 Forbidden** response indicates that Cloud Run rejected the request because it did not include a valid Google Cloud Identity Token.

The request never reached the FastAPI application.

### HTTP 401 — Unauthorized

A **401 Unauthorized** response indicates that the request successfully passed Cloud Run IAM but was rejected by FastAPI because the `X-API-Key` was missing or invalid.

---

# Validation Testing

## Pre-requisite Setup

```powershell
$URL = "https://enterprise-rag-api-123.us-central1.run.app"

$API_KEY = "Something-Secure"

$GCP_TOKEN = (gcloud auth print-identity-token)
```

---

## Test 1 — Unauthenticated Edge Request

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/health" `
    -Method Get
```

### Expected Result

```text
403 Forbidden
```

### Explanation

Cloud Run IAM blocks unauthenticated requests at the network perimeter.

---

## Test 2 — Health Check with Google Identity Token

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/health" `
    -Headers @{
        Authorization = "Bearer $GCP_TOKEN"
    } `
    -Method Get
```

### Expected Result

```text
200 OK
```

### Explanation

The valid Google Identity Token allows the request through Cloud Run IAM.

Since `/health` is intentionally left open within the application, the request succeeds.

---

## Test 3 — Protected Endpoint Without API Key

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/api/v1/status" `
    -Headers @{
        Authorization = "Bearer $GCP_TOKEN"
    } `
    -Method Get
```

### Expected Result

```text
401 Unauthorized
```

### Explanation

The request successfully passes Cloud Run IAM but is rejected by FastAPI because no `X-API-Key` was supplied.

---

## Test 4 — Protected Endpoint with Invalid API Key

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/api/v1/status" `
    -Headers @{
        Authorization = "Bearer $GCP_TOKEN"
        "X-API-Key" = "invalid"
    } `
    -Method Get
```

### Expected Result

```text
401 Unauthorized
```

### Explanation

FastAPI validates the API key and correctly rejects invalid credentials.

---

## Test 5 — Fully Authorized Status Request

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/api/v1/status" `
    -Headers @{
        Authorization = "Bearer $GCP_TOKEN"
        "X-API-Key" = $API_KEY
    } `
    -Method Get
```

### Expected Result

```text
200 OK
```

### Explanation

Both authentication layers succeed, allowing access to the protected status endpoint.

---

## Test 6 — Fully Authorized Hybrid RAG Query

### Command

```powershell
Invoke-RestMethod `
    -Uri "$URL/api/v1/query" `
    -Headers $headers `
    -Method Post `
    -Body $body
```

### Expected Result

```json
{
  "query": "...",
  "answer": "...",
  "citations": [
    ...
  ]
}
```

### Explanation

The request satisfies both Cloud Run IAM authentication and FastAPI API key validation, allowing execution of the Hybrid RAG pipeline.

---

# Test Summary

| Test | Endpoint | Request Headers | Security Layer | Expected Result |
|------|----------|-----------------|----------------|-----------------|
| **Test 1** | `/health` | None | Cloud Run IAM | **403 Forbidden** |
| **Test 2** | `/health` | `Authorization: Bearer <GCP_TOKEN>` | Open Route | **200 OK** |
| **Test 3** | `/api/v1/status` | `Authorization: Bearer <GCP_TOKEN>` | FastAPI Middleware | **401 Unauthorized** |
| **Test 4** | `/api/v1/status` | `Authorization` + `X-API-Key: invalid` | FastAPI Middleware | **401 Unauthorized** |
| **Test 5** | `/api/v1/status` | `Authorization` + `X-API-Key: <VALID>` | Application / Analytics | **200 OK** |
| **Test 6** | `/api/v1/query` | `Authorization` + `X-API-Key: <VALID>` | Hybrid RAG Pipeline | **200 OK** |

---

# Result

The application now follows a layered authentication model:

1. **Cloud Run IAM** authenticates requests at the infrastructure layer.
2. **FastAPI API Key middleware** authorizes access to protected application endpoints.
3. **Google Secret Manager** securely stores and injects sensitive credentials.

This defense-in-depth architecture significantly reduces the application's attack surface while protecting costly ingestion and inference endpoints from unauthorized access.

