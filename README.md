# Docker + Kubernetes CI/CD Task Manager

A Flask-based Task Manager application containerized using Docker and deployed on Kubernetes through an automated GitHub Actions CI/CD pipeline.

The project demonstrates automated application testing, Docker image building, publishing to GitHub Container Registry (GHCR), Kubernetes deployment, rolling updates, health checks, and rollback.

## Project Overview

The objective is to implement an end-to-end CI/CD pipeline that automates application delivery from source code to a running Kubernetes deployment.

### Key Features

- Flask-based Task Manager application
- Docker containerization
- Docker image publishing to GitHub Container Registry
- Automated CI/CD using GitHub Actions
- Kubernetes deployment with two replicas
- NodePort service for application access
- Readiness and liveness probes
- Kubernetes rolling updates
- Deployment rollback
- Automated health verification

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Application Validation]
    D --> E[Build Docker Image]
    E --> F[Push Image to GHCR]
    F --> G[Windows Self-hosted Runner]
    G --> H[Kubernetes Deployment]
    H --> I[Task Manager Pod 1]
    H --> J[Task Manager Pod 2]
    I --> K[Kubernetes Service]
    J --> K
    K --> L[End User / Browser]
    H --> M[Health Checks and Rollout Monitoring]
    M --> N[Rollback if Deployment Fails]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Application development |
| Flask | Web application framework |
| HTML/CSS | User interface |
| Docker | Application containerization |
| Git and GitHub | Version control |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Docker image storage |
| Kubernetes | Container orchestration |
| Docker Desktop | Local Kubernetes environment |
| kubectl | Kubernetes management |
| PowerShell | Windows deployment runner |

## Project Structure

```text
docker-kubernetes-task-manager/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── README.md
│
├── templates/
│   └── index.html
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## Application Features

The Flask application provides the following functionality:

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Displays the Task Manager |
| `/health` | GET | Application health check |
| `/api/tasks` | GET | Returns all tasks |
| `/api/tasks` | POST | Adds a task |
| `/tasks/<id>/toggle` | POST | Completes or reopens a task |
| `/tasks/<id>/delete` | POST | Deletes a task |

## Docker Implementation

The application is packaged into a Docker image using the Dockerfile.

### Build the Docker image

```powershell
docker build -t task-manager:local .
```

### Verify the image

```powershell
docker images
```

### Run the container

```powershell
docker run -d --name task-manager-test -p 5001:5000 task-manager:local
```

### Test the application

```powershell
Invoke-RestMethod http://localhost:5001/health
```

### Stop and remove the test container

```powershell
docker stop task-manager-test
docker rm task-manager-test
```

## GitHub Container Registry (GHCR)

The Docker image is published to GitHub Container Registry.

**Image repository:**

```text
ghcr.io/ugaleatharv00-create/task-manager
```

The CI/CD pipeline publishes:
- A commit SHA-based image tag.
- A `latest` image tag.

The Kubernetes deployment uses the commit SHA-based image tag.

### Kubernetes image authentication

The GHCR package is private, so Kubernetes uses an image pull secret.

```powershell
kubectl create secret docker-registry ghcr-secret `
  --docker-server=ghcr.io `
  --docker-username=<GITHUB_USERNAME> `
  --docker-password=<GHCR_READ_TOKEN>
```

Use a GitHub Personal Access Token with `read:packages` permission. Do not commit tokens or credentials to the repository.

## Kubernetes Deployment

The Kubernetes configuration is stored in the `k8s/` directory.

### Deployment Configuration

The Deployment includes:

- Two application replicas.
- RollingUpdate deployment strategy.
- GHCR image authentication through `imagePullSecrets`.
- Readiness and liveness probes.
- CPU and memory resource requests and limits.

### Apply Kubernetes manifests

```powershell
kubectl apply
