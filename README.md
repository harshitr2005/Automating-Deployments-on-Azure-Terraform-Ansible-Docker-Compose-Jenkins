# 🚀 Commit to Container: A Hands-On DevOps Pipeline
 
> One static site, six ways to ship it: configuration management, infrastructure as code, containers, and CI/CD, all running on a cloud VM.
 
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub_Webhooks-181717?logo=github&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-Ubuntu_VM-0078D4?logo=microsoftazure&logoColor=white)
 
**🐳 Docker Hub image:** `harshitr007/devops-site`
 
---
 
## 📌 Overview
 
This repository takes a simple website and deploys it using the main tools of a modern DevOps workflow. Each task builds on the last, moving from manual deployment toward a fully automated pipeline: **push to GitHub → Jenkins builds the image → image lands on Docker Hub**.
 
Everything runs on an **Azure Ubuntu VM**. The tasks were originally designed around AWS EC2, but when my AWS account was suspended I moved the whole setup to Azure, which also confirmed the workflow isn't tied to a single cloud.
 
## 🏗️ How It Fits Together
 
```mermaid
flowchart LR
    Dev[👩‍💻 git push to main] --> GH[GitHub]
    GH -->|Webhook| J[Jenkins]
    J -->|Checkout + Build| IMG[Docker image]
    IMG -->|Push| DH[(Docker Hub<br/>harshitr007/devops-site)]
    DH -->|Pull| VM[Azure Ubuntu VM]
    VM --> C[Container serving the site]
    TF[Terraform] -.provisions.-> VM
    AN[Ansible] -.configures.-> VM
```
 
## 🗂️ Tasks at a Glance
 
| # | Task | What it demonstrates | Folder |
|---|------|----------------------|--------|
| 1 | **Ansible**: install Docker, pull image, run container | Configuration management, idempotent automation | [`task1-ansible`](./task1-ansible) |
| 2 | **Terraform**: VM with ports 22 and 80, Docker via cloud-init | Infrastructure as code, bootstrapping a server on first boot | [`task2-terraform`](./task2-terraform) |
| 3 | **Docker Compose**: dev and prod environments, optional Watchtower | Multi-environment setup, automatic image updates | [`task3-compose`](./task3-compose) |
| 4 | **Manual deploy**: SSH, pull image, run on port 8080 | The baseline every automation replaces | [`task4-manual-deploy`](./task4-manual-deploy) |
| 5 | **Jenkins pipeline**: checkout, build, push to Docker Hub | Continuous integration | [`task5-jenkins`](./task5-jenkins) (Jenkinsfile in the repo root) |
| 6 | **GitHub webhook**: trigger Jenkins on push to `main` | Event-driven CI, closing the automation loop | [`task6-webhook`](./task6-webhook) |
 
## 📁 Repository Structure
 
```
.
├── app/                  # Site source + Dockerfile
├── task1-ansible/
├── task2-terraform/
├── task3-compose/
├── task4-manual-deploy/
├── task5-jenkins/
├── task6-webhook/
├── Jenkinsfile           # Pipeline definition (Task 5)
└── README.md
```
 
## 🔍 Task Breakdown
 
### 1️⃣ Ansible: Configure a server without touching it
Automates installing Docker on the VM, pulling the image, and running the container, so the result is repeatable instead of a pile of one-off commands.
 
### 2️⃣ Terraform: Infrastructure from code
Provisions the VM with only ports **22 (SSH)** and **80 (HTTP)** open, and installs Docker automatically on first boot through **cloud-init**. Destroy and recreate the environment on demand.
 
### 3️⃣ Docker Compose: Dev and prod from one project
Separate dev and prod environments defined in Compose, with an optional **Watchtower** container that watches for new image versions and updates the running container.
 
### 4️⃣ Manual deploy: Understand it before automating it
SSH into the VM, pull the image, and run it on port **8080**. Doing it by hand first makes it clear what each later task is actually automating.
 
### 5️⃣ Jenkins: Build and publish on every run
A `Jenkinsfile` defines the pipeline: **checkout → build → push to Docker Hub**.
 
### 6️⃣ GitHub webhook: Hands-free CI
A webhook notifies Jenkins on every push to `main`, so a commit is enough to produce a fresh image on Docker Hub.
 
## 🧠 What I Took Away
 
- **Each tool has a job:** Terraform creates the infrastructure, Ansible configures it, Docker packages the app, Jenkins automates the build.
- **Doing it manually first (Task 4) makes the automation make sense** and makes failures much easier to debug.
- **Least-privilege networking:** only the ports the workload needs (22, 80) are opened.
- **Portability:** moving from AWS to Azure mid-project was manageable because the app is containerised and the infrastructure is defined as code.
 
## 🔭 Possible Next Steps
 
- Add a deploy stage so Jenkins updates the running container, not just the registry
- Run Ansible/Terraform from a pipeline instead of a laptop
- Add image tagging by commit SHA and a basic vulnerability scan (e.g. Trivy)
- Terraform remote state and separate dev/prod workspaces
- HTTPS with a domain and Let's Encrypt
 
## 📸 Screenshots
 
_Add proof of each task here (Ansible run, `terraform apply`, Compose services, Jenkins build, webhook delivery, live site)._
 
---
 
**Docker Hub:** `harshitr007/devops-site`
 
