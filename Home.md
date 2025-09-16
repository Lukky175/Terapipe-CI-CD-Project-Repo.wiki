# Overview of Project

Hi, My Name Is Lakshit Tyagi, This project showcases the implementation of a **Terraform-based Infrastructure as Code (IaC) pipeline** using **Azure DevOps CI/CD**.  
The goal is to automate infrastructure provisioning on Azure while ensuring **security, cost awareness, compliance, and reliability**.
---
<img width="2231" height="261" alt="CI_CD Diagram drawio" src="https://github.com/user-attachments/assets/cbda9fbe-ca6e-40a7-9cbf-88295efae271" />
---

## Pipeline Stages

**Continuous Integration (CI)**  
- Validation, linting, security scanning, cost estimation, and artifact generation  

**Continuous Deployment (CD)**  
- Applies Terraform plans to provision Azure infrastructure  
- Includes optional approvals and cleanup steps  

---

## Objectives
- Automate infrastructure provisioning using Terraform and Azure DevOps  
- Integrate **security (tfsec)**, **linting (tflint)**, and **cost estimation (Infracost)** into CI  
- Ensure reliable deployments with **Terraform plan → apply** workflow  
- Provide transparency with detailed logs, reports, and artifacts  

---

## Key Features
- End-to-end Terraform workflow *(init → validate → plan → apply → destroy)*  
- Security & compliance checks in CI pipeline  
- Cost visibility with estimation and difference analysis  
- Artifact publishing (release & reports)  
- Automated workspace cleanup  

---

## Tools & Technologies
- **Terraform** (IaC)  
- **Azure DevOps Pipelines** (CI/CD)  
- **Docker** (linting & security tools)  
- **Azure CLI** (resource management)  
- **tfsec, tflint, Infracost** (security, linting, cost)  
- **Bash scripts** (automation, validation, cleanup, logging)  
- **Azure Infrastructure** (Resource Groups, VNets, Subnets, VMs)  

---

📄 This documentation guides you through the **workflow, pipeline configuration, scripts, reports, and deployment process**.
