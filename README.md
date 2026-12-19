# PersonalLibrary

PersonalLibrary is an Android app for finding books through Google Books and saving them to a personal collection. FastAPI provides the REST API, and PostgreSQL stores the collection. The backend runs on a K3s cluster on a Raspberry Pi.

## Architecture

```mermaid
flowchart LR
    APP[Android · Kotlin] -->|Book search| GB[Google Books API]
    subgraph K3S[K3s cluster · Raspberry Pi]
        IN[Traefik Ingress] --> SVC[ClusterIP Service · 8000]
        SVC --> API[FastAPI]
        API -->|TCP 5432| PG[(PostgreSQL)]
    end
    APP -->|REST API · local network| IN
```

The app uses Google Books to discover titles and its own API to save and browse the collection. Traefik routes requests from the local network to the FastAPI `ClusterIP` Service. The app does not connect directly to PostgreSQL; only FastAPI queries the database.

## Repository structure

| Path | Contents |
| --- | --- |
| [`android-app/`](android-app/) | Android client written in Kotlin. |
| [`backend-api/api/`](backend-api/api/) | FastAPI application, Docker image configuration, and tests. |
| [`backend-api/helm-charts/`](backend-api/helm-charts/) | Helm charts for the API and PostgreSQL. |
| [`backend-api/jenkins/`](backend-api/jenkins/) | Scripts used by the pipeline stages. |
| [`Jenkinsfile`](Jenkinsfile) | Pipeline definition and deployment conditions. |

## CI/CD with Jenkins

1. **Tests and code analysis.** The pipeline runs the API tests in a separate container, analyzes the code with SonarCloud, checks dependencies with `pip-audit`, and scans for secrets with Gitleaks.
2. **Image build and scanning.** The pipeline builds a `linux/arm64` image for Raspberry Pi and publishes it to Docker Hub with a build-specific tag. Trivy scans the image, and Checkov scans the infrastructure as code. The pipeline archives any Checkov XML reports it generates.
3. **Deployment.** The `Deploy` stage runs only on `main`. Helm updates the API in the `milibrary` namespace using the image tag from that build. The deployment script then checks `/health` through the Ingress.
4. **Dynamic application security testing (DAST).** The DAST stage runs OWASP ZAP and archives any HTML reports it generates.

See the [Jenkinsfile](Jenkinsfile) and its [scripts](backend-api/jenkins/) for the stage order and the conditions under which each stage runs.

## Run the tests

With Docker running, run these commands from the root of your local copy of the repository:

```bash
docker build -f backend-api/api/Dockerfile.test -t milibrary-api-tests:local backend-api/api
docker run --rm milibrary-api-tests:local
```

The tests mock PostgreSQL, so they do not require a live database or a Kubernetes cluster.

## Verify a K3s deployment

With `kubectl` configured to use the lab cluster:

```bash
kubectl -n milibrary get pods,svc,ingress
curl -fsS http://api.milibrary.home.arpa/health
```

`api.milibrary.home.arpa` is a local network hostname. To reach it from another device on the LAN, make sure it resolves to the Traefik address for that environment. The `/health` endpoint also checks the PostgreSQL connection. Open `/docs` for interactive API documentation.

The API deployment requires PostgreSQL to be available and the `postgres-secret` Secret to exist in the `milibrary` namespace. The Secret must contain the `username` and `password` keys. Manage credentials outside the repository and do not use example values in a live environment.

## Branching strategy

- `develop`: the integration branch and the repository's default branch.
- `main`: a protected branch that receives changes through pull requests and triggers automated deployment.
- `feature/*`: branch from `develop` and squash-merge back into it.
- `hotfix/*`: branch from `main`. After the fix, merge `main` back into `develop`.
