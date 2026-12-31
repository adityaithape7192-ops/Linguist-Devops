<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:4338CA,100:06B6D4&height=220&section=header&text=LinguistAI&fontSize=58&fontColor=ffffff&animation=fadeIn&desc=AI%20Translation%20%7C%20Cloud%20%26%20DevOps&descSize=20" alt="LinguistAI"/>
![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=700&lines=AI+Translation+%26+Chat;Cloud-Native+DevOps;Automated+CI%2FCD+on+AWS+EKS)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![CI](https://github.com/adityaithape7192-ops/Linguist-Devops/actions/workflows/ci.yml/badge.svg)
![CD](https://github.com/adityaithape7192-ops/Linguist-Devops/actions/workflows/cd.yml/badge.svg)
![Security](https://github.com/adityaithape7192-ops/Linguist-Devops/actions/workflows/security-scan.yml/badge.svg)
</div>
---
🚀 Overview
LinguistAI is a language translation and chat application with a full-stack cloud delivery setup. The repository combines a React/TypeScript client, Node.js API, AI integration and MongoDB with infrastructure-as-code, container orchestration and automated delivery workflows.
✨ Application features
AI-assisted translation and language practice
Real-time chat with Socket.IO and conversation history
Authentication and premium subscription flows
Admin dashboard and payment integration
Prometheus metrics and application health endpoints
🏗️ Architecture
```mermaid
flowchart TD
    U[User] --> ALB[AWS ALB / Ingress]
    ALB --> C[React Client / Nginx]
    ALB --> S[Node.js / Express API]
    C --> S
    S --> DB[(MongoDB Atlas)]
    S --> AI[Google Gemini API]
    S --> P[Razorpay]
    G[GitHub Actions] --> H[Docker Hub]
    H --> E[Amazon EKS]
    E --> C
    E --> S
    T[Terraform] --> E
    M[Prometheus / Grafana] -.-> E
    SM[AWS Secrets Manager] -.-> E
```
Conceptual architecture based on repository configuration; deployment requires cloud resources and configuration.
🛠️ Technology stack
Layer	Technologies
Frontend	React 19, TypeScript, Vite, Tailwind CSS
Backend	Node.js, Express 5, Socket.IO
AI & data	Gemini API, MongoDB Atlas, Mongoose
Cloud	AWS VPC, EKS, IAM, Secrets Manager
Infrastructure	Terraform, Ansible, Helm
Delivery	Docker, Compose, GitHub Actions, Kustomize
Observability	Prometheus, Grafana, CloudWatch
Security	Trivy, OWASP Dependency-Check, TruffleHog, SonarCloud
📁 Repository structure
The application and infrastructure live in `linguistai-devops-main/`.
```text
linguistai-devops-main/
├── .github/workflows/     # CI, CD, security scans
├── client/                # React + TypeScript frontend
├── server/                # Express API, tests, Socket.IO
├── terraform/
│   ├── environments/     # dev and prod
│   └── modules/            # VPC, EKS, security
├── kubernetes/
│   ├── base/               # Deployments, services, ingress, HPA
│   └── overlays/           # dev and prod
├── ansible/                # Inventory, roles, playbooks
├── monitoring/             # Prometheus, Grafana, CloudWatch
├── security/               # Policies and Trivy configuration
├── scripts/                # Health checks, backup, rotation
├── docker-compose.yml
└── docker-compose.prod.yml
```
⚙️ CI/CD pipeline
```mermaid
flowchart LR
    A[Push / PR] --> B[Lint]
    B --> C[Tests + Coverage]
    C --> D[SonarCloud on push]
    D --> E[Build & Push Docker Images]
    E --> F[Trivy Scan]
    F --> G[CD after successful main CI]
    G --> H[Deploy EKS with Kustomize]
    H --> I[Rollout & Health Check]
```
CI: pushes to `main` and `dev`, and pull requests to `main`.
CD: follows successful CI on `main`; deploys to the configured dev EKS cluster using AWS OIDC credentials.
Security: weekly and manual dependency audits, Trivy image scans, OWASP checks and TruffleHog scanning.
CI lint and Trivy steps are currently configured not to block on findings; review the reports.
🐳 Run locally
Prerequisites: Git, Docker and Docker Compose; valid service credentials for the features you use.
```bash
git clone https://github.com/adityaithape7192-ops/Linguist-Devops.git
cd Linguist-Devops/linguistai-devops-main
cp .env.example .env
# Edit .env with your own credentials before starting
docker compose up -d --build
```
Client: http://localhost:5173
Server health: http://localhost:5000/health
Metrics: http://localhost:5000/metrics
```bash
docker compose ps
docker compose logs -f
docker compose down
```
🧪 Testing
```bash
cd server
npm ci
npm run test:coverage
```
For the client, run `npm ci --legacy-peer-deps` and `npm run build` from `client/`.
☁️ Cloud infrastructure
Terraform includes separate dev and prod environments and reusable VPC, EKS and security modules. The configuration uses an S3 state backend and DynamoDB locking. Review backend settings, AWS permissions and costs before provisioning.
```bash
cd terraform/environments/dev
terraform init
terraform plan
```
Kubernetes manifests use Kustomize overlays. The CD workflow targets the dev overlay; the prod overlay is also provided. Ansible includes bastion setup and monitoring playbooks.
📊 Observability & operations
`/metrics` exposes Prometheus metrics, including HTTP requests and Socket.IO connections.
Grafana dashboard and Prometheus values are in `monitoring/`.
`scripts/health-check.sh` checks HTTP endpoints and, when available, Kubernetes pods.
Backup and secret rotation scripts are provided; review before running.
🔐 Configuration
Copy `.env.example` to `.env` and configure MongoDB, Gemini, JWT, mail and Razorpay credentials as needed. Never commit real secrets. GitHub Actions also requires configured Docker Hub, SonarCloud and AWS secrets.
👤 Author
Aditya Ithape · DevOps Engineer
GitHub · LinkedIn
<div align="center">
⭐ If this project helps you, consider giving it a star.
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=120&color=0:0F172A,50:4338CA,100:06B6D4" alt="Footer"/>
</div>
