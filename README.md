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

```mermaid
flowchart LR
    MR[Merge request] --> AI[🤖 AI code review<br/>PR-Agent]
    MR --> P

    subgraph P[GitLab CI pipeline]
        direction LR
        Q[Install & lint] --> SAST[SAST<br/>GitLab template]
        Q --> SG[Semgrep]
        Q --> SQ[SonarQube<br/>quality gate]
        Q --> DEP[Trivy<br/>dependency scan]
        SAST & SG & SQ & DEP --> R1[📄 Report 1<br/>dependencies]
        R1 --> B[Docker build<br/>version from Git tag]
        B --> IMG[Trivy<br/>image scan]
        IMG --> R2[📄 Report 2<br/>container images]
    end

    R2 --> D[Deploy over SSH<br/>docker compose]
    D --> PROD[(VPS<br/>Nginx + Cloudflare)]
```

### The 5 security controls

| # | Control | Tool | What it catches |
|---|---|---|---|
| 1 | **AI code review** | PR-Agent | Logic mistakes, risky changes and misconfigurations, commented directly on the merge request |
| 2 | **SAST** | GitLab SAST template | Known insecure code patterns |
| 3 | **Security rules** | Semgrep | Injection, unsafe APIs, hard-coded secrets, framework-specific issues |
| 4 | **Code quality & security** | SonarQube | Bugs, vulnerabilities, code smells, with a quality gate that can block the pipeline |
| 5 | **Vulnerability scanning** | Trivy | Vulnerable dependencies (before build) and vulnerable OS packages/libraries in images (after build) |

### Delivery steps
- **Automated Docker builds** for every release
- **Versioning from Git tags**: the image version matches the release tag, so every deployment can be traced back to its source
- **Automated deployment** to the VPS over SSH with Docker Compose

### 📄 Two PDF security reports

Raw scanner output is hard to act on, so the pipeline turns findings into **PDF reports that show developers what to fix and in what order**:

| Report | When | Covers |
|---|---|---|
| **Dependencies report** | Before the build | Vulnerable npm packages and code findings |
| **Container images report** | After the build | Vulnerabilities in the built Docker images |

### 💡 What surprised me
The AI code review **flagged mistakes in my own pipeline configuration** that I had missed. Lesson: CI configuration deserves the same review as application code.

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
