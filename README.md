# PersonalLibrary (MiLibrary)

PersonalLibrary is an Android app for finding books through Google Books, scanning their barcodes, and saving them to a personal collection. A FastAPI REST API stores the collection in PostgreSQL. The backend runs on a single-node K3s cluster on a Raspberry Pi, and a Jenkins DevSecOps pipeline tests, scans, builds, and deploys it.

This is a personal lab project, built to practise end-to-end DevOps: containerisation, Kubernetes, Helm, CI/CD, security scanning, and observability.

## Contents

- [Tech stack](#tech-stack)
- [Infrastructure](#infrastructure)
- [Request path](#request-path)
- [Kubernetes resources](#kubernetes-resources)
- [CI/CD pipeline](#cicd-pipeline)
- [API](#api)
- [Repository structure](#repository-structure)
- [Run the tests](#run-the-tests)
- [Run the API locally](#run-the-api-locally)
- [Deploy to K3s from scratch](#deploy-to-k3s-from-scratch)
- [Verify a deployment](#verify-a-deployment)
- [Monitoring](#monitoring)
- [Android app](#android-app)
- [Branching strategy](#branching-strategy)
- [Known limitations and roadmap](#known-limitations-and-roadmap)

## Tech stack

| Layer | Technology |
| --- | --- |
| Mobile client | Kotlin, Retrofit, Glide, ZXing / ML Kit barcode scanning |
| API | Python 3.11, FastAPI, asyncpg, Pydantic, Uvicorn |
| Database | PostgreSQL 15 |
| Container image | Docker, `linux/arm64`, published to Docker Hub as `sergimp/milibrary` |
| Orchestration | K3s on Raspberry Pi 4, Traefik Ingress, MetalLB, Helm 3 |
| CI/CD | Jenkins (Docker-outside-of-Docker), shell script per stage |
| Security | SonarCloud (SAST), pip-audit (SCA), Gitleaks, Trivy, Checkov, OWASP ZAP (DAST) |
| Observability | Prometheus metrics endpoint, Prometheus + Grafana |

## Infrastructure

Everything runs on the home network. The Raspberry Pi only runs the K3s workloads; Jenkins and the monitoring stack run on a separate VM to keep memory free on the Pi.

```mermaid
flowchart TB
    subgraph INTERNET["Internet"]
        GH[("GitHub<br/>SergiMPorto/PersonalLibrary")]
        HUB[("Docker Hub<br/>sergimp/milibrary")]
        GB["Google Books API"]
        SONAR["SonarCloud"]
    end

    subgraph LAN["Home network"]
        PHONE["Android phone<br/>MiLibrary app"]

        subgraph PC["Windows desktop PC"]
            subgraph VM["Lab VM"]
                JENKINS["Jenkins<br/>Docker-outside-of-Docker"]
                MON["Prometheus + Grafana"]
            end
        end

        subgraph PI["Raspberry Pi 4 · arm64 · Debian 13"]
            subgraph K3S["K3s single-node cluster"]
                LB["MetalLB pool<br/>192.168.1.200-220"]
                TRAEFIK["Traefik Ingress"]
                APP["milibrary namespace<br/>API + PostgreSQL"]
            end
        end
    end

    PHONE -->|"search books (HTTPS)"| GB
    PHONE -->|"REST · api.milibrary.home.arpa"| LB
    LB --> TRAEFIK --> APP

    GH -->|checkout| JENKINS
    JENKINS -->|code analysis| SONAR
    JENKINS -->|push image| HUB
    JENKINS -->|"helm upgrade (main only)"| K3S
    HUB -->|pull image| APP
    MON -->|"scrape /metrics"| APP
```

## Request path

How a request from the app reaches the database inside the cluster:

```mermaid
flowchart LR
    PHONE["Android app"] -->|"HTTP :80<br/>Host: api.milibrary.home.arpa"| IP["MetalLB IP<br/>192.168.1.200"]
    IP --> TR["Traefik<br/>(kube-system)"]
    TR --> ING["Ingress<br/>milibrary-api-ingress"]
    ING --> SVC["Service<br/>milibrary-api-api-service<br/>ClusterIP :8000"]
    SVC --> POD["Pod milibrary-api<br/>FastAPI :8000"]
    POD -->|"TCP :5432"| PGSVC["Service<br/>postgres-service<br/>ClusterIP"]
    PGSVC --> PG[("Pod postgres-0<br/>PostgreSQL 15")]
    PG --> PVC["PVC postgres-pvc<br/>5Gi RWO"]
    PVC --> PV["PV postgres-pv<br/>hostPath /data/postgres"]
```

The app never connects to PostgreSQL directly. Only the API pods can reach `postgres-service`, which is a `ClusterIP` Service and is not exposed outside the cluster.

## Kubernetes resources

All application resources live in the `milibrary` namespace. The API is deployed with the `milibrary-api` Helm chart; PostgreSQL is deployed with the plain manifests in `backend-api/kubernetes/`.

```mermaid
flowchart TB
    subgraph NS["Namespace: milibrary"]
        subgraph HELM["Helm release: milibrary-api"]
            ING["Ingress<br/>class traefik"]
            SVC["Service<br/>ClusterIP :8000"]
            DEP["Deployment<br/>milibrary-api · 1 replica"]
            SM["ServiceMonitor<br/>(optional)"]
        end

        subgraph DB["Manifests: backend-api/kubernetes"]
            CM["ConfigMap<br/>postgres-config"]
            SEC["Secret<br/>postgres-secret"]
            PGSVC["Service<br/>postgres-service"]
            STS["StatefulSet<br/>postgres"]
            PVC["PVC<br/>postgres-pvc"]
            JOB["Job<br/>db-init"]
        end
    end

    PV["PersistentVolume<br/>postgres-pv (cluster-scoped)"]

    ING --> SVC --> DEP
    SM -.->|"selects port 'metrics'"| SVC
    DEP -->|"DB_HOST=postgres-service"| PGSVC --> STS
    SEC -.->|"DB_USER / DB_PASSWORD"| DEP
    SEC -.->|"POSTGRES_USER / POSTGRES_PASSWORD"| STS
    SEC -.->|PGPASSWORD| JOB
    CM -.->|POSTGRES_DB| STS
    JOB -->|"CREATE TABLE books"| PGSVC
    STS --> PVC --> PV
```

Dashed arrows show configuration injected as environment variables. Solid arrows show traffic or ownership.

Security settings applied to the pods:

- API: runs as a non-root user, read-only root filesystem, all Linux capabilities dropped, privilege escalation disabled, no service account token mounted.
- PostgreSQL and `db-init`: all capabilities dropped, privilege escalation disabled, no service account token mounted.
- Every container has CPU and memory requests and limits.

## CI/CD pipeline

The [Jenkinsfile](Jenkinsfile) defines the pipeline. Each stage calls a shell script in [`backend-api/jenkins/`](backend-api/jenkins/), one folder per stage.

```mermaid
flowchart LR
    START(["Push to GitHub"]) --> TEST["Test<br/>pytest in a container"]
    TEST --> SAST["SAST<br/>SonarCloud"]
    SAST --> SCA["SCA<br/>pip-audit<br/>(report only)"]
    SCA --> SECRETS["Secrets scan<br/>Gitleaks"]
    SECRETS --> BUILD["Build + push<br/>arm64 image<br/>Docker Hub"]
    BUILD --> TRIVY["Image scan<br/>Trivy"]
    TRIVY --> IAC["IaC scan<br/>Checkov"]
    IAC --> BRANCH{"Branch<br/>is main?"}
    BRANCH -->|yes| DEPLOY["Deploy<br/>helm upgrade<br/>+ smoke test"]
    BRANCH -->|no| DAST
    DEPLOY --> DAST["DAST<br/>OWASP ZAP"]
    DAST --> END(["Done"])
```

| Stage | Tool | What it does |
| --- | --- | --- |
| Test | pytest | Builds `Dockerfile.test` and runs the API tests with PostgreSQL mocked. |
| SAST | SonarCloud | Static analysis of the code. Uses the `sonarcloud-token` Jenkins credential. |
| SCA | pip-audit | Checks `requirements.txt` for known vulnerabilities. Currently report-only: findings do not fail the build. |
| Secrets scan | Gitleaks | Scans the repository for committed secrets. |
| Build | Docker | Builds the `linux/arm64` image and pushes it to Docker Hub with the tag `<branch>-<build number>`. |
| Image scan | Trivy | Scans the published image for vulnerabilities. |
| IaC scan | Checkov | Scans Kubernetes manifests and Helm charts. JUnit XML reports are published and archived. |
| Deploy | Helm | Runs only on `main`. Upgrades the `milibrary-api` release with the new image tag, waits for the rollout, then calls `/health` through the Ingress. |
| DAST | OWASP ZAP | Scans the running API. HTML reports are archived. |

## API

Interactive documentation is available at `/docs` (Swagger UI) on any running instance.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | Checks the API and the database connection (`SELECT 1`). Used by the Kubernetes probes. |
| `GET` | `/api/books` | Lists books, newest first. Query parameters: `search` (title or author), `limit` (1–100, default 20), `offset`. |
| `POST` | `/api/books` | Adds a book. Returns `409` if a book with the same `googleBooksId` already exists. |
| `GET` | `/api/books/{id}` | Returns one book, or `404`. |
| `DELETE` | `/api/books/{id}` | Deletes one book, or returns `404`. |
| `GET` | `/api/stats` | Returns the total number of books and the three most recent titles. |
| `GET` | `/metrics` | Prometheus metrics. |

Example request body for `POST /api/books`:

```json
{
  "googleBooksId": "zyTCAlFPjgYC",
  "title": "The Hobbit",
  "authors": "J. R. R. Tolkien",
  "description": "A fantasy novel.",
  "thumbnailUrl": "https://books.google.com/..."
}
```

Database schema (created by the `db-init` Job):

| Column | Type |
| --- | --- |
| `id` | `SERIAL PRIMARY KEY` |
| `google_books_id` | `VARCHAR(50) UNIQUE` |
| `title` | `VARCHAR(500) NOT NULL` |
| `authors` | `TEXT` |
| `description` | `TEXT` |
| `thumbnail_url` | `TEXT` |
| `date_added` | `TIMESTAMP DEFAULT NOW()` |
| `date_updated` | `TIMESTAMP DEFAULT NOW()` |

## Repository structure

| Path | Contents |
| --- | --- |
| [`android-app/`](android-app/) | Android client written in Kotlin. |
| [`backend-api/api/`](backend-api/api/) | FastAPI application, `Dockerfile`, `Dockerfile.test`, and tests. |
| [`backend-api/helm-charts/milibrary-api/`](backend-api/helm-charts/milibrary-api/) | Helm chart for the API: Deployment, Service, Ingress, optional ServiceMonitor. Used by the pipeline. |
| [`backend-api/helm-charts/milibrary-postgres/`](backend-api/helm-charts/milibrary-postgres/) | Work-in-progress Helm chart for PostgreSQL. Not used by the pipeline yet; see [Known limitations](#known-limitations-and-roadmap). |
| [`backend-api/helm-charts/logging/`](backend-api/helm-charts/logging/) | Logging stack configuration. |
| [`backend-api/kubernetes/`](backend-api/kubernetes/) | Plain manifests: namespace, PostgreSQL resources, `db-init` Job, and MetalLB address pool. |
| [`backend-api/jenkins/`](backend-api/jenkins/) | One script per pipeline stage. |
| [`Jenkinsfile`](Jenkinsfile) | Pipeline definition and deployment conditions. |
| [`.checkov.yaml`](.checkov.yaml) | Checkov configuration. |
| [`.circleci/`](.circleci/) | Legacy CircleCI configuration from the earlier GKE deployment. Not used. |

## Run the tests

With Docker running, from the root of the repository:

```bash
docker build -f backend-api/api/Dockerfile.test -t milibrary-api-tests:local backend-api/api
docker run --rm milibrary-api-tests:local
```

The tests mock PostgreSQL, so they need neither a database nor a cluster.

## Run the API locally

Start PostgreSQL, create the table, and run the API image on a shared Docker network:

```bash
docker network create milibrary-dev

docker run -d --name milibrary-db --network milibrary-dev \
  -e POSTGRES_USER=library_user \
  -e POSTGRES_PASSWORD=devpassword \
  -e POSTGRES_DB=milibrary_db \
  postgres:15

# Wait a few seconds for PostgreSQL to start, then create the table
docker exec -i milibrary-db psql -U library_user -d milibrary_db <<'SQL'
CREATE TABLE IF NOT EXISTS books (
  id              SERIAL PRIMARY KEY,
  google_books_id VARCHAR(50) UNIQUE,
  title           VARCHAR(500) NOT NULL,
  authors         TEXT,
  description     TEXT,
  thumbnail_url   TEXT,
  date_added      TIMESTAMP DEFAULT NOW(),
  date_updated    TIMESTAMP DEFAULT NOW()
);
SQL

docker build -t milibrary-api:local backend-api/api
docker run --rm --name milibrary-api --network milibrary-dev -p 8000:8000 \
  -e DB_HOST=milibrary-db \
  -e DB_USER=library_user \
  -e DB_PASSWORD=devpassword \
  -e DB_NAME=milibrary_db \
  milibrary-api:local
```

Then open <http://localhost:8000/docs>. `devpassword` is for local development only.

## Deploy to K3s from scratch

The pipeline only upgrades the API. These steps prepare a new cluster once.

### Prerequisites

- K3s installed with `--disable servicelb`, so that MetalLB assigns the Traefik address. Traefik is the K3s default Ingress controller.
- MetalLB installed, plus the address pool from this repository:
  ```bash
  kubectl apply -f backend-api/kubernetes/metallb-config.yaml
  ```
- Helm 3.
- The hostname `api.milibrary.home.arpa` resolving to the Traefik `LoadBalancer` IP, through your router's DNS or each device's hosts file.
- The directory for the PostgreSQL volume on the node: `sudo mkdir -p /data/postgres`.

### Steps

1. Create the namespace:
   ```bash
   kubectl apply -f backend-api/kubernetes/namespace.yaml
   ```

2. Create the database Secret. Keep credentials out of the repository and out of your shell history:
   ```bash
   read -rs DB_PASSWORD
   kubectl -n milibrary create secret generic postgres-secret \
     --from-literal=username=library_user \
     --from-literal=password="$DB_PASSWORD"
   ```

3. Deploy PostgreSQL and wait until it is ready:
   ```bash
   kubectl apply \
     -f backend-api/kubernetes/postgres-configmap.yaml \
     -f backend-api/kubernetes/postgres-pv.yaml \
     -f backend-api/kubernetes/postgres-pvc.yaml \
     -f backend-api/kubernetes/postgres-service.yaml \
     -f backend-api/kubernetes/postgres-statefulset.yaml
   kubectl -n milibrary rollout status statefulset/postgres
   ```

4. Create the `books` table:
   ```bash
   kubectl apply -f backend-api/kubernetes/db-init-job.yaml
   kubectl -n milibrary wait --for=condition=complete job/db-init --timeout=180s
   ```

5. Install the API:
   ```bash
   helm upgrade --install milibrary-api backend-api/helm-charts/milibrary-api \
     --namespace milibrary --wait
   ```

From then on, every merge to `main` deploys a new API version through Jenkins.

## Verify a deployment

```bash
kubectl -n milibrary get pods,svc,ingress,pvc
curl -fsS http://api.milibrary.home.arpa/health
```

If the hostname does not resolve yet, send the `Host` header to the Traefik IP directly. This is what the pipeline's smoke test does:

```bash
curl -fsS -H "Host: api.milibrary.home.arpa" http://192.168.1.200/health
```

## Monitoring

The API exposes Prometheus metrics at `/metrics`:

| Metric | Type | Description |
| --- | --- | --- |
| `http_requests_total` | Counter | Requests by method, path, and status code. |
| `http_request_duration_seconds` | Histogram | Request latency by method and path. |
| `milibrary_books_total` | Gauge | Number of books in the collection, refreshed on each scrape. |
| `milibrary_api_info` | Gauge | API version. |

Prometheus scrapes these metrics and Grafana displays them. For a Prometheus Operator running inside the cluster (`kube-prometheus-stack`), the API chart can also create a `ServiceMonitor`:

```bash
helm upgrade --install milibrary-api backend-api/helm-charts/milibrary-api \
  --namespace milibrary --set monitoring.enabled=true
```

## Android app

The app lets you search Google Books, scan a book's barcode, and save books to the collection through the API.

- Open `android-app/` in Android Studio. The project targets JDK 17, `minSdk` 30, and `compileSdk` 35.
- Set your Google Books API key as the Gradle property `GOOGLE_API_KEY`, for example in `~/.gradle/gradle.properties`. Never commit it.
- Point the Retrofit base URL to `http://api.milibrary.home.arpa/`. The phone must be on the same network as the cluster.

## Branching strategy

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "integration"
    branch feature/new-endpoint
    checkout feature/new-endpoint
    commit id: "work"
    checkout develop
    merge feature/new-endpoint id: "squash merge"
    checkout main
    merge develop id: "release via PR" tag: "deploy"
    branch hotfix/fix-health
    checkout hotfix/fix-health
    commit id: "fix"
    checkout main
    merge hotfix/fix-health tag: "deploy"
    checkout develop
    merge main id: "sync hotfix"
```

- `develop`: the integration branch and the repository's default branch.
- `main`: protected. Receives changes only through pull requests and triggers the automated deployment.
- `feature/*`: branch from `develop` and squash-merge back into it.
- `hotfix/*`: branch from `main`. After the fix, merge `main` back into `develop`.

## Known limitations and roadmap

This is a lab environment. These are the known gaps and the planned fixes:

- **Two PostgreSQL definitions.** The `milibrary-postgres` chart prefixes resource names with the release name and defaults to the `pgtest` namespace, so it does not match what the API chart expects (`postgres-service`, `postgres-secret`). The plain manifests are the supported path until the chart is aligned.
- **Example credentials in the repository.** `backend-api/kubernetes/postgres-secret.yaml` and the PostgreSQL chart's `values.yaml` contain example credentials. They will be removed in favour of creating the Secret at deploy time.
- **No authentication.** The API is only reachable on the local network and has no authentication or TLS. Token-based authentication is planned before exposing it anywhere else.
- **Scan order.** The image is pushed to Docker Hub before Trivy scans it. The plan is Build → Trivy → Push, so that vulnerable images are never published.
- **SCA does not block.** pip-audit findings are reported but do not fail the build.
- **DAST on non-`main` branches** scans the version currently deployed from `main`, not the branch being built.
- **Shared health check.** Liveness and readiness both use `/health`, which checks the database. A database outage therefore restarts healthy API pods. Separate `/health/live` and `/health/ready` endpoints are planned.
- **Metrics cardinality.** HTTP metrics are labelled with the raw path (`/api/books/42`), which creates a new time series per book. They should use the route template instead.
- **Single node.** One Raspberry Pi with `hostPath` storage, so there is no high availability and the data is tied to that node.
