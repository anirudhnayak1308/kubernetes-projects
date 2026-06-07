# 03 — Multi-Container Pod (Sidecar Pattern)

Learn how multiple containers can run in the **same pod** and share resources. This uses the popular **sidecar pattern** where a helper container enhances the main app.

## 📋 What You'll Learn

- How to define multiple containers in a single pod spec
- Using `emptyDir` shared volumes between containers
- The sidecar pattern (log shipper, proxy, etc.)
- How containers in a pod share network and storage
- Reading logs from a specific container

## 📁 Project Structure

```
03-multi-container-pod/
├── pod.yaml    # Pod with app + log-sidecar containers
└── README.md
```

## 🚀 How to Run

**1. Create the pod:**
```bash
kubectl apply -f pod.yaml
```

**2. Verify both containers are running:**
```bash
kubectl get pod multi-container-pod
# Should show: 2/2 Running
```

**3. View logs from the sidecar (which reads app logs):**
```bash
kubectl logs multi-container-pod -c log-sidecar
```

**4. View logs from the main app:**
```bash
kubectl logs multi-container-pod -c app
```

**5. Clean up:**
```bash
kubectl delete pod multi-container-pod
```

## 🔍 How It Works

```
┌─────────────────────────────────────┐
│            Pod                      │
│                                     │
│  [app container]  →  /var/log/  ←  [sidecar container]
│  writes app.log      (shared)       reads app.log
│                                     │
│  Shared Network: localhost          │
│  Shared Storage: emptyDir volume    │
└─────────────────────────────────────┘
```

## 💡 Common Sidecar Use Cases

| Sidecar Type | What it Does |
|-------------|--------------|
| **Log shipper** | Collects and forwards logs (e.g., Fluentd) |
| **Proxy** | Handles network traffic (e.g., Envoy/Istio) |
| **Config reloader** | Watches for config changes and reloads app |
| **Metrics exporter** | Exposes app metrics for Prometheus |
