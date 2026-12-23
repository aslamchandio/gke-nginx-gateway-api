<div align="center">

# 🚀 GKE NGINX Gateway API

### Production-ready traffic management on Google Kubernetes Engine with **NGINX Gateway Fabric** and the **Kubernetes Gateway API**

[![GKE](https://img.shields.io/badge/Google_Kubernetes_Engine-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/kubernetes-engine)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![NGINX](https://img.shields.io/badge/NGINX_Gateway_Fabric-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://github.com/nginx/nginx-gateway-fabric)
[![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)](https://helm.sh/)

![Gateway API](https://img.shields.io/badge/Gateway_API-v1.6.0-blue?style=flat-square)
![NGF Chart](https://img.shields.io/badge/NGF_Chart-2.7.2-brightgreen?style=flat-square)
![Load Balancing](https://img.shields.io/badge/Load_Balancing-L4_%7C_L7-orange?style=flat-square)

[Architecture](#-architecture) •
[Quick Start](#-installation) •
[Scenarios](#-scenario-a-l4-network-load-balancer--nginx) •
[Troubleshooting](#-troubleshooting)

<br/>

<img src="gatewayapi/p5i.png" alt="Kubernetes Gateway API on GKE: GatewayClasses, Gateways and HTTPRoutes" width="900"/>

</div>

---

## 📖 Overview

This project shows how to run **[NGINX Gateway Fabric](https://github.com/nginx/nginx-gateway-fabric)** (NGF),
an implementation of the [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/), on
**Google Kubernetes Engine (GKE)**. It covers two production patterns for exposing NGINX through Google Cloud load balancing:

| # | Scenario | Traffic Flow | Edge |
|:-:|---|---|---|
| **A** | [`02-GKE-Gateway-API-Nginx-Fabrics-L4`](02-GKE-Gateway-API-Nginx-Fabrics-L4/) | Client → **L4 Network LB** → NGINX → App | NGINX `LoadBalancer` Service |
| **B** | [`01-GKE-Gateway-API-Nginx-Fabrics-L7`](01-GKE-Gateway-API-Nginx-Fabrics-L7/) | Client → **L7 Global App LB** → NGINX (internal) → App | `gke-l7-global-external-managed` Gateway |

## ✨ Key Features

- 🌐 **Gateway API native:** uses `GatewayClass`, `Gateway` and `HTTPRoute` instead of the legacy Ingress
- ⚡ **NGINX Gateway Fabric 2.x:** the control plane and data plane are separate, and NGF provisions a data plane for each Gateway
- 🔒 **Internal NGINX (Scenario B):** `NginxProxy` makes the NGINX Service `ClusterIP`, so it has no public IP
- 🌍 **Global edge (Scenario B):** a Google Global External Application LB, ready for Cloud Armor and managed TLS
- 🧩 **Compatible with GKE-managed CRDs:** adds only the missing `GRPCRoute` CRD, at the version GKE already runs
- 📦 **Pinned Helm install:** a reproducible, versioned chart from the official OCI registry
- 🛠️ **Ops-ready:** includes verification commands, a troubleshooting guide and cleanup steps

> [!IMPORTANT]
> Both scenarios use the same resource names (`myapp3-deployment`, `mygateway1-nginx`,
> `route-nginx-http`) in the `default` namespace. Deploy **one scenario at a time**, and clean it
> up before you switch to the other.

---

## 📑 Table of Contents

- [Architecture](#-architecture)
- [Repository Structure](#-repository-structure)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Scenario A: L4 Network Load Balancer → NGINX](#-scenario-a-l4-network-load-balancer--nginx)
- [Scenario B: GKE L7 Global Load Balancer → NGINX](#-scenario-b-gke-l7-global-load-balancer--nginx)
- [Verification Commands](#-verification-commands)
- [Troubleshooting](#-troubleshooting)
- [Cleanup](#-cleanup)
- [References](#-references)

---

## 🧭 Architecture

### Scenario A: L4 Network Load Balancer (`02-GKE-Gateway-API-Nginx-Fabrics-L4`)

NGINX Gateway Fabric gives its data plane a Service of type `LoadBalancer`. GKE puts a regional
**passthrough Network Load Balancer (L4)** in front of it, and NGINX does all of the L7 routing.

```mermaid
flowchart TB
    C([👤 Client]) -->|HTTP :80| NLB
    subgraph GCP["☁️ Google Cloud"]
        NLB["⚖️ Passthrough Network LB (L4)<br/><i>Service type=LoadBalancer</i>"]
        subgraph GKE["☸️ GKE Cluster"]
            subgraph NGF_NS["nginx-gateway namespace"]
                CP["🎛️ NGF Control Plane<br/>ngf-nginx-gateway-fabric"]
            end
            subgraph DEF["default namespace"]
                DP["🟩 NGINX Data Plane<br/>Gateway: mygateway1-nginx<br/>Svc: mygateway1-nginx-nginx"]
                SVC["🔗 myapp3-service<br/>ClusterIP"]
                P1["📦 myapp3 pod"]
                P2["📦 myapp3 pod"]
                P3["📦 myapp3 pod"]
                P4["📦 myapp3 pod"]
            end
        end
    end
    NLB --> DP
    CP -. configures .-> DP
    DP -->|HTTPRoute: route-nginx-http| SVC
    SVC --> P1 & P2 & P3 & P4
```

### Scenario B: GKE L7 Global Load Balancer (`01-GKE-Gateway-API-Nginx-Fabrics-L7`)

An `NginxProxy` resource makes the NGINX Service `ClusterIP`, so NGINX has **no public IP**. A
GKE-managed Gateway (`gke-l7-global-external-managed`) puts a **Global External Application Load
Balancer** at the edge and forwards traffic to NGINX. NGINX then routes it to the application.

```mermaid
flowchart TB
    C([👤 Client]) -->|HTTP :80| GLB
    subgraph GCP["☁️ Google Cloud"]
        GLB["🌍 Global External Application LB (L7)<br/>Gateway: mygateway1-global<br/><i>gke-l7-global-external-managed</i>"]
        subgraph GKE["☸️ GKE Cluster"]
            subgraph NGF_NS["nginx-gateway namespace"]
                CP["🎛️ NGF Control Plane"]
            end
            subgraph DEF["default namespace"]
                NP["⚙️ NginxProxy: nginx-internal<br/>service.type=ClusterIP"]
                DP["🟩 NGINX Data Plane (internal)<br/>Gateway: mygateway1-nginx<br/>Svc: mygateway1-nginx-nginx"]
                SVC["🔗 myapp3-service<br/>ClusterIP"]
                PODS["📦 myapp3 pods ×4"]
            end
        end
    end
    GLB -->|"HTTPRoute: route-external-global-http<br/>(container-native LB / NEGs)"| DP
    NP -. parametersRef .-> DP
    CP -. configures .-> DP
    DP -->|HTTPRoute: route-nginx-http| SVC
    SVC --> PODS
```

> [!TIP]
> **Why chain two gateways?** The Google L7 load balancer gives you a **global anycast IP**,
> **Google-managed TLS certificates** and **Cloud Armor** (WAF/DDoS) at the edge. NGINX keeps the
> advanced in-cluster routing and traffic policies. NGINX stays private, and only the Google edge
> is exposed to the internet.

### Comparison

| Capability | Scenario A (L4) | Scenario B (L7) |
|---|:-:|:-:|
| Public IP on NGINX | ✅ Yes | ❌ No (internal) |
| Global anycast IP | ❌ Regional | ✅ Global |
| Cloud Armor / WAF | ❌ | ✅ |
| Google-managed certificates | ❌ | ✅ |
| Client source IP preserved at NGINX | ✅ | ⚠️ via `X-Forwarded-For` |
| Setup complexity | 🟢 Low | 🟡 Medium |
| Extra hop / latency | 🟢 Minimal | 🟡 One additional proxy |

---

## 📂 Repository Structure

```
.
├── 01-GKE-Gateway-API-Nginx-Fabrics-L7/
│   ├── 01-myapp3-deployment.yaml         # Sample app (4 replicas)
│   ├── 02-myapp3-clusterip-service.yaml  # ClusterIP Service for the app
│   ├── 03-nginx-proxy.yaml               # NginxProxy: NGINX Service type ClusterIP (internal)
│   ├── 04-nginx-gateway.yaml             # NGINX Gateway (class: nginx) using the NginxProxy
│   ├── 05-gateway-http-route.yaml        # HTTPRoute: NGINX Gateway → myapp3-service
│   ├── 06-gke-gateway.yaml               # GKE Gateway (gke-l7-global-external-managed)
│   └── 07-gke-http-route.yaml            # HTTPRoute: GKE Gateway → NGINX Service
├── 02-GKE-Gateway-API-Nginx-Fabrics-L4/
│   ├── 01-myapp3-deployment.yaml         # Sample app (4 replicas)
│   ├── 02-myapp3-clusterip-service.yaml  # ClusterIP Service for the app
│   ├── 03-nginx-gateway.yaml             # NGINX Gateway (class: nginx) → LoadBalancer Service
│   └── 04-gateway-http-route.yaml        # HTTPRoute: NGINX Gateway → myapp3-service
└── README.md
```

---

## ✅ Prerequisites

| Requirement | Notes |
|---|---|
| GKE cluster | A VPC-native cluster, with Gateway API enabled (`--gateway-api=standard`) |
| `gcloud` CLI | Authenticated against the target project |
| `kubectl` | Configured for the cluster |
| `helm` | v3.8+ (needed for OCI charts) |

### 🔧 Environment Variables

Set these **once per terminal session**. Every command in this guide uses them, so you can copy
and paste the commands as they are, with no placeholders to edit.

```bash
# Find your values
gcloud config get-value project        # → PROJECT_ID
gcloud container clusters list         # → NAME and LOCATION columns

# ---- Edit these three to match your environment ----
export PROJECT_ID="my-gcp-project"
export CLUSTER_NAME="my-gke-cluster"
export LOCATION="us-central1"          # region (us-central1) or zone (us-central1-a)

# ---- Pinned NGINX Gateway Fabric Helm chart version ----
export NGF_VERSION="2.7.2"
```

| Variable | Description | Example |
|---|---|---|
| `PROJECT_ID` | GCP project that hosts the cluster | `my-gcp-project` |
| `CLUSTER_NAME` | GKE cluster name | `my-gke-cluster` |
| `LOCATION` | Cluster region or zone | `us-central1` |
| `NGF_VERSION` | NGINX Gateway Fabric chart version | `2.7.2` |
| `GW_API_VERSION` | Gateway API version installed by GKE (read from the cluster in [Step 1](#step-1-check-the-gateway-api-version-on-gke)) | `v1.6.0` |

### ☸️ Cluster Access

```bash
# 1. Check whether the Gateway API is present, along with its prerequisites
#    (the HTTP Load Balancing add-on and a VPC-native cluster)
gcloud container clusters describe "$CLUSTER_NAME" \
  --location="$LOCATION" \
  --project="$PROJECT_ID" \
  --format="yaml(addonsConfig.httpLoadBalancing, networkConfig.gatewayApiConfig, ipAllocationPolicy.useIpAliases)"
```

Expected output for a cluster that is ready for the Gateway API:

```yaml
addonsConfig:
  httpLoadBalancing: {}
ipAllocationPolicy:
  useIpAliases: true
networkConfig:
  gatewayApiConfig:
    channel: CHANNEL_STANDARD
```

| Field | Ready ✅ | Not ready ❌ |
|---|---|---|
| `addonsConfig.httpLoadBalancing` | `{}` (enabled) | `disabled: true`: enable it with `--update-addons=HttpLoadBalancing=ENABLED` |
| `ipAllocationPolicy.useIpAliases` | `true` (VPC-native) | `false` / missing: the cluster must be VPC-native (recreate it) |
| `networkConfig.gatewayApiConfig.channel` | `CHANNEL_STANDARD` | missing or `CHANNEL_DISABLED`: run Step 2 below |

You can also check this in the Cloud Console: open **Kubernetes Engine → Clusters → *your cluster* → Details → Networking**.

<table>
  <tr>
    <td align="center"><b>GKE cluster: healthy and up to date</b></td>
    <td align="center"><b>Cluster details: Gateway API <code>Enabled</code></b></td>
  </tr>
  <tr>
    <td><img src="gatewayapi/p1.png" alt="GKE clusters overview" width="100%"/></td>
    <td><img src="gatewayapi/p2.png" alt="GKE cluster details showing Gateway API enabled" width="100%"/></td>
  </tr>
</table>

```bash
# 2. Enable the Gateway API (only if Step 1 showed it isn't enabled)
gcloud container clusters update "$CLUSTER_NAME" \
  --gateway-api=standard \
  --location="$LOCATION" \
  --project="$PROJECT_ID"
```

```bash
# 3. Fetch cluster credentials
gcloud container clusters get-credentials "$CLUSTER_NAME" \
  --location="$LOCATION" \
  --project="$PROJECT_ID"

# 4. Confirm the GKE-managed GatewayClasses are present (e.g. gke-l7-global-external-managed)
kubectl get gatewayclass
```

---

## 📥 Installation

### Step 1: Check the Gateway API version on GKE

GKE installs and manages the Gateway API CRDs. Check which bundle version it installed, so that
you add any extra CRDs **at the same version**.

```bash
# Read the version from the cluster and store it for Step 2
export GW_API_VERSION=$(kubectl get crd gateways.gateway.networking.k8s.io \
  -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}')

echo "$GW_API_VERSION"
```

Expected output (example):

```
v1.6.0
```

> [!WARNING]
> Do **not** install the full upstream Gateway API CRD bundle on GKE. The CRDs are managed by
> GKE, and overwriting them can break the GKE Gateway controller.

### Step 2: Install the missing GRPCRoute CRD

NGINX Gateway Fabric needs the `GRPCRoute` CRD, and GKE doesn't install it. Apply **only** that
CRD, at the version from Step 1:

```bash
# Uses $GW_API_VERSION from Step 1, so the CRD always matches what GKE installed
kubectl apply -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GW_API_VERSION}/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml"

# Verify
kubectl get crd grpcroutes.gateway.networking.k8s.io
```

### Step 3: Install NGINX Gateway Fabric

Install NGF with Helm from the official OCI registry, pinned to a specific chart version:

```bash
# Optional: confirm that the chart version exists
helm show chart oci://ghcr.io/nginx/charts/nginx-gateway-fabric --version "$NGF_VERSION"

# Install
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --version "$NGF_VERSION" \
  --create-namespace \
  -n nginx-gateway
```

> [!NOTE]
> To upgrade later, change `NGF_VERSION` and run
> `helm upgrade ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric --version "$NGF_VERSION" -n nginx-gateway`.
> Then update the version badge at the top of this README to match.

### Step 4: Verify the installation

```bash
# Control-plane pod should be Running
kubectl get pods -n nginx-gateway

# The "nginx" GatewayClass should report ACCEPTED=True
kubectl get gatewayclass nginx
kubectl describe gatewayclass nginx

# Controller logs
kubectl logs -n nginx-gateway deploy/ngf-nginx-gateway-fabric
```

---

## 🔷 Scenario A: L4 Network Load Balancer → NGINX

```bash
cd 02-GKE-Gateway-API-Nginx-Fabrics-L4

# 1. Deploy the sample application
kubectl apply -f 01-myapp3-deployment.yaml
kubectl apply -f 02-myapp3-clusterip-service.yaml

# 2. Create the NGINX Gateway and HTTPRoute
kubectl apply -f 03-nginx-gateway.yaml
kubectl apply -f 04-gateway-http-route.yaml

# 3. Wait until the Gateway is Programmed and has an external address
kubectl get gateway mygateway1-nginx -w

# 4. Test
curl http://$(kubectl get gateway mygateway1-nginx -o jsonpath='{.status.addresses[0].value}')
```

NGF creates the data-plane Deployment and a `LoadBalancer` Service named
`mygateway1-nginx-nginx` (`<gateway-name>-<gatewayclass-name>`):

```bash
kubectl get deploy,svc mygateway1-nginx-nginx
```

---

## 🔶 Scenario B: GKE L7 Global Load Balancer → NGINX

```bash
cd 01-GKE-Gateway-API-Nginx-Fabrics-L7

# 1. Deploy the sample application
kubectl apply -f 01-myapp3-deployment.yaml
kubectl apply -f 02-myapp3-clusterip-service.yaml

# 2. Create the NginxProxy (makes the NGINX Service ClusterIP / internal)
kubectl apply -f 03-nginx-proxy.yaml

# 3. Create the NGINX Gateway and its HTTPRoute to the app
kubectl apply -f 04-nginx-gateway.yaml
kubectl apply -f 05-gateway-http-route.yaml
kubectl get gateway mygateway1-nginx -w

# 4. Confirm the NGINX Service is ClusterIP (no external IP)
kubectl get svc mygateway1-nginx-nginx

# 5. Create the GKE Global External Gateway and route it to the NGINX Service
kubectl apply -f 06-gke-gateway.yaml
kubectl apply -f 07-gke-http-route.yaml

# 6. Wait for the Google load balancer to be provisioned (it can take several minutes)
kubectl get gateway mygateway1-global -w

# 7. Test through the global load balancer
curl http://$(kubectl get gateway mygateway1-global -o jsonpath='{.status.addresses[0].value}')
```

### ✅ Result in the Cloud Console

Open **Kubernetes Engine → Gateways, Services & Ingress**.
- The **GKE Gateway** (`mygateway1-global`) shows **Healthy** with an external IP.
- The **NGINX Gateway** (`mygateway1-nginx`) shows **Programmed** with an internal IP only.
- Both **HTTPRoutes** show **Ok** and are attached to their gateways.

<table>
  <tr>
    <td align="center"><b>Gateways: GKE L7 global (external) + NGINX (internal)</b></td>
  </tr>
  <tr>
    <td><img src="gatewayapi/p3.png" alt="GKE console Gateways tab showing mygateway1-global Healthy and mygateway1-nginx Programmed" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><b>HTTPRoutes: attached to their gateways</b></td>
  </tr>
  <tr>
    <td><img src="gatewayapi/p4.png" alt="GKE console Routes tab showing route-external-global-http and route-nginx-http Ok" width="100%"/></td>
  </tr>
</table>

---

## 🔍 Verification Commands

```bash
# All Gateways and HTTPRoutes across namespaces
kubectl get gateway,httproute -A

# Detailed status (look for Accepted / Programmed / ResolvedRefs conditions)
kubectl describe gateway mygateway1-nginx
kubectl describe httproute route-nginx-http

# Scenario B only
kubectl describe gateway mygateway1-global
kubectl describe httproute route-external-global-http

# Backend endpoints
kubectl get endpointslices -l kubernetes.io/service-name=myapp3-service
```

---

## 🩺 Troubleshooting

| Symptom | Likely cause | How to check / fix |
|---|---|---|
| `gatewayclass nginx` not `Accepted` | NGF not running, or a CRD is missing | `kubectl get pods -n nginx-gateway`; check that `grpcroutes.gateway.networking.k8s.io` exists |
| NGF controller logs show `GRPCRoute` errors | GRPCRoute CRD missing or wrong version | Repeat [Step 2](#step-2-install-the-missing-grpcroute-crd) with the version from Step 1 |
| Gateway not `Programmed` / no address | LB still provisioning, or quota / firewall issue | `kubectl describe gateway <name>`; `kubectl get events --sort-by=.lastTimestamp` |
| HTTPRoute not `Accepted` | Wrong `parentRefs` name/namespace | `kubectl describe httproute <name>` |
| `ResolvedRefs=False` on HTTPRoute | Backend Service name/port is wrong | Check `kubectl get svc`; in Scenario B the backend must be `mygateway1-nginx-nginx:80` |
| `404` from NGINX | No route matches the host/path | Check the HTTPRoute `hostnames` / `matches` |
| `502` / `503` | No ready endpoints, or pods are being OOMKilled | `kubectl get pods -l app=myapp3`; `kubectl get endpointslices`; review the resource limits |
| Scenario B: GKE LB returns `502` | Health checks failing against NGINX | Check the backend health in Cloud Console → Load Balancing; allow the health-check ranges `35.191.0.0/16` and `130.211.0.0/22` through the firewall |
| Scenario B: GKE Gateway stuck | Gateway API not enabled, or cluster isn't VPC-native | `kubectl get gatewayclass`; `gcloud container clusters describe "$CLUSTER_NAME" --location="$LOCATION" --format='value(networkConfig.gatewayApiConfig)'` |

---

## 🧹 Cleanup

```bash
# Scenario B
kubectl delete -f 01-GKE-Gateway-API-Nginx-Fabrics-L7/

# Scenario A
kubectl delete -f 02-GKE-Gateway-API-Nginx-Fabrics-L4/

# Uninstall NGINX Gateway Fabric
helm uninstall ngf -n nginx-gateway
kubectl delete namespace nginx-gateway

# Optional: remove the GRPCRoute CRD (only if nothing else uses it)
kubectl delete crd grpcroutes.gateway.networking.k8s.io
```

---

## 📚 References

- [NGINX Gateway Fabric documentation](https://docs.nginx.com/nginx-gateway-fabric/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [GKE Gateway API overview](https://cloud.google.com/kubernetes-engine/docs/concepts/gateway-api)
- [GKE GatewayClass capabilities](https://cloud.google.com/kubernetes-engine/docs/how-to/gatewayclass-capabilities)

---

<div align="center">

**Built with ☸️ Kubernetes · 🟩 NGINX · ☁️ Google Cloud**

If this project helped you, please consider giving it a ⭐

</div>
