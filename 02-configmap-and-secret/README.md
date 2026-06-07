# 02 — ConfigMap and Secret in Kubernetes

Learn how to separate configuration from code using **ConfigMaps** (for non-sensitive data) and **Secrets** (for sensitive data like passwords and API keys).

## 📋 What You'll Learn

- What ConfigMaps and Secrets are and why you need them
- Creating ConfigMaps and Secrets via YAML
- Injecting them as environment variables into containers
- Base64 encoding for Secrets
- Verifying env vars inside running pods

## 📁 Project Structure

```
02-configmap-and-secret/
├── configmap.yaml    # Non-sensitive config (env, log level)
├── secret.yaml       # Sensitive data (password, API key)
├── deployment.yaml   # Pod that consumes both
└── README.md
```

## 🚀 How to Run

**1. Apply all resources:**
```bash
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f deployment.yaml
```

**2. Verify the pod is running:**
```bash
kubectl get pods
```

**3. Check env vars inside the container:**
```bash
kubectl exec -it <pod-name> -- env | grep -E "APP_ENV|LOG_LEVEL|DB_PASSWORD|API_KEY"
```

**4. Clean up:**
```bash
kubectl delete -f deployment.yaml
kubectl delete -f secret.yaml
kubectl delete -f configmap.yaml
```

## 🔐 ConfigMap vs Secret

| Feature | ConfigMap | Secret |
|---------|-----------|--------|
| Use case | Non-sensitive config | Passwords, tokens, keys |
| Storage | Plain text | Base64 encoded |
| Access | env vars or volume | env vars or volume |
| Best practice | Keep in Git ✅ | Never commit to Git ❌ |

## 💡 Base64 Encoding

Secrets store base64-encoded values (not encrypted — just encoded):
```bash
# Encode a value
echo -n 'mypassword' | base64

# Decode it back
echo 'bXlwYXNzd29yZA==' | base64 --decode
```
