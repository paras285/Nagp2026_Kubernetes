# Kubernetes Manifests — employee-api Assignment

Ready-to-apply YAML files. Follow the interactive path in [`GKE_STEP_BY_STEP_GUIDE.md`](../GKE_STEP_BY_STEP_GUIDE.md) (Steps 6–10) or use the fast deploy script below.

## Quick deploy

```powershell
# From repo root, after GKE cluster is created and kubeconfig is set:
.\k8s\deploy.ps1
```

## Files

| File | Purpose |
|------|---------|
| `namespace.yaml` | Creates `employee-ns` namespace |
| `secret.yaml` | DB credentials (base64-encoded) |
| `configmap.yaml` | DB host/port/service config |
| `oracle/service.yaml` | Internal headless Service for Oracle |
| `oracle/statefulset.yaml` | Oracle DB with PVC (1 pod) |
| `employee-api/deployment.yaml` | API Deployment 2 pods, probes, resources) |
| `employee-api/service.yaml` | ClusterIP Service (port 80 → 8080) |
| `employee-api/ingress.yaml` | GKE Ingress for external access |
| `employee-api/hpa.yaml` | HPA (min 2, max 3 replicas) |
