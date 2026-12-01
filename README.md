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
