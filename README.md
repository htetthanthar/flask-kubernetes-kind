# Flask App on Kubernetes (local, kind)

Same Flask app with a `/health` endpoint, running on Kubernetes locally with kind — $0, no AWS.

## Run it
kind create cluster --name devops-milestone
kind load docker-image devops-milestone:stage1 --name devops-milestone
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward svc/devops-milestone 8080:5000
curl http://localhost:8080/health

## What it shows
- Deployment with 2 replicas
- Service (ClusterIP, port 5000)
- Readiness and liveness probes on `/health`
- kubectl troubleshooting: get pods, describe pod, logs, events, scale
