# Screenshots

Captured evidence (GitHub Actions run #2 / image tag `2`, EKS cluster `udagram` in `us-east-1`):

| File | Shows |
| --- | --- |
| `01-github-actions-successful-build.png`, `02-github-actions-job-steps.png` | Successful CI build that pushes all four images |
| `03`–`06-dockerhub-*.png` | DockerHub repositories with the pushed `2` and `latest` tags |
| `07-udagram-app-on-eks.png` | Frontend served from the EKS load balancer, showing a post uploaded to S3 |
| `08-kubectl-get-pods.png` | `kubectl get pods` |
| `09-kubectl-describe-services.png` | `kubectl describe services` |
| `10-kubectl-describe-hpa.png` | `kubectl describe hpa`, scaling `backend-user` from 2 to 5 replicas under CPU load |
| `11-kubectl-logs.png` | `kubectl logs` for the feed service with structured request logs |

The required screenshots are listed below.

To help review your infrastructure, please include the following screenshots in this directory::

## Deployment Pipeline
* DockerHub showing containers that you have pushed
* GitHub Actions showing a successful "Build and push Docker images" workflow run

## Kubernetes
* To verify Kubernetes pods are deployed properly
```bash
kubectl get pods
```
* To verify Kubernetes services are properly set up
```bash
kubectl describe services
```
* To verify that you have horizontal scaling set against CPU usage
```bash
kubectl describe hpa
```
* To verify that you have set up logging with a backend application
```bash
kubectl logs {pod_name}
```
