# Infraestrutura Azure Kubernetes Service (AKS) com Terraform

Este repositório contém os arquivos de configuração do Terraform para os laboratórios de infraestrutura do Azure Kubernetes Service (AKS), criados por [Ieso Dias](https://github.com/iesodias) em seu curso [DevOps: Automação Sem Enrolação](https://www.udemy.com/course/devops-automacao-sem-enrolacao/).

## 🚀 Visão Geral

O objetivo desta infraestrutura é fornecer um laboraório de cluster Kubernetes pronto para aprendizado, utilizando recursos de baixo custo compatíveis com a camada gratuita da Azure. Além do cluster, a automação reserva um IP público estático para ser utilizado por um Ingress Controller em etapas posteriores.

## 🏗️ Recursos Provisionados

- **Azure Resource Group**: Um grupo de recursos dedicado para organizar os componentes do laboratório.
- **Azure Kubernetes Service (AKS)**:
  - **Pool de Nós**: Configurado com 2 nós `Standard_B2s`, equilibrando performance e custo.
  - **DNS Prefix**: Configurado como `aksfree`.
  - **Identidade**: Utiliza `SystemAssigned` (Managed Identity).
  - **Tags**: Marcado com `Environment = Dev`.
- **Public IP (Standard)**: Um endereço IP estático criado especificamente no grupo de recursos de infraestrutura do AKS (`node_resource_group`) para garantir persistência ao Ingress Controller.

## 📋 Pré-requisitos

Antes de começar, você precisará ter instalado:
- Terraform (>= 1.0)
- Azure CLI
- Uma conta ativa na Azure.

## 🛠️ Execução

1. **Login na Azure**:
   ```bash
   az login
   ```

2. **Inicialização**:
   ```bash
   terraform init
   ```

3. **Formatação**:
   ```bash
   terraform fmt
   ```

4. **Validação**:
   ```bash
   terraform validate
   ```

5. **Planejamento**:
   ```bash
   terraform plan
   ```

6. **Aplicação**:
   ```bash
   terraform apply
   ```

## 🔗 Próximos Passos

Após a conclusão do `apply`, o Terraform exibirá os comandos necessários para obter as credenciais do cluster (`az aks get-credentials`) e o IP público para acesso. O ambiente estará pronto para os yamls dos labs, onde instalaremos as aplicações e recursos de Ingress.

Cada Laboratório possui um .yaml específico para ser aplicado no cluster, garantindo uma experiência prática e direta com Kubernetes e AKS. Ele pode ser acionado utilizando o comando `kubectl apply -f <nome-do-manifesto>.yaml`.