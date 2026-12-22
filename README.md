# Credit Monitoring app on Kubernetes

This repository builds a static web app image and deploys it to Kubernetes. CSV files are read locally in the browser; this app does not upload portfolio data to a backend.

## Build and run locally

```sh
docker build -t aiapp:local .
docker run --rm -p 8080:8080 aiapp:local
```

Open <http://localhost:8080>. The health endpoint is `/healthz`.

## Build and publish

The GitHub Actions workflow builds on pull requests and publishes images to GitHub Container Registry when changes are pushed to `main`. It publishes `ghcr.io/akashkumar5511/aiapp:latest` and a commit-SHA tag. Ensure Actions are enabled and the package is readable by your Kubernetes cluster. For a private package, create an image pull secret and add `imagePullSecrets` to the Deployment pod spec.

## Deploy

1. Update `host` in `k8s/ingress.yaml` to your cluster's DNS name and point DNS to its ingress controller.
2. Ensure an NGINX Ingress Controller is installed. If you do not use ingress, skip `k8s/ingress.yaml` and expose the Service using your preferred method.
3. Apply the resources:

   ```sh
   kubectl apply -f k8s/
   kubectl rollout status deployment/aiapp
   ```

4. To deploy a commit-specific image rather than `latest`, update `image` in `k8s/deployment.yaml` to the published SHA tag and apply it again.

The Deployment requests modest CPU and memory resources and runs the container as non-root with a read-only root filesystem.
