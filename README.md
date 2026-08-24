# Kubernetes Hands-On Labs

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)](https://helm.sh/)
[![Helmfile](https://img.shields.io/badge/Helmfile-GitOps-2C3E50?style=flat-square)](https://helmfile.readthedocs.io/)
[![AWS ECR](https://img.shields.io/badge/AWS-ECR-FF9900?style=flat-square&logo=amazon-ecr&logoColor=white)](https://aws.amazon.com/ecr/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![GitLab](https://img.shields.io/badge/GitLab-Ready-FC6D26?style=flat-square&logo=gitlab&logoColor=white)](https://about.gitlab.com/)

Progressive Kubernetes labs covering core workloads, configuration, networking, storage, private registries, and a multi-service Helm/Helmfile e-commerce stack with monitoring.

---

## Projects

| Lab | Directory | Focus |
|---|---|---|
| **1** | `1. nginx demo/` | Deployment and Service for NGINX (`nginx:1.16`) |
| **2** | `2. mongo demo project/` | MongoDB + Mongo Express with ConfigMap, Secret, and LoadBalancer |
| **3** | `3. ingress demo/` | NGINX Ingress routing to Kubernetes Dashboard |
| **4** | `4. volumes demo/` | Eclipse Mosquitto with ConfigMap and Secret volume mounts |
| **5** | `5. deploy app from AWS ECR/` | Pull a private image from AWS ECR using `imagePullSecrets` |
| **7** | `7. online-shop-microservices/` | Online Boutique via Helm charts, Helmfile, HPA, Redis, and kube-prometheus-stack |

---

## Technologies & Tools

| Category | Tools |
|---|---|
| **Orchestration** | Kubernetes (`Deployment`, `Service`, `Ingress`, `ConfigMap`, `Secret`, `HPA`) |
| **Packaging** | Helm 3, Helmfile, reusable `microservice` and `redis` charts |
| **CLI** | `kubectl`, Helm, Helmfile, AWS CLI |
| **Workloads** | NGINX, MongoDB, Mongo Express, Eclipse Mosquitto, Google Online Boutique |
| **Registry & cloud** | Docker, AWS ECR (`eu-north-1`), Kubernetes `dockerconfigjson` pull secrets |
| **Networking** | ClusterIP / LoadBalancer / NodePort, NGINX Ingress Controller |
| **Observability** | Prometheus Operator, kube-prometheus-stack, Alertmanager |
| **App stack (lab 7)** | Go, Node.js, Python, Java, C#, gRPC, Redis |

---

## Repository Layout

```text
10.kubernetes/
├── 1. nginx demo/
├── 2. mongo demo project/
├── 3. ingress demo/
├── 4. volumes demo/
├── 5. deploy app from AWS ECR/
└── 7. online-shop-microservices/
    ├── charts/microservice/          # Shared Deployment / Service / HPA chart
    ├── charts/redis/
    ├── values/                       # Per-service Helm values
    ├── helmfile.yaml                 # Multi-release install
    ├── config-microservices.yaml     # Plain kubectl manifests
    └── microservices-demo/           # Upstream Online Boutique sources
```

---

## Quick Start

**Prerequisites:** a Kubernetes cluster (`kubectl` context), Helm 3, and (for lab 7) Helmfile.

```bash
# Lab 1 — NGINX
kubectl apply -f "1. nginx demo/"

# Lab 2 — MongoDB + Mongo Express
kubectl apply -f "2. mongo demo project/"

# Lab 7 — Online Boutique (Helmfile)
cd "7. online-shop-microservices"
helmfile apply
```

Do not commit live cluster dumps, kubeconfigs, or registry credentials. Use Kubernetes Secrets and GitLab CI/CD variables for production values.

---

## License

Lab manifests in this repository are provided for learning and demonstration. The Online Boutique application under `7. online-shop-microservices/microservices-demo/` follows its upstream license ([Google Cloud Platform microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)).
