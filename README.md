# k8s-homelab

Kubernetes manifests for a small, self-hosted web application, built to practise real cluster workflows on a local cluster (kind, minikube, or k3s). Demonstrates Deployments, Services, Ingress, ConfigMaps, Secrets, autoscaling, and Kustomize overlays.

## What it demonstrates
- **Deployment** with multiple replicas, liveness/readiness probes, and resource requests/limits
- **Service** (ClusterIP) fronting the pods
- **Ingress** for host-based routing
- **ConfigMap** for app configuration and a **Secret** (example, no real values) for credentials
- **HorizontalPodAutoscaler** scaling on CPU
- **Kustomize** base + `dev` overlay

## Layout

    apps/web/                  # raw manifests
    kustomize/base/            # kustomize base
    kustomize/overlays/dev/    # dev overlay

## Run it locally

```bash
# spin up a local cluster (example: kind)
kind create cluster --name homelab

# apply the raw manifests...
kubectl apply -f apps/web/

# ...or via kustomize
kubectl apply -k kustomize/overlays/dev

kubectl get pods,svc,ingress -n web
```

## Notes
- `apps/web/secret.example.yaml` holds placeholder values only. Copy to `secret.yaml` (gitignored) and set real values.
- The Ingress assumes an ingress controller (for example ingress-nginx) is installed in the cluster.
- The HPA requires the metrics-server to be running.
