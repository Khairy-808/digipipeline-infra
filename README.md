# 🏗️ DigiPipeline — Infrastructure Repository

> **Author:** Mohanad Khairy  
> **Project:** DigiPipeline — Production-Grade DevSecOps Platform  
> **Role in Project:** Infrastructure Provisioning & Platform Configuration

---

## 📌 Overview

This repository contains the complete **Infrastructure as Code (IaC)** for the DigiPipeline project — a production-grade DevSecOps platform built on AWS. It provisions and configures all cloud resources needed to run the **AuraWeb** e-commerce microservices application.

The infrastructure is split into two layers:
- **Terraform** — provisions all AWS resources
- **Ansible** — configures and bootstraps everything on top of those resources

---

## 🗺️ Architecture Diagram

```
                          ┌─────────────────────────────────────────┐
                          │           AWS us-east-1 (Production)     │
                          │                                          │
                          │   ┌──────────────────────────────────┐   │
                          │   │              VPC                  │   │
                          │   │                                   │   │
                          │   │  ┌─────────────┐                 │   │
Internet ────────────────────►│  │     ALB     │  (Public Subnet) │   │
                          │   │  └──────┬──────┘                 │   │
                          │   │         │                         │   │
                          │   │  ┌──────▼──────────────────────┐ │   │
                          │   │  │    EKS Cluster (Private)    │ │   │
                          │   │  │  ┌────────┐  ┌──────────┐   │ │   │
                          │   │  │  │ ArgoCD │  │Prometheus│   │ │   │
                          │   │  │  └────────┘  └──────────┘   │ │   │
                          │   │  │  ┌────────┐  ┌──────────┐   │ │   │
                          │   │  │  │App Pods│  │ Karpenter│   │ │   │
                          │   │  │  └────────┘  └──────────┘   │ │   │
                          │   │  └─────────────────────────────┘ │   │
                          │   │                                   │   │
                          │   │  ┌─────────┐   ┌─────────────┐   │   │
                          │   │  │ Bastion │   │     ECR     │   │   │
                          │   │  │  Host   │   │  (Registry) │   │   │
                          │   │  └─────────┘   └─────────────┘   │   │
                          │   └──────────────────────────────────┘   │
                          └─────────────────────────────────────────┘

                          ┌─────────────────────────────────────────┐
                          │        AWS us-west-2 (CI Environment)    │
                          │                                          │
                          │         ┌─────────────────┐             │
                          │         │  Jenkins Server  │             │
                          │         │    (EC2)         │             │
                          │         └─────────────────┘             │
                          └─────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
digipipeline-infra/
│
├── infra/
│   └── terraform/
│       ├── main.tf                  # Root module — calls all sub-modules
│       ├── provider.tf              # AWS provider configuration
│       ├── backend.tf               # Remote state (S3 + DynamoDB lock)
│       ├── variable.tf              # All input variables
│       ├── outputs.tf               # Output values (IPs, ARNs, etc.)
│       ├── terraform.tfvars.example # Example variables file
│       └── modules/
│           ├── vpc/                 # VPC, subnets, routing, NAT gateways
│           ├── iam/                 # IAM roles and policies (least privilege)
│           ├── eks/                 # EKS cluster and node groups
│           ├── bastion/             # Bastion host (secure SSH entry point)
│           ├── karpenter/           # Auto node scaler for EKS
│           ├── ecr/                 # Elastic Container Registry
│           └── jenkins/             # Jenkins CI server on EC2
│
└── ansible/
    ├── ansible.cfg                  # Ansible configuration
    ├── inventories/
    │   └── dev/
    │       ├── hosts.ini            # Target hosts
    │       └── group_vars/
    │           └── all.yml          # Global variables
    └── playbooks/
        ├── 99-run-all-digipipeline.yml  # ← Master playbook (run this)
        ├── 00-ensure-keypairs.yml
        ├── 01-install-argocd.yml
        ├── 03-install-aws-load-balancer-controller.yml
        ├── 04-install-ebs-csi-driver.yml
        ├── 06-install-karpenter.yml
        ├── 09-install-monitoring.yml
        ├── 20-install-jenkins-controller.yml
        ├── 24-install-sonarqube.yml
        ├── 25-install-trivy.yml
        └── ... (30+ playbooks total)
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Terraform** | Infrastructure as Code — provisions all AWS resources |
| **Ansible** | Configuration management — installs and configures platform tools |
| **AWS EKS** | Managed Kubernetes cluster |
| **AWS ECR** | Private Docker image registry |
| **AWS VPC** | Isolated private network |
| **Karpenter** | Automatic Kubernetes node scaling |
| **ArgoCD** | GitOps continuous deployment |
| **Prometheus + Grafana** | Monitoring and observability |
| **SonarQube** | Static code analysis |
| **Trivy** | Container security scanning |
| **Jenkins** | CI pipeline automation |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed and configured:

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.5
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/) >= 2.15
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured with appropriate permissions
- [kubectl](https://kubernetes.io/docs/tasks/tools/) >= 1.28
- Python 3.x (for Ansible)

### Step 1 — Configure AWS Credentials

```bash
aws configure --profile shopease-prod
```

### Step 2 — Set Up Terraform Variables

```bash
cd infra/terraform
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values
```

### Step 3 — Initialize and Apply Terraform

```bash
terraform init
terraform plan
terraform apply
```

This provisions:
- VPC with public/private subnets across 2 AZs
- EKS cluster in private subnets
- Bastion host in public subnet
- ECR repositories for all 10 microservices
- IAM roles with least-privilege permissions
- Karpenter for node autoscaling
- Jenkins EC2 instance in us-west-2

### Step 4 — Run Ansible to Configure Everything

```bash
cd ansible
ansible-playbook playbooks/99-run-all-digipipeline.yml -i inventories/dev/hosts.ini
```

This single command runs all 30+ playbooks in order and sets up the complete platform.

---

## 🔒 Security Design

| Layer | Implementation |
|---|---|
| Network | EKS in private subnets — no direct internet access |
| Access | Single Bastion host as SSH entry point |
| Permissions | IAM least-privilege per component |
| Secrets | Kubernetes Secrets + AWS Secrets Manager |
| Images | Trivy scanning before every deployment |
| Code | SonarQube static analysis on every commit |
| Cluster | ArgoCD self-heal prevents unauthorized manual changes |

---

## 🔗 Related Repositories

| Repository | Description |
|---|---|
| [digipipeline-app](https://github.com/Khairy-808/digipipeline-app) | Application source code (10 microservices) |
| [digipipeline-gitops](https://github.com/Khairy-808/digipipeline-gitops) | Kubernetes manifests and GitOps configuration |

---

## 👤 Author

**Mohanad Khairy**  
DevOps Engineer  
GitHub: [@Khairy-808](https://github.com/Khairy-808)
