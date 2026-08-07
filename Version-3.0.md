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

---
# Challenge 4: Reliability and Scalability Risks — FIXED

**Commit:**

- [1522bdb59b951c94e694d51badf4dd703e542ee2](https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/1522bdb59b951c94e694d51badf4dd703e542ee2)

---

## What We Did

### 1. Implemented Database Connection Pooling

We introduced `psycopg2.pool.ThreadedConnectionPool` in a new file:

```text
storage/db_pool.py
```

We then refactored:

```text
storage/analytics.py
storage/retriever.py
```

to use `try...finally` blocks so that database connections are safely checked out from the pool and returned after each operation.

### 2. Implemented Lazy Loading for the Embedding Model

We applied Python's `@property` lazy-loading pattern in:

```text
components/embedding_provider.py
```

The embedding model is now initialized only when the first inference request actually requires it.

---

## Why We Did It

### Prevent Database Exhaustion

Previously, the system opened a new database connection using:

```python
psycopg2.connect()
```

for every request.

Under heavy traffic, this could exhaust the PostgreSQL connection limit and cause database requests to fail.

Connection pooling solves this by maintaining a controlled pool of reusable connections.

### Reduce Cold-Start Latency

Previously, the heavy PyTorch and SentenceTransformer models were loaded synchronously during module import.

This resulted in:

- Slow server startup.
- Increased cold-start latency.
- High memory pressure during application initialization.
- Unnecessary resource allocation before the model was actually needed.

Lazy loading defers model initialization until the first inference request.

---

## Just-In-Time (JIT) Concepts

### Lazy Initialization (Deferred Loading)

**Lazy initialization** is the practice of delaying the creation of an object or calculation of a value until the exact moment it is first needed.

Benefits:

- Faster application startup.
- Reduced initial memory usage.
- Avoids unnecessary resource allocation.
- Reduces cold-start latency.

### Connection Pooling

**Connection pooling** maintains a warm pool of reusable database connections.

Instead of creating a new database connection for every HTTP request, the application:

1. Checks out an available connection from the pool.
2. Executes the database operation.
3. Returns the connection to the pool.
4. Uses `finally` to ensure the connection is returned even if an error occurs.

Benefits:

- Prevents database connection exhaustion.
- Limits the maximum number of active connections.
- Reduces connection establishment overhead.
- Improves performance under concurrent load.

---

# Challenge 5: Quality Assurance Deficit

**Commits:**

- [d83b467a2ee82ad02c15c182b0362d1651194b03](https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/d83b467a2ee82ad02c15c182b0362d1651194b03)
- [2ad6e4d1df7526a6a928d676c2824d7f8e3161c2](https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/2ad6e4d1df7526a6a928d676c2824d7f8e3161c2)

---

## Overview

This challenge addressed the repository's lack of automated testing and Continuous Integration (CI) workflows.

Without automated tests, the system was vulnerable to **silent regressions**, where previously working functionality could break without being detected.

---

## What We Did

### 1. Pytest Test Suites

We authored automated test suites for critical application boundaries, with a focus on:

- Configuration loading.
- API key authentication.
- Authentication failure scenarios.
- Protected API behavior.

### 2. Continuous Integration Pipeline

We created a GitHub Actions workflow:

```text
.github/workflows/ci.yml
```

The CI pipeline uses a temporary **pgvector PostgreSQL service container** to provide the database dependency required during testing.

The pipeline automatically runs tests on:

- Every pull request.
- Every push to the repository.

---

## Why We Did It

The repository previously lacked automated testing, creating a significant risk of regressions.

The new CI pipeline acts as an automated quality gate that helps prevent broken code from reaching production.

### CI Workflow

```text
Developer Push / Pull Request
             │
             ▼
      GitHub Actions CI
             │
             ▼
   Start pgvector Database
             │
             ▼
         Run Pytest
             │
        ┌────┴────┐
        │         │
      PASS       FAIL
        │         │
        ▼         ▼
   Continue    Fix Issues
```

---

# Challenge 6: Operational Governance Gaps

**Commit:**

