# Kotlin Sock Shop — End-to-End DevOps CI/CD Project

A containerized **Kotlin + Spring Boot** e-commerce microservice orchestrated on **Kubernetes (`k3s`)** across isolated **Development** and **Production** namespaces with an automated **Jenkins CI/CD pipeline**.

## Architecture Diagram

```text
Developer (Git Push / PR)
        │
        ▼
┌───────────────────┐     Webhook / Poll     ┌─────────────────────────────────────────┐
│      GitHub       │ ─────────────────────► │           Jenkins CI/CD Server          │
│ (kotlin-sock-shop)│                        │  1. Gradle Build & JUnit 5 Unit Tests   │
└───────────────────┘                        │  2. Docker Multi-Stage Build            │
                                             │  3. Push Image to GHCR (ghcr.io)        │
                                             └──────────────┬──────────────────────────┘
                                                            │
                        ┌───────────────────────────────────┴───────────────────────────────┐
                        ▼ (Auto-Deploy on Merge)                                            ▼ (Manual Approval Gate)
        ┌───────────────────────────────┐                                   ┌───────────────────────────────┐
        │   Kubernetes: sock-shop-dev   │                                   │  Kubernetes: sock-shop-prod   │
        │  • 1 Replica + ConfigMap      │                                   │  • 2 Replicas + ConfigMap     │
        │  • NodePort :30081            │                                   │  • NodePort :30082            │
        └───────────────────────────────┘                                   └───────────────────────────────┘
```

## Tech Stack
* **Application:** Kotlin 1.9, Spring Boot 3, Gradle, JUnit 5
* **Containerization & Registry:** Multi-stage Docker (`eclipse-temurin:21-jre-alpine`), GitHub Container Registry (`ghcr.io`)
* **Orchestration:** Kubernetes (`k3s`) on Proxmox Ubuntu 24.04 VM (`grp5-sock-shop-200`)
* **CI/CD:** Jenkins Multibranch Pipeline with automated PR validation and Prod approval gate

## Environments

| Environment | Namespace | Replicas | ConfigMap (`APP_ENV`) | Access URL |
| :--- | :--- | :--- | :--- | :--- |
| **Development** | `sock-shop-dev` | `1` | `development` (`DEBUG`) | `http://grp5-sock-shop:30081` |
| **Production** | `sock-shop-prod` | `2` | `production` (`INFO`) | `http://grp5-sock-shop:30082` |

## Setup & Deployment Instructions
1. **Run Locally:** `./gradlew bootRun` (serves on `http://localhost:8080`).
2. **Run Unit Tests:** `./gradlew test`.
3. **CI/CD Flow:**
   * Open a Pull Request → Jenkins runs `Build Application` and `Unit Tests (UT)` and reports status to GitHub.
   * Merge to `master` → Jenkins builds and pushes `ghcr.io/umeshbankaria-ub/kotlin-sock-shop:<BUILD_NUMBER>`, auto-deploys to `sock-shop-dev` (`:30081`), and pauses for manual approval before rolling out to `sock-shop-prod` (`:30082`).

---

## Detailed Implementation & Operations Guide

### 1. Infrastructure & Network Provisioning
* **Proxmox VM Isolation:** Provisioned an isolated Ubuntu 24.04 VM (`grp5-sock-shop-200`, VM ID `200`, 4 vCPUs, 4 GB RAM, 32 GB disk) tagged `group5` to prevent resource or network interference with other teams.
* **Private Mesh Access:** Connected the VM and developer workstations via **Tailscale** (`100.114.112.3`), providing encrypted SSH (`ssh umesh_bankaria@grp5-sock-shop`) and direct browser access without exposing public ports on the Proxmox host.

### 2. CI/CD Pipeline Explanation (`Jenkinsfile`)
The **Jenkins Multibranch Pipeline (`kotlin-sock-shop-pr`)** automates all 7 stages:
1. **Checkout SCM:** Pulls source code on Pull Requests and `master` merges.
2. **Build Application:** Compiles the Kotlin + Spring Boot artifact via `./gradlew clean assemble` (Java 17 toolchain).
3. **Unit Tests (UT):** Runs JUnit 5 tests (`./gradlew test`) and publishes XML test results in Jenkins.
4. **Build & Push Docker Image (`master` only):** Builds a multi-stage container (`eclipse-temurin:21-jre-alpine`) and pushes `${BUILD_NUMBER}` and `latest` tags to **GitHub Container Registry (`ghcr.io`)**.
5. **Deploy to Dev (`k3s`):** Automatically rolls out 1 replica into the `sock-shop-dev` namespace (`http://grp5-sock-shop:30081`) and waits for rollout health.
6. **Approve Production Deployment:** Pauses at an interactive **Manual Approval Gate (`input`)** before touching Production.
7. **Deploy to Prod (`k3s`):** Rolls out 2 replicas into the `sock-shop-prod` namespace (`http://grp5-sock-shop:30082`) with zero-downtime rolling updates.

### 3. Monitoring & Observability
* **Pipeline & Test Monitoring:** Jenkins Stage View and JUnit Test Result Trends track build duration, pass/fail rates, and console logs per commit.
* **Kubernetes Runtime Health:** Monitored via `k3s kubectl get pods,svc,configmap -n sock-shop-dev` and `-n sock-shop-prod`, `kubectl rollout status` health checks in CI/CD, and `kubectl logs` for container stdout/stderr inspection.

### 4. Security Considerations
* **Credential Management:** GitHub Personal Access Tokens (`github-pat`) are stored encrypted in Jenkins Credentials and masked (`****`) in build logs; no secrets are hardcoded in Git.
* **Least-Privilege `sudo`:** Jenkins is granted `NOPASSWD` `sudo` access strictly for `/usr/local/bin/k3s` via `/etc/sudoers.d/jenkins-k3s`.
* **Network Segmentation:** All cluster and CI/CD ports (`8080`, `30081`, `30082`) are reachable only inside the authenticated Tailscale WireGuard mesh, while Dev and Prod workloads are isolated into separate Kubernetes namespaces.

### 5. Disaster Recovery (DR) Notes
* **Infrastructure & Code as Single Source of Truth:** All application code, `Dockerfile`, `Jenkinsfile`, and Kubernetes manifests (`k8s/dev/`, `k8s/prod/`) are version-controlled in GitHub, while container images are stored immutably in `ghcr.io`.
* **Self-Healing Orchestration:** Kubernetes `Deployment` controllers automatically restart crashed containers and reschedule pods to maintain target replica counts (`1` in Dev, `2` in Prod).
* **Rapid Server Rebuild:** If the VM ever needs replacement, provisioning a fresh Ubuntu 24.04 VM, installing `docker`, `jenkins`, and `k3s`, and re-running the Jenkins `master` pipeline restores both environments within minutes.

### Live Application & Cluster Monitoring (Prometheus + Grafana)
* **Stack:** Deployed `kube-prometheus-stack` (Prometheus, Grafana, Kube-State-Metrics, Node Exporter) via Helm into the `monitoring` namespace.
* **Grafana Dashboard URL:** `http://grp5-sock-shop:30030`
* **Observed Metrics:** Real-time CPU usage, memory consumption, pod restart counts, and network throughput across `sock-shop-dev` and `sock-shop-prod`.
