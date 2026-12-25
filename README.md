# Azure SiteOps — Cloud Infrastructure and IT Operations

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Progress-orange)
![Environment](https://img.shields.io/badge/Environment-Lab-green)

## Project Overview

Azure SiteOps is a hands-on cloud infrastructure project
designed to simulate the IT operations of a manufacturing
organization using Microsoft Azure.

The project demonstrates how cloud infrastructure can
support day-to-day IT operations, improve security,
centralize incident documentation and optimize operational
costs.

This project follows an incremental implementation
approach, beginning with Azure fundamentals and gradually
expanding into cloud administration, automation, security
and architecture.

## Business Scenario

NorthStar Manufacturing is a fictional manufacturing
company operating a production facility and warehouse
in Toronto, Canada.

The organization relies on on-premises infrastructure,
employee workstations, network equipment, barcode scanners
and shared IT resources.

The IT department is evaluating Microsoft Azure to address
the following operational challenges.

- Decentralized storage of IT incident reports
- Risk of accidental data deletion
- Limited infrastructure monitoring
- Inconsistent access management
- Limited visibility into infrastructure costs
- Manual infrastructure management

## Project Objectives

- Design a scalable Azure infrastructure environment.
- Implement resource organization and governance.
- Establish cloud cost monitoring and budget alerts.
- Configure virtual networking and network security.
- Deploy and manage cloud compute resources.
- Implement secure cloud storage.
- Configure identity and access management.
- Monitor infrastructure performance and availability.
- Simulate and troubleshoot IT infrastructure incidents.
- Document implementation procedures and technical decisions.

## Project Information

| Attribute | Details |
|---|---|
| Cloud Provider | Microsoft Azure |
| Primary Region | Canada Central |
| Environment | Development / Lab |
| Industry Scenario | Manufacturing |
| Deployment Method | Azure Portal |
| Current Phase | Azure Fundamentals |
| Project Status | In Progress |
| Author | Pooja Singh |

## Solution Architecture

The following diagram illustrates the Azure SiteOps
infrastructure, including deployed resources and
planned components.

![Azure SiteOps Architecture](Architecture/azure-siteops-architecture.png)

[View editable architecture diagram](Architecture/Azure-SiteOps-Architecture.drawio)

---
## Implementation Progress

### Phase 1 — Azure Fundamentals

- [x] Resource group creation
- [x] Resource naming conventions
- [x] Resource tagging
- [x] Cost management and budget configuration
- [x] Actual and forecasted cost alerts
- [x] GitHub repository creation
- [x] Architecture diagram
- [x] Azure Virtual Network
- [x] Subnet configuration
- [x] Network Security Groups
- [ ] Linux Virtual Machine deployment
- [ ] Azure Storage Account
- [ ] Azure Blob Storage
- [ ] Microsoft Entra ID and Azure RBAC
- [ ] Resource locks and governance
- [ ] Data protection and recovery
- [ ] Azure Monitor
- [ ] Infrastructure troubleshooting
- [ ] Cost optimization and resource cleanup

---

## 01. Resource Group and Governance

### Objective

Establish a centralized management scope for Azure
resources associated with the SiteOps environment.

### Configuration

| Property | Value |
|---|---|
| Resource Group | rg-siteops-dev-cc-01 |
| Location | Canada Central |
| Environment | Lab |

### Resource Naming Convention

`rg-siteops-dev-cc-01`

| Component | Description |
|---|---|
| rg | Resource Group |
| siteops | Project Name |
| dev | Development Environment |
| cc | Canada Central |
| 01 | Resource Instance Number |

### Resource Tags

| Tag Name | Value |
|---|---|
| Project | SiteOps |
| Environment | Lab |
| Owner | LabUser |

### Design Decisions

- Created a dedicated resource group to simplify resource
  management and lifecycle operations.
- Selected Canada Central to align the lab with the
  organization's Canadian location.
- Implemented a consistent naming convention to improve
  resource identification.
- Applied resource tags to support ownership tracking,
  governance and cost allocation.

### Outcome

Established a dedicated management scope for future
Azure infrastructure deployments.

### Implementation Screenshot

![Azure Resource Group and Tags](Screenshots/01-resource-group.png)

---
## 02. Cost Management and Budget Alerts

### Objective

Establish proactive cost monitoring and minimize
unexpected cloud expenditure during infrastructure
deployment and testing.

### Budget Configuration

| Property | Value |
|---|---|
| Budget Name | budget-siteops-dev |
| Scope | rg-siteops-dev-cc-01 |
| Monthly Budget | CAD $1.00 |
| Reset Period | Monthly |
| Notification Method | Email |

### Alert Configuration

| Alert Type | Threshold | Trigger Amount |
|---|---|---|
| Actual Cost | 50% | CAD $0.50 |
| Actual Cost | 80% | CAD $0.80 |
| Actual Cost | 100% | CAD $1.00 |
| Forecasted Cost | 100% | CAD $1.00 |

### Design Decisions

- Configured a resource-group-level budget to track
  project-specific expenditure.
- Implemented multiple alert thresholds to provide
  early visibility into spending.
- Configured forecasted cost alerts to identify potential
  budget overruns.

### Outcome

Established cost visibility and automated email
notification rules for the Azure lab environment.

### Implementation Screenshot

![Azure Budget and Cost Alerts](Screenshots/02-budget-configuration.png)

### Operational Considerations

Azure budgets provide cost notifications and do not
automatically stop resources or enforce a spending limit.

Billable resources will be reviewed and removed after
testing to minimize unnecessary costs.

---
## 03. Virtual Network and Subnet Configuration

### Objective

Establish a private Azure network to support application
workloads and future infrastructure management services.

### Virtual Network Configuration

| Property | Value |
|---|---|
| Virtual Network | vnet-siteops-dev-cc-01 |
| Resource Group | rg-siteops-dev-cc-01 |
| Region | Canada Central |
| Address Space | 10.10.0.0/16 |
| Total IP Addresses | 65,536 |
| Subnets | 2 |
| DNS | Azure-provided DNS |

### Subnet Configuration

| Subnet | Address Range | Available IPs | Purpose |
|---|---|---|---|
| snet-app | 10.10.1.0/24 | 251 | Application workloads |
| snet-mgmt | 10.10.2.0/24 | 251 | Future management services |

### Design Decisions

- Selected a /16 address space to accommodate future
  infrastructure expansion.
- Created separate subnets for application and
  management workloads.
- Allocated a /24 address range to each subnet.
- Enabled private subnets to prevent default outbound
  internet access.
- Reserved the management subnet for future
  administrative resources.

### IP Address Planning

Each /24 subnet contains 256 IP addresses.
Azure reserves five IP addresses per subnet,
leaving 251 usable IP addresses.

### Outcome

Successfully deployed an Azure Virtual Network with
two private, non-overlapping subnets.

Both subnets are associated with dedicated Network
Security Groups to control network traffic.

### Implementation Screenshots

#### Virtual Network Overview

![Azure Virtual Network](Screenshots/03-virtual-network.png)

#### Subnet Configuration

![Azure Subnet Configuration](Screenshots/04-subnet-configuration.png)

---
## 04. Network Security Groups and Traffic Control

### Objective

Implement network segmentation and restrict unauthorized
access between application and management workloads.

### Network Security Group Configuration

| NSG | Associated Subnet | Address Range |
|---|---|---|
| nsg-app | snet-app | 10.10.1.0/24 |
| nsg-mgmt | snet-mgmt | 10.10.2.0/24 |

### Application Subnet — Inbound Security Rules

| Priority | Rule Name | Source | Port | Action |
|---|---|---|---|---|
| 100 | Allow-SSH-From-Mgmt | 10.10.2.0/24 | TCP 22 | Allow |
| 200 | Deny-SSH-From-Others | Any | TCP 22 | Deny |

Destination subnet: `10.10.1.0/24`

### Management Subnet — Inbound Security Rules

| Priority | Rule Name | Source | Port | Action |
|---|---|---|---|---|
| 200 | Deny-App-To-Mgmt | 10.10.1.0/24 | Any | Deny |

Destination subnet: `10.10.2.0/24`

### Security Design Decisions

- Assigned a dedicated NSG to each subnet.
- Restricted SSH access to the management subnet
  as the permitted source.
- Denied SSH connections from all other sources.
- Blocked new connections initiated by application
  workloads toward the management subnet.
- Retained Azure's default security rules.
- Used rule priorities to enforce specific exceptions
  before broader deny rules.

### Technical Concepts Applied

- Network segmentation
- Least privilege
- Stateful traffic filtering
- Inbound and outbound traffic
- Security rule priorities
- TCP/IP and SSH port configuration

### Outcome

Configured two Network Security Groups and three
custom inbound security rules.

The configuration restricts administrative SSH access
and reduces the risk of unauthorized connections
from application workloads to management resources.

### Validation Status

- [x] Network Security Groups created
- [x] Subnet associations verified
- [x] Custom security rules configured
- [x] Security rule priorities reviewed
- [ ] Connectivity testing with deployed workloads

### Implementation Screenshots

#### Network Security Group Associations

![NSG Associations](Screenshots/05-nsg-association.png)

#### Management Subnet Security Rules

![Management NSG Rules](Screenshots/06-nsg-management-inbound-rules.png)

#### Application Subnet Security Rules

![Application NSG Rules](Screenshots/07-nsg-application-inbound-rules.png)

---

## Future Enhancements

- Azure administration using Azure CLI and PowerShell
- Infrastructure as Code using Bicep and Terraform
- Advanced monitoring using Log Analytics and KQL
- Cloud security and identity management
- CI/CD pipelines using GitHub Actions
- Containerization using Docker and Kubernetes
- High availability and disaster recovery architecture

---

## Project Disclaimer

This is a personal learning and portfolio project
conducted in a dedicated Azure lab environment.

All business scenarios and operational data are fictional.
No confidential employer information or production
infrastructure is used.

## Author

**Pooja Singh**

IT Infrastructure Specialist | Azure Cloud Engineering

- [LinkedIn](https://www.linkedin.com/in/poojasingh25/)
- [GitHub](https://github.com/singh-pooja-VJ)
