# Deployment

This project utilizes a GitHub Actions workflow for CI/CD, automating the build and deployment of Docker containers to a Kubernetes cluster.

## GitHub Actions Workflow
The core logic is in `.github/workflows/build-and-deploy.yaml`.  
- **Triggers:** Runs on a push to the main branch or can be triggered manually.  
- **Conditional Execution:** A filter job detects changes in `backend`, `frontend`, or `deploy/k8s` paths. Subsequent jobs for building, pushing, and deploying only run if their corresponding files have been modified.  

## Docker
- **Build & Push:** `build-backend` or `build-frontend` jobs build new Docker images using the respective `Containerfile` if changes are detected.  
- **Registry:** Images are tagged with the commit SHA and `latest`, then pushed to GitHub Container Registry (GHCR).  
- **Caching:** `Backend` and `ollama-worker` builds are optimized with Docker layer caching.  

## Kubernetes
- **Image Deployment:** After a new image is pushed to GHCR, the workflow triggers a rolling restart of the corresponding deployment in Kubernetes to pull the new image.  
- **Manifest Application:** If any Kubernetes manifest files in `deploy/k8s/` are changed, the `apply-k8s` job applies the new configurations using `kubectl apply`.  

## KEDA
- **Purpose:** Implements KEDA (Kubernetes Event Driven Autoscaling) to dynamically scale the `ollama_worker` service based on Redis queue length, enabling concurrent LLM processing and efficient GPU usage.  
- **Queue System:** Web API enqueues jobs in Redis instead of calling the Ollama API directly.  
- **Worker Service:** `ollama_worker` pods process one request per GPU at a time and stream results back to the backend.  
- **Auto-Scaling:** KEDA monitors the Redis queue and scales the number of worker pods up or down based on queue depth, automatically allocating GPUs when needed and shutting them down when idle.  
- **Benefits:**  
  - Enables concurrent processing of multiple LLM requests.  
  - Optimizes GPU usage by only running worker pods when there is work to process.  
  - Maintains LangServe backend features like token tracking, rate limiting, and streaming while decoupling request processing from the API.  

**Architecture:**  
Frontend → LangServe Backend → Redis Queue → KEDA Controller → Ollama Worker Pods → LangServe Backend → Frontend  

## Required Secrets
- `GHCR_TOKEN`: Token to authenticate with GitHub Container Registry.  
- `KUBECONFIG_CONTENT`: Kubeconfig file for service account cluster access.
