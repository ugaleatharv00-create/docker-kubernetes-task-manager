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
kubectl apply -f k8s/
```

### Check deployment

```powershell
kubectl get deployments
kubectl get pods
kubectl get services
```

### Check rollout

```powershell
kubectl rollout status deployment/task-manager
```

### Access the application

```powershell
kubectl port-forward service/task-manager-service 8080:80
```

Open:

```text
http://localhost:8080
```

Health endpoint:

```text
http://localhost:8080/health
```

## GitHub Actions CI/CD Pipeline

The workflow is configured in:

```text
.github/workflows/ci-cd.yml
```

The pipeline is triggered when code is pushed to the `main` branch.

### Job 1: Test Application

- Checks out the repository.
- Sets up Python 3.12.
- Installs dependencies.
- Validates Python syntax using `compileall`.

### Job 2: Build and Push Docker Image

- Runs after the test job succeeds.
- Authenticates with GHCR using `GITHUB_TOKEN`.
- Builds the Docker image.
- Publishes the commit SHA and `latest` tags.

### Job 3: Deploy to Kubernetes

- Runs after the image publishing job succeeds.
- Uses a self-hosted Windows runner.
- Updates the Kubernetes Deployment with the new image.
- Monitors rollout status.
- Executes rollback commands if the rollout fails.

### Why a Self-hosted Runner?

The Kubernetes cluster runs locally through Docker Desktop on Windows. A GitHub-hosted runner cannot directly access this local cluster.

Therefore, a self-hosted Windows runner is configured to execute the deployment job and communicate with the local Kubernetes cluster.

## Rolling Updates and Rollback

Kubernetes uses a RollingUpdate strategy to replace old application pods gradually.

### Check rollout history

```powershell
kubectl rollout history deployment/task-manager
```

### Demonstrate a failed deployment

The following command deliberately uses an invalid image tag:

```powershell
kubectl set image deployment/task-manager task-manager=ghcr.io/ugaleatharv00-create/task-manager:invalid-test
```

### Check the failed rollout

```powershell
kubectl rollout status deployment/task-manager --timeout=60s
kubectl get pods
```

Kubernetes cannot pull the invalid image, resulting in an image-pull failure.

### Restore the previous version

```powershell
kubectl rollout undo deployment/task-manager
```

### Verify recovery

```powershell
kubectl rollout status deployment/task-manager --timeout=180s
kubectl get deployments
kubectl get pods
```

The previous healthy image is restored and the two application replicas return to the Running state.

**Note:** Manual Kubernetes rollback was successfully demonstrated. The GitHub Actions workflow also contains rollback logic for failed deployment rollouts.

## Verification and Testing

The following tests were successfully demonstrated:

| Test | Result |
|---|---|
| Docker image build | Successful |
| Local container execution | Successful |
| GHCR image publishing | Successful |
| Kubernetes deployment | Successful |
| Two replicas running | Successful |
| NodePort service | Successful |
| Application health endpoint | Healthy |
| GitHub Actions test job | Passed |
| Docker image build and push job | Passed |
| Automated Kubernetes deployment | Passed |
| Automatic code-change deployment | Demonstrated |
| Invalid image deployment | Failed as expected |
| Kubernetes manual rollback | Successful |
| Previous version restoration | Successful |

## Useful Kubernetes Commands

```powershell
kubectl get nodes
kubectl get deployments
kubectl get pods
kubectl get services
kubectl describe deployment task-manager
kubectl logs deployment/task-manager
kubectl rollout history deployment/task-manager
kubectl rollout status deployment/task-manager
kubectl rollout undo deployment/task-manager
```

## Security Considerations

- GHCR authentication is managed using credentials and Kubernetes image pull secrets.
- GitHub Actions uses `GITHUB_TOKEN` for publishing images.
- Secrets should never be committed to source control.
- The deployment job runs on a self-hosted runner.
- Untrusted pull-request code should not be executed on the self-hosted deployment runner.

## Known Limitations

- Tasks are stored in application memory rather than a database.
- Data is not persistent across container restarts.
- Multiple replicas do not share task state.
- The project uses a local Docker Desktop Kubernetes cluster rather than a production cloud cluster.

For production use, a shared persistent database, external secret management, monitoring, and a production Kubernetes environment would be recommended.

## Conclusion

This project demonstrates an end-to-end Docker and Kubernetes CI/CD workflow.

By integrating GitHub Actions, Docker, GHCR, and Kubernetes, application testing, image building, publishing, and deployment are automated. Rolling updates and rollback help demonstrate deployment management and recovery from failed releases.

The project provides practical experience with DevOps principles, containerization, orchestration, automation, and deployment troubleshooting.

---

**Project:** Docker + Kubernetes CI/CD Task Manager  
**Repository:** https://github.com/ugaleatharv00-create/docker-kubernetes-task-manager  
**Container Registry:** GitHub Container Registry (GHCR)  
**Orchestration:** Kubernetes on Docker Desktop
