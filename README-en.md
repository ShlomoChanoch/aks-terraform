# Azure Kubernetes Service (AKS) Infrastructure with Terraform
This repository contains the Terraform configuration files for the Azure Kubernetes Service (AKS) infrastructure labs, created by [Ieso Dias](https://github.com/iesodias) in his course [DevOps: Automação Sem Enrolação](https://www.udemy.com/course/devops-automacao-sem-enrolacao/).

## 🚀 Overview
The goal of this infrastructure is to provide a Kubernetes cluster lab ready for learning, using low-cost resources compatible with the Azure free tier. In addition to the cluster, the automation reserves a static public IP to be used by an Ingress Controller in later stages.

## 🏗️ Provisioned Resources
- **Azure Resource Group**: A dedicated resource gro-up to organize the lab components.
- **Azure Kubernetes Service (AKS)**:
  - **Node Pool**: Configured with 2 `Standard_B2s` nodes, balancing performance and cost.
  - **DNS Prefix**: Configured as `aksfree`.
  - **Identity**: Uses `SystemAssigned` (Managed Identity).
  - **Tags**: Marked with `Environment = Dev`.
- **Public IP (Standard)**: A static IP address created specifically in the AKS infrastructure resource group (`node_resource_group`) to ensure persistence for the Ingress Controller.

## 📋 Prerequisites
Before starting, you will need to have installed:
- Terraform (>= 1.0)
- Azure CLI
- An active Azure account.

## 🛠️ Execution
1. **Azure Login**:
    ```bash
    az login
    ```

2. **Initialization**:
    ```bash
    terraform init
    ```

3. **Formatting**:
    ```bash
    terraform fmt
    ```

4. **Validation**:
    ```bash
    terraform validate
    ```

5. **Planning**:
    ```bash
    terraform plan
    ```

6. **Application**:
    ```bash
    terraform apply
    ```

## 🔗 Next Steps
After the completion of the apply, Terraform will display the necessary commands to obtain the cluster credentials (az aks get-credentials) and the public IP for access. The environment will be ready for the lab yamls, where we will install the applications and Ingress resources.

Each Lab has a specific .yaml to be applied to the cluster, ensuring a practical and direct experience with Kubernetes and AKS. It can be triggered using the command `kubectl apply -f <manifest-name>.yaml`.
