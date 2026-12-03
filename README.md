<h1 align="center">🔐 DevSecOps & Cloud Engineering @ Koolny</h1>

<p align="center">
  <b>Security-first CI/CD pipeline · AWS → VPS migration · Kubernetes platform design</b><br/>
  Internship, June 2026 – present
</p>

<p align="center">
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7512139099756068864/"><img src="https://img.shields.io/badge/Read%20the%20LinkedIn%20post-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn post"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI"/>
  <img src="https://img.shields.io/badge/PR--Agent-412991?style=flat-square&logo=openai&logoColor=white" alt="PR-Agent"/>
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white" alt="SonarQube"/>
  <img src="https://img.shields.io/badge/Semgrep-2D3E50?style=flat-square&logo=semgrep&logoColor=white" alt="Semgrep"/>
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white" alt="Trivy"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare"/>
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="Argo CD"/>
</p>

> ℹ️ This repository documents my work. The source code and pipeline configuration belong to Koolny and are not published here.

---

## 📌 Overview

At Koolny I work on making delivery **secure by default**. The core idea:

> Every change is checked automatically before it reaches production, instead of relying on someone remembering to do it.

My three main projects:

1. **A DevSecOps CI/CD pipeline** with 5 security controls and automatic PDF security reports
2. **Migrating the application from AWS to a VPS** to reduce infrastructure costs
3. **Designing a Kubernetes platform** with Terraform, Argo CD and a full observability stack *(in progress)*

---

## 1️⃣ Security-first CI/CD pipeline

The pipeline runs on **GitLab CI** in 5 stages, for the backend and frontend services:

```mermaid
flowchart LR
    subgraph S1[review]
        CR[code_review<br/>🤖 PR-Agent]
    end
    subgraph S2[sonar]
        SQ[sonarqube-check]
    end
    subgraph S3[security]
        SG[semgrep-sast]
        TF[trivy-fs-scan]
        PDF1[generate-security-pdf<br/>📄 report 1]
    end
    subgraph S4[build]
        BB[build:backend]
        BF[build:frontend]
        TIB[trivy-image-backend]
        TIF[trivy-image-frontend]
    end
    subgraph S5[deploy · manual approval]
        DB[deploy:backend:production]
        DF[deploy:frontend:production]
    end
    S1 --> S2 --> S3 --> S4 --> S5
    SG & TF --> PDF1
    BB --> TIB
    BF --> TIF
    TIB & TIF --> PDF2[📄 report 2<br/>container images]
    S5 --> VPS[(VPS<br/>Nginx + Cloudflare)]
```

| Security stages | Build & deploy stages |
|---|---|
| ![Review, sonar and security stages](docs/pipeline-security-stages.jpg) | ![Build and deploy stages](docs/pipeline-build-deploy.jpg) |

### The 5 security controls

| # | Control | Job | What it catches |
|---|---|---|---|
| 1 | **AI code review** | `code_review` (PR-Agent) | Logic mistakes, risky changes and CI misconfigurations, posted as a review guide on the merge request |
| 2 | **Code quality & security** | `sonarqube-check` | Bugs, vulnerabilities and code smells, rated by severity |
| 3 | **SAST** | `semgrep-sast` | Insecure code patterns: injection, unsafe APIs, hard-coded secrets |
| 4 | **Dependency scanning** | `trivy-fs-scan` | Known CVEs in npm dependencies, *before* anything is built |
| 5 | **Container image scanning** | `trivy-image-backend` / `trivy-image-frontend` | CVEs in the built Docker images (OS packages and libraries) |

### Delivery steps
- **Docker builds** for the backend and frontend, **versioned from Git tags** so every deployment traces back to its source
- **Manual approval gate**: production deploys only run when someone clicks to approve them
- **Deployment to the VPS** over SSH with Docker Compose

### 🤖 AI code review in action

PR-Agent posts a **reviewer guide** on every merge request: estimated review effort, tests, security concerns and focus areas.

![PR-Agent review on a merge request](docs/pr-agent-review.jpg)

💡 **What surprised me:** it caught **mistakes in my own pipeline configuration**: duplicated `image:` and `services:` blocks in the Trivy jobs that would have broken CI parsing, and CSS that the PDF engine (WeasyPrint) would not render. Lesson: CI configuration deserves the same review as application code.

### 📊 SonarQube analysis

Issues are classified by software quality (security, reliability, maintainability) and severity, with an estimated fix effort.

![SonarQube issues](docs/sonarqube-issues.jpg)

### 📄 Two PDF security reports

Raw scanner output is hard to act on, so the pipeline turns findings into **PDF reports** (HTML rendered with WeasyPrint) that show developers **what to fix and in what order**:

| Report | When | What it shows |
|---|---|---|
| **Security scan report** | Before the build | Status banner (e.g. *Action needed*), totals by severity, and per-app tables (frontend, admin, mobile) split into **"Fix first: critical"** and **"High: recommended fixes"**, with the version that fixes each package |
| **Image vulnerability report** | After the build | CRITICAL and HIGH findings for the backend and frontend images, generated from the Trivy image jobs |

| Security scan report (dependencies) | Image vulnerability report |
|---|---|
| ![Security scan report](docs/security-report-dependencies.jpg) | ![Trivy image report](docs/trivy-image-report.jpg) |

<sub>Package names are blurred on purpose: they describe a real production system.</sub>

---

## 2️⃣ AWS → VPS migration

Moved the application from AWS to a VPS to cut infrastructure costs, without losing reliability:

```mermaid
flowchart LR
    U([Users]) -->|HTTPS| CF[Cloudflare<br/>DNS · TLS · protection]
    CF --> NG[Nginx<br/>reverse proxy]
    subgraph VPS
        NG --> S1[Next.js app<br/>container]
        NG --> S2[Other services<br/>containers]
    end
```

- **Containerized** all services with Docker and Docker Compose
- **Nginx** as reverse proxy in front of the containers
- **Cloudflare** in front with **HTTPS**
- **Self-healing after reboot**: services restart on their own, with no manual action

---

## 3️⃣ Kubernetes platform design *(in progress)*

Designing the next step for the platform:

- **Terraform** to provision the infrastructure as code
- **Argo CD** for GitOps deployments: Git is the single source of truth
- **Traefik** ingress with **cert-manager** and **Let's Encrypt** for automatic TLS
- **Prometheus + Grafana + Loki** for metrics, dashboards and logs

---

## 🧠 What I learned

- **Security works best inside the delivery process**, not as a final check before release
- Reports only help if developers can act on them: **prioritize findings**
- Treat **CI/CD config as code**: review it, version it, test it
- Production readiness includes the unglamorous parts: **automatic restarts, TLS, reverse proxy**

## 🔗 Related

- 🧪 **Public demo of this pipeline** on a sample Next.js app: *coming soon*
- ☁️ [Locavia cloud infrastructure](https://github.com/MARAM-create/locavia-cloud-infrastructure): OpenStack + Kubernetes + Ansible

## 👩‍💻 Author

**Maram Rabeh**, Cloud · DevOps · DevSecOps engineering student at ESPRIT
[GitHub](https://github.com/MARAM-create) · [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN/)

> Thanks to my supervisor at Koolny, Salma Ben Hadj Ali, and the whole Koolny team for their trust and guidance.
