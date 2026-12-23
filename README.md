# gke-nginx-gateway-api

Production-grade setup of **NGINX Gateway Fabric** — an implementation of the
[Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) — on a **private GKE cluster**,
provisioned with Terraform and delivered via GitOps (ArgoCD).

---

## Architecture

```
                 Internet
                    │
          ┌─────────▼──────────┐
          │  Cloud Armor (WAF) │
          └─────────┬──────────┘
                    │
          ┌─────────▼──────────┐
          │ GCP L4 Load Balancer│  (Service type=LoadBalancer)
          └─────────┬──────────┘
                    │
   ┌────────────────▼─────────────────────────────┐
   │            Private GKE Cluster (VPC)          │
   │                                               │
   │  ┌─────────────────────────────────────────┐  │
   │  │ nginx-gateway namespace                 │  │
   │  │  NGINX Gateway Fabric (control + data)  │  │
   │  └───────────────┬─────────────────────────┘  │
   │                  │ Gateway / HTTPRoute         │
   │      ┌───────────┴───────────┐                 │
   │  ┌───▼────┐             ┌────▼───┐             │
   │  │ app-a  │             │ app-b  │             │
   │  └────────┘             └────────┘             │
   └───────────────────────────────────────────────┘
```

## Features

- Private GKE cluster (private nodes, no public node IPs) with Workload Identity
- Kubernetes Gateway API (`GatewayClass`, `Gateway`, `HTTPRoute`) instead of legacy Ingress
- NGINX Gateway Fabric installed via Helm
- TLS termination with cert-manager
- Path / host-based routing, traffic splitting (canary), header matching
- GitOps deployment with ArgoCD
- NetworkPolicies, RBAC, Pod Security Standards (`restricted`)
- Observability: Prometheus metrics, Grafana dashboards, Loki logs

## Repository Structure (planned)

```
.
├── terraform/            # VPC, private GKE cluster, IAM (remote GCS backend)
│   ├── modules/
│   └── envs/{dev,stage,prod}/
├── helm/                 # NGINX Gateway Fabric values per environment
├── manifests/
│   ├── gateway/          # GatewayClass, Gateway
│   ├── routes/           # HTTPRoute examples
│   └── apps/             # Sample backend apps
├── argocd/               # ArgoCD Applications / ApplicationSets
└── .github/workflows/    # CI (fmt, validate, lint) using OIDC / WIF
```

## Prerequisites

- GCP project with billing enabled
- `gcloud`, `kubectl`, `helm`, `terraform` (>= 1.6)
- Permissions to create VPC, GKE and IAM resources

## Quick Start

```bash
# 1. Authenticate (no static keys)
gcloud auth login
gcloud auth application-default login

# 2. Provision infrastructure
cd terraform/envs/dev
terraform init
terraform plan -out=tfplan
terraform apply tfplan

# 3. Get cluster credentials
gcloud container clusters get-credentials <CLUSTER_NAME> --region <REGION> --project <PROJECT_ID>

# 4. Install Gateway API CRDs
kubectl kustomize "https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v2.0.0" | kubectl apply -f -

# 5. Install NGINX Gateway Fabric
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --create-namespace -n nginx-gateway \
  -f helm/values-dev.yaml

# 6. Deploy Gateway and routes
kubectl apply -f manifests/gateway/
kubectl apply -f manifests/apps/
kubectl apply -f manifests/routes/
```

### Example Gateway + HTTPRoute

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: All
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-route
  namespace: default
spec:
  parentRefs:
    - name: web-gateway
      namespace: nginx-gateway
  hostnames:
    - "app.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: app-a
          port: 80
          weight: 90
        - name: app-b
          port: 80
          weight: 10
```

## Troubleshooting

| Symptom | Check |
|---|---|
| `Gateway` not `Programmed` | `kubectl describe gateway web-gateway -n nginx-gateway` |
| `HTTPRoute` not `Accepted` | `kubectl describe httproute app-route` — check `parentRefs` and `allowedRoutes` |
| No external IP | `kubectl get svc -n nginx-gateway` and check firewall rules / quotas |
| 404 from NGINX | Hostname / path mismatch in HTTPRoute |
| 502 / 503 | Backend Service endpoints: `kubectl get endpointslices` ; check NetworkPolicies |
| Controller errors | `kubectl logs -n nginx-gateway deploy/ngf-nginx-gateway-fabric` |

## License

MIT
