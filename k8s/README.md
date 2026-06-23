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
