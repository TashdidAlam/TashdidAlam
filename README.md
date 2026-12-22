![Tashdid Alam, Azure Automation Engineer, DevOps and Cloud](assets/banner.svg)

**Azure Automation Engineer** at BRAC IT, Dhaka, Bangladesh

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/tashdid-alam68/)
[![Credly](https://img.shields.io/badge/Credly-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/tashdid-alam)
[![Microsoft Learn](https://img.shields.io/badge/Microsoft_Learn-0078D4?style=flat-square)](https://learn.microsoft.com/en-us/users/tashdidalam-5188/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:tashdidnazib@gmail.com)
[![Facebook](https://img.shields.io/badge/Facebook-0866FF?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/TashdidAlam)

I build and automate cloud infrastructure on Azure and AWS, and have 4+ years of experience in cloud and DevOps. My current work is Azure automation with Bicep, Python and Azure DevOps pipelines, plus support for Data Factory, Databricks and Data Lake environments. Before that I led a team of infrastructure engineers at BJIT, where we cut client cloud costs by 20-30%.

## Certifications

| Provider | Certification |
|---|---|
| Microsoft | [DevOps Engineer Expert](https://learn.microsoft.com/en-us/users/tashdidalam-5188/credentials/3da53fab79303083) |
| Microsoft | [Azure Administrator Associate](https://learn.microsoft.com/en-us/users/tashdidalam-5188/credentials/7c328ab7e118215e) |
| Microsoft | [Azure AI Engineer Associate](https://learn.microsoft.com/en-us/users/tashdidalam-5188/credentials/ec28dfcb52f944c9) |
| AWS | [Solutions Architect - Associate](https://www.credly.com/badges/03900b0c-ba6c-40d9-b9c5-1c8fac467a9d) |
| HashiCorp | [Terraform Associate (003)](https://www.credly.com/badges/97da834a-4f60-40e2-8f27-470516497c27) |
| Google Cloud | [Generative AI Leader](https://www.credly.com/badges/d4728f6e-c70c-4f48-b38b-11ae2308eaf4) |
| GitHub | [GitHub Foundations](https://www.credly.com/badges/c087e973-f3bb-4845-a6b8-428847556fb7) |

**Working towards:** AWS Solutions Architect - Professional and Certified Kubernetes Administrator (CKA)

## Skills

| Area | Tools |
|---|---|
| Cloud | Microsoft Azure, AWS, GCP |
| Infrastructure as Code | Bicep, Terraform, ARM templates, CloudFormation |
| CI/CD and GitOps | Azure DevOps, GitHub Actions, Jenkins, GitLab CI, Argo CD |
| Containers | Docker, Kubernetes, AKS, Helm |
| Data platform | Azure Databricks, Data Factory, Data Lake Storage |
| Monitoring | Prometheus, Grafana, Datadog, ELK Stack, Azure Monitor, CloudWatch |
| Scripting | Python, Bash, PowerShell, Groovy |
| Databases and web servers | PostgreSQL, MySQL, MongoDB, Nginx, Apache, Tomcat |

## Featured projects

### [Azure hub-spoke secure workload](https://github.com/TashdidAlam/azure_automation_engineer_assessment)

A private Azure platform in modular Bicep. App Service, Azure SQL, Data Factory and Databricks sit in a spoke network behind Private Endpoints, and the hub holds Bastion, Firewall and private DNS. An Azure DevOps pipeline lints the code, previews changes with What-If, and deploys to dev, staging and production. I tested it live in Azure, then removed the resources.

`Bicep` `Azure DevOps` `Private Endpoints` `Azure Policy` `PowerShell`

```mermaid
flowchart LR
    P[Azure DevOps pipeline] -->|Bicep| HUB
    P -->|Bicep| SPOKE
    subgraph HUB[Hub VNet]
        B[Bastion]
        F[Firewall]
        D[Private DNS zones]
    end
    subgraph SPOKE[Spoke VNet]
        PE[Private Endpoints]
        PE --- A[App Service]
        PE --- S[Azure SQL]
        PE --- ADF[Data Factory]
        PE --- DBX[Databricks]
    end
    HUB <-->|VNet peering| SPOKE
```

### [SecureFin GitOps](https://github.com/TashdidAlam/secureFin-gitops)

GitOps setup for a sample fintech app on AKS. One Helm chart serves dev, staging and production, and an Argo CD ApplicationSet syncs each environment and corrects drift. Pull requests are checked with GitHub Actions. I tested it live in Azure, then removed the resources.

`Argo CD` `Helm` `AKS` `GitHub Actions`

### [KodeKloud Engineer tasks](https://github.com/TashdidAlam/kodekloud_engineer_tasks)

Written solutions to 150+ hands-on tasks, including tasks from the 100 Days of DevOps challenge.

`Linux` `Kubernetes` `Docker` `Ansible` `Jenkins` `Terraform` `Git`

## Experience

| Role | Company | Period |
|---|---|---|
| Azure Automation Engineer | BRAC IT | May 2026 - Present |
| Senior DevOps & Cloud Engineer | BJIT Ltd | Aug 2023 - Apr 2026 |
| Trainee DevOps & Cloud Engineer | BJIT Academy | Apr 2023 - Jul 2023 |
| SQA Intern | a1qa | Jan 2023 - Mar 2023 |
| Network Engineering Intern | BRACNet | Sep 2022 - Dec 2022 |

**Awards at BJIT (TechOps Unit):** Best Performer of the Year 2024-2025, Service Delivery Excellence Q1 2024-2025, Best Performer Q4 2023-2024

**Education:** B.Sc. in Electronics & Communication Engineering, Hajee Mohammad Danesh Science & Technology University, 2022
