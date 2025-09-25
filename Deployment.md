# Deployment
This project utilizes a GitHub Actions workflow for CI/CD, automating the build and deployment of Docker containers to a Kubernetes cluster.

### GitHub Actions Workflow
The core logic is in .github/workflows/build-and-deploy.yaml.
* Triggers: The workflow runs on a push to the main branch or can be triggered manually.
* Conditional Execution: A filter job detects changes in backend, frontend, or deploy/k8s paths. Subsequent jobs for building, pushing, and deploying only run if their corresponding files have been modified.

### Docker
* Build & Push: If changes are detected, the build-backend or build-frontend job builds a new Docker image using the respective Containerfile.
* Registry: Images are tagged with the commit SHA and latest, and pushed to GitHub Container Registry (GHCR).
* Caching: The backend build is optimized with Docker layer caching.

### Kubernetes
* Image Deployment: After a new image is pushed to GHCR, the workflow triggers a rolling restart of the corresponding deployment in Kubernetes to pull the new image.
* Manifest Application: If any Kubernetes manifest files in deploy/k8s/ are changed, the apply-k8s job applies the new configurations to the cluster using kubectl apply.

### Required Secrets
* GHCR_TOKEN: A token to authenticate with GitHub Container Registry.
* KUBECONFIG_CONTENT: Kubeconfig file for the service account cluster access.