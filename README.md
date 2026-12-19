# ShipSafe: Secure, Self-Monitoring Delivery Platform

A small Flask API delivered through a **DevSecOps CI/CD pipeline**, deployed with **GitOps** on Kubernetes, and watched by **Prometheus + Grafana** with **Discord alerts**.

## Architecture

```mermaid
flowchart LR
  Dev[Developer] -->|git push| GH[GitHub]
  GH --> CI[GitHub Actions]
  CI -->|1 Gitleaks| S1[Secret scan]
  CI -->|2 Trivy| S2[Image scan]
  CI -->|3 push| REG[GHCR registry]
  GH -->|watches k8s/| ARGO[ArgoCD]
  ARGO -->|syncs| K8S[Kubernetes]
  REG -->|image pull| K8S
  K8S --> PROM[Prometheus]
  PROM --> GRAF[Grafana]
  GRAF -->|alert| DISC[Discord]
```

## What it does

| Stage | Tool | Purpose |
|---|---|---|
| App | Flask + Gunicorn | Tiny API with a `/health` endpoint |
| Container | Docker | Portable image |
| CI | GitHub Actions | Runs on every push |
| Security | Gitleaks, Trivy | Pipeline fails on secrets or HIGH/CRITICAL vulnerabilities |
| Registry | GHCR | Image is published only after scans pass |
| CD (GitOps) | ArgoCD | Git is the single source of truth; auto-sync and self-heal |
| Orchestration | Kubernetes | 3 replicas with readiness and liveness probes |
| Monitoring | Prometheus + Grafana | Cluster and pod dashboards |
| Alerting | Grafana + Discord | Alert when a pod cannot start |

## Break-and-recover demo

1. Pushed a bad image tag through Git.
2. Kubernetes kept 3 healthy pods serving traffic (no downtime) while the new pod failed with `ImagePullBackOff`.
3. Grafana detected the failing pod and sent a Discord alert.
4. Fixed it with one Git commit, and ArgoCD restored a healthy state.

## Run it yourself

```bash
docker build -t shipsafe-app ./app
docker run -p 5001:5001 shipsafe-app
```

## Problems I solved

- **Compromised Trivy action tag:** the pinned version was removed after a supply-chain attack, so I moved to a verified safe version.
- **Image pull failures in Kubernetes:** the registry package was private, and flaky downloads cut layers off. I made the package public and pre-pulled the images.
- **Port conflicts on macOS:** AirPlay used port 5000, so I moved the app to 5001.
- **Alert never fired:** the first rule watched unavailable replicas, but the old pods stayed healthy. I rewrote it to watch failing pods.

## Next steps

Terraform for infrastructure as code, and cloud deployment.

## Screenshots

**ArgoCD (GitOps sync)**
![ArgoCD](docs/argocd.png)

**Grafana dashboard**
![Grafana](docs/grafana.png)

**Failed deploy detected (new pod stuck, old pods still serving)**
![Broken pod](docs/broken-pod.png)

**Discord alert**
![Discord alert](docs/discord-alert.png)

## Screenshots

**ArgoCD (GitOps sync)**
![ArgoCD](docs/argocd.png)

**Grafana dashboard**
![Grafana](docs/grafana.png)

**Failed deploy detected (new pod stuck, old pods still serving)**
![Broken pod](docs/broken-pod.png)

**Discord alert**
![Discord alert](docs/discord-alert.png)
