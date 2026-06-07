# 01 — Deploy Nginx to Kubernetes

A beginner project to deploy an Nginx web server using a **Deployment** and expose it with a **Service**.

## 📋 What You'll Learn

- Writing `Deployment` manifests (replicas, selectors, containers)
- Writing `Service` manifests (NodePort type)
- How labels/selectors connect Deployments to Services
- Setting resource requests and limits
- Using `kubectl apply`, `get`, `describe`

## 📁 Project Structure

```
01-deploy-nginx/
├── deployment.yaml   # Nginx Deployment (2 replicas)
├── service.yaml      # NodePort Service to expose Nginx
└── README.md
```

## 🚀 How to Run

**1. Start your cluster:**
```bash
minikube start
```

**2. Apply the manifests:**
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

**3. Check everything is running:**
```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

**4. Access in browser (Minikube):**
```bash
minikube service nginx-service
```

**5. Clean up:**
```bash
kubectl delete -f deployment.yaml
kubectl delete -f service.yaml
```

## 💡 Key Concepts

| Concept | Description |
|---------|-------------|
| **Deployment** | Manages a set of identical pods; handles rolling updates |
| **ReplicaSet** | Ensures the desired number of pods are running |
| **Pod** | The smallest unit in Kubernetes — one or more containers |
| **Service** | Stable network endpoint to reach your pods |
| **NodePort** | Exposes service on a static port on every node |
| **Labels** | Key-value pairs that connect resources together |
