# Kubernetes Kustomize Lab

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=for-the-badge)

## Project Overview

This project demonstrates Kubernetes application management across three different environments using Kustomize.

The main objective is to manage environment-specific configurations without duplicating Kubernetes manifests, following the DRY (Don't Repeat Yourself) principle.

## Technologies

- Kubernetes
- Kustomize
- Minikube
- Docker
- NGINX
- Linux (Ubuntu)
- Git and GitHub

## Project Structure

```text
kubernetes-kustomize-lab/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── kustomization.yaml
├── components/
│   ├── autoscaling/
│   └── healthcheck/
├── overlays/
│   ├── dev/
│   ├── test/
│   └── prod/
├── .gitignore
└── README.md
```

## Architecture

The project uses a shared Base configuration, environment-specific Overlays, and reusable Components.

| Environment | Namespace | Host |
|---|---|---|
| Development | dev | dev.local |
| Testing | test | test.local |
| Production | prod | prod.local |

Each environment can be deployed and managed independently.

## Implemented Features

- Base and Overlay architecture
- Namespace isolation
- Resource name prefixes
- Environment-specific image versions
- Replica management
- Strategic Merge and JSON patches
- CPU and memory resource management
- ConfigMap Generator
- Secret Generator
- ConfigMap and Secret hash management
- Volume and VolumeMount configuration
- Ingress-based routing
- Reusable Kustomize Components
- Liveness and Readiness Probes
- Horizontal Pod Autoscaler
- Labels and Annotations
- Rolling Updates and Rollbacks

## Prerequisites

- Minikube
- Docker
- kubectl
- Git

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ahmetistenyilmaz/kubernetes-kustomize-lab.git
cd kubernetes-kustomize-lab
```

Start Minikube:

```bash
minikube start --driver=docker
```

Enable required addons:

```bash
minikube addons enable ingress
minikube addons enable metrics-server
```

## Deployment

Deploy the Development environment:

```bash
kubectl apply -k overlays/dev
```

Deploy the Testing environment:

```bash
kubectl apply -k overlays/test
```

Deploy the Production environment:

```bash
kubectl apply -k overlays/prod
```

## Application Access

Get the Minikube IP address:

```bash
minikube ip
```

Add the following entries to `/etc/hosts`, replacing MINIKUBE_IP with the actual IP address:

```text
MINIKUBE_IP dev.local
MINIKUBE_IP test.local
MINIKUBE_IP prod.local
```

Open the corresponding environment hostname in your browser.

## Safe Deployment Workflow

Preview the generated manifests:

```bash
kubectl kustomize overlays/prod
```

Review configuration changes:

```bash
kubectl diff -k overlays/prod
```

Validate against the Kubernetes API:

```bash
kubectl apply -k overlays/prod --dry-run=server
```

Apply the changes:

```bash
kubectl apply -k overlays/prod
```

Monitor the rollout:

```bash
kubectl rollout status deployment/prod-nginx-app -n prod
```

## Horizontal Pod Autoscaler

The Production environment includes an HPA component with the following configuration:

| Parameter | Value |
|---|---|
| Minimum replicas | 3 |
| Maximum replicas | 10 |
| Target CPU utilization | 70% |

Monitor autoscaling:

```bash
kubectl get hpa -n prod -w
```

## Troubleshooting

```bash
kubectl get pods -A
kubectl get svc -A
kubectl get ingress -A
kubectl get endpointslices -n prod
kubectl top pods -n prod
kubectl get events -n prod
```

Rollback a Deployment:

```bash
kubectl rollout undo deployment/prod-nginx-app -n prod
```

After a rollback, update the source manifests to prevent the faulty configuration from being reapplied.

## Security

This repository is intended for educational and demonstration purposes.

Real credentials, access tokens, and production secrets must not be committed to the repository. Kubernetes Secret encoding is not encryption.

## Future Improvements

- Argo CD integration
- GitOps deployment workflow
- Jenkins CI/CD pipeline
- Prometheus and Grafana monitoring
- Automated manifest validation

## Author

**Ahmet İştenyılmaz**

Computer Programming Graduate | DevOps Enthusiast

GitHub: https://github.com/ahmetistenyilmaz

---

This project was developed as a hands-on learning lab to improve Kubernetes, Kustomize, and DevOps skills.
