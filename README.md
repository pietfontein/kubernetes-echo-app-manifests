# Kubernetes Echo App

This project deploys a simple echo server to a local Kubernetes cluster using Minikube or kind.

## Files
- `app.yaml`: Namespace, Deployment, and ClusterIP Service  
- `nodeport.yaml`: Optional NodePort Service for external access

## Usage
Apply with:
```
kubectl apply -f app.yaml
kubectl apply -f nodeport.yaml  # optional
```