- [4d3ffefbcfa587c0c0eb114da5220233da558705](https://github.com/Harsh151200/enterprise-rag-system/pull/13/commits/4d3ffefbcfa587c0c0eb114da5220233da558705)

---

## Overview

This challenge focused on creating safe operational boundaries for the ingestion engine and standardizing deployment procedures so that anyone on the team can operate the system safely.

---

## What We Did

### 1. Ingestion Guardrails

We implemented multiple protections around web content ingestion:

- Strict **10 MB payload size limit**.
- HTTP streaming using `stream=True` in the web crawler.
- MIME-type enforcement using the `Content-Type` HTTP header.
- Prevention of oversized files from being fully loaded into memory before validation.

### 2. Documentation

We created a comprehensive operational runbook:

```text
RUNBOOK.md
```

The runbook documents:

- System architecture.
- Environment configuration.
- Local development.
- Staging deployment.
- Staging testing.
- Production deployment.
- Secure Cloud SQL proxy tunnel migrations.
- Production database management.
- Security procedures.
- Operational workflows.

---

## Why We Did It

### Prevent Cloud Run Out-of-Memory (OOM) Failures

Web scraping large binary files or unchunked responses could consume excessive memory.

The Cloud Run container has a **2 GiB memory limit**. Downloading oversized files directly into memory could therefore cause the container to exceed its memory allocation and trigger an **Out-of-Memory (OOM)** kill.

The ingestion guardrails reduce this risk by validating and limiting content before allowing it into the processing pipeline.

### Eliminate Tribal Knowledge

Previously, critical operational procedures depended on undocumented team knowledge.

The new `RUNBOOK.md` provides standardized instructions for:

- Development setup.
- Environment configuration.
- Deployment.
- Environment promotion.
- Database migrations.
- Secure proxy-based database access.
- Production operations.

This allows team members to operate the platform consistently without relying on individual tribal knowledge.

---

# Just-In-Time (JIT) Concepts

## HTTP Streaming

**HTTP streaming** keeps the HTTP connection open while allowing the application to inspect response metadata before downloading the entire response body into memory.

This allows the crawler to validate information such as:

- `Content-Length`
- `Content-Type`
- HTTP status codes

before processing potentially large payloads.

For example:

```python
response = requests.get(url, stream=True)
```

Using `stream=True` prevents the entire response from being immediately loaded into RAM.

---

## MIME Type Enforcement

**MIME type enforcement** uses the server-provided `Content-Type` HTTP header to determine the type of content being returned.

For example:

```text
Content-Type: application/pdf
```

This is safer than relying solely on a URL extension such as:

```text
https://example.com/document.pdf
```

URL extensions can be spoofed or misleading.

The ingestion pipeline therefore validates the server-provided MIME type before parsing the downloaded content.

---

# Summary

| Challenge | Risk | Solution | Result |
|---|---|---|---|
| **Challenge 4** | Database exhaustion and slow cold starts | Connection pooling + lazy model loading | Improved reliability and scalability |
| **Challenge 5** | Silent regressions and lack of automated testing | Pytest + GitHub Actions CI | Automated quality gate |
| **Challenge 6** | OOM risk and undocumented operations | Ingestion guardrails + operational runbook | Safer ingestion and standardized operations |

---

# Overall Impact

These changes improve the platform across three critical areas:

### 1. Reliability & Scalability

Database connections are efficiently reused, while expensive ML models are loaded only when required.

### 2. Quality Assurance

Automated tests and CI detect regressions before code reaches production.

### 3. Operational Governance

Ingestion limits and standardized runbooks establish safe, repeatable operating procedures.

---

## Final Architecture Improvements

```text
                    Enterprise RAG Platform
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
   Reliability          Quality Assurance   Operations
          │                  │                  │
          ▼                  ▼                  ▼
 Connection Pooling     Pytest Tests      10 MB Limit
          │                  │                  │
          ▼                  ▼                  ▼
 Lazy Model Loading     GitHub Actions     HTTP Streaming
                             CI                  │
                                                ▼
                                         MIME Validation
                                                │
                                                ▼
                                           RUNBOOK.md
```