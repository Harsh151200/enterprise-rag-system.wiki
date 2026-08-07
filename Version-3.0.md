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