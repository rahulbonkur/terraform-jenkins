<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=260&section=header&text=INFRASTRUCTURE%20AUTOMATION&fontSize=34&fontColor=ffffff&fontAlignY=38&desc=CLOUD%20%20%E2%80%A2%20%20TERRAFORM%20%20%E2%80%A2%20%20PIPELINE%20ENGINEERING&descSize=14&descAlignY=58&animation=twinkling&color=0:050816,18:a855f7,48:06b6d4,78:22d3ee,100:090b1a&stroke=a855f7&strokeWidth=2" width="100%" alt="INFRASTRUCTURE AUTOMATION"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2800&pause=900&color=a855f7&center=true&vCenter=true&width=760&lines=CLOUD%20%20%E2%80%A2%20%20TERRAFORM%20%20%E2%80%A2%20%20PIPELINE%20ENGINEERING" alt="Animated project tagline"/>

[![GitHub](https://img.shields.io/badge/OPEN%20SOURCE-0B1020?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rahulbonkur/terraform-jenkins) [![Profile](https://img.shields.io/badge/ENGINEER-RAHUL%20BONKUR-111827?style=for-the-badge&logo=github&logoColor=a855f7)](https://github.com/rahulbonkur)

</div>

---

![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white)

A hands-on Infrastructure as Code project that provisions AWS networking resources with Terraform and runs the workflow through a Jenkins Declarative Pipeline.

## What this project demonstrates

- Defining AWS infrastructure as Terraform resources.
- Separating configuration through input variables.
- Using Terraform's init, plan and apply lifecycle.
- Automating infrastructure changes from Jenkins.

## Architecture

```mermaid
flowchart LR
    A[Git repository] --> B[Jenkins pipeline]
    B --> C[Terraform init]
    C --> D[Terraform plan]
    D --> E[Terraform apply]
    E --> F[AWS VPC]
    F --> G[Public subnet]
    F --> H[Private subnet]
    F --> I[Internet gateway]
    I --> J[Route table]
```

## Technology stack

| Technology | Purpose |
|---|---|
| AWS | Cloud infrastructure |
| Terraform | Infrastructure as Code |
| Jenkins | Pipeline orchestration |
| Git | Source control |

## Repository structure

```text
.
├── Jenkinsfile
├── backend.tf
├── main.tf
├── output.tf
├── provider.tf
├── terraform.tfvars
└── variable.tf
```

## Pipeline stages

<details>
<summary>View the Jenkins pipeline stages</summary>

1. **Checkout Code** — retrieve the infrastructure source.
2. **Terraform Init** — initialise providers and backend configuration.
3. **Terraform Plan** — preview proposed infrastructure changes.
4. **Terraform Apply** — apply the Terraform configuration.

</details>

## Run locally

Prerequisites: Terraform CLI, AWS CLI, an AWS account, and credentials configured through a secure profile or environment variables.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Review the plan before applying it. Do not commit AWS access keys, private keys, or real values in `terraform.tfvars`.

## Notes

This repository is a learning project. Review the Terraform configuration and AWS permissions before deploying resources. Remember to destroy lab infrastructure when it is no longer required:

```bash
terraform destroy
```

---
Maintained by **Rahul Bonkur**.
