# ☸️ Kubernetes Projects

> Beginner-friendly Kubernetes projects to learn container orchestration fundamentals.

## 📁 Projects

| # | Project | Description |
|---|---------|-------------|
| 01 | [deploy-nginx](./01-deploy-nginx/) | Deploy Nginx to Kubernetes with a Deployment & Service |
| 02 | [configmap-and-secret](./02-configmap-and-secret/) | Inject config and sensitive data into pods |
| 03 | [multi-container-pod](./03-multi-container-pod/) | Run multiple containers in a single pod (sidecar pattern) |

## 🚀 Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- A local cluster via [Minikube](https://minikube.sigs.k8s.io/) or [Kind](https://kind.sigs.k8s.io/)

```bash
# Start Minikube
minikube start

# Verify connection
kubectl cluster-info
```

## 📚 Concepts Covered

- Pods, Deployments, ReplicaSets
- Services (ClusterIP, NodePort)
- ConfigMaps and Secrets
- Multi-container pods (sidecar pattern)
- `kubectl` essential commands

## 🧠 Useful kubectl Commands

```bash
# Apply a manifest
kubectl apply -f file.yaml

# List resources
kubectl get pods
kubectl get deployments
kubectl get services

# Describe a resource (great for debugging)
kubectl describe pod <pod-name>

# View logs
kubectl logs <pod-name>

# Delete resources
kubectl delete -f file.yaml
```

---
*Part of my DevOps learning journey 🚀*
