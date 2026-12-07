---
title: AWS ↔ Azure Service Mapping
tags:
  - cross-cloud
  - aws
  - azure
  - reference
---

# AWS ↔ Azure Core Service Mapping

Back to [[cross-cloud/_index|Cross-Cloud]]

Quick-reference comparison to transfer mental models between AWS and Azure. Replace plain names with `[[wikilinks]]` as you write individual service notes in `services/`.

## Identity & Governance

| Concept | AWS | Azure |
| --- | --- | --- |
| Identity & Directory | IAM / IAM Identity Center | Microsoft Entra ID |
| Account / Billing Boundary | AWS Account & Organizations | Tenant, Management Groups & Subscriptions |
| Resource Grouping | Resource Groups / Tags | Resource Groups (mandatory container) |
| Guardrails & Compliance | Service Control Policies (SCPs) & AWS Config | Azure Policy & Blueprints |
| Secrets & Keys | Secrets Manager & KMS | Azure Key Vault |

## Compute

| Concept | AWS | Azure |
| --- | --- | --- |
| Virtual Machines | EC2 | Virtual Machines |
| Auto Scaling | EC2 Auto Scaling | Virtual Machine Scale Sets (VMSS) |
| PaaS Web Hosting | Elastic Beanstalk / App Runner | Azure App Service |
| Serverless Functions | AWS Lambda | Azure Functions |
| Managed Kubernetes | Amazon EKS | Azure Kubernetes Service (AKS) |
| Serverless Containers | ECS / Fargate | Azure Container Apps / ACI |

## Networking

| Concept | AWS | Azure |
| --- | --- | --- |
| Private Network | VPC | Virtual Network (VNet) |
| Firewall Rules | Security Groups & NACLs | Network Security Groups (NSGs) & ASGs |
| L4 / L7 Load Balancing | NLB / ALB | Azure Load Balancer / Application Gateway |
| Global Routing & CDN | Route 53 + CloudFront | Azure DNS + Azure Front Door |
| Dedicated Private Link | Direct Connect | ExpressRoute |
| Private Service Endpoint | VPC Endpoints (PrivateLink) | Private Endpoints (Private Link) |

## Storage & Databases

| Concept | AWS | Azure |
| --- | --- | --- |
| Object Storage | Amazon S3 | Azure Blob Storage |
| Block Storage | Amazon EBS | Azure Managed Disks |
| Managed File Share | Amazon EFS / FSx | Azure Files / NetApp Files |
| Managed Relational DB | Amazon RDS / Aurora | Azure SQL / Flexible Server (PG/MySQL) |
| Globally Distributed NoSQL | DynamoDB | Azure Cosmos DB |
| In-Memory Cache | ElastiCache | Azure Cache for Redis |

## Monitoring & Infrastructure as Code

| Concept | AWS | Azure |
| --- | --- | --- |
| Metrics & Logs | CloudWatch | Azure Monitor & Log Analytics |
| Audit Trail | CloudTrail | Azure Activity Log |
| Native IaC | CloudFormation / CDK | ARM Templates / Bicep |
| Multi-Cloud IaC | Terraform / OpenTofu | Terraform / OpenTofu |
