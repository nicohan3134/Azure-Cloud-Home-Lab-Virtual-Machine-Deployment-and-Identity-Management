# Azure-Cloud-Home-Lab-Virtual-Machine-Deployment-and-Identity-Management

This project demonstrates the deployment and configuration of a secure Azure cloud environment using the Azure Free Tier. The lab simulates real-world IT support and cloud administration tasks, including identity management, networking configuration, virtual machine deployment, monitoring, backups, and command-line management.

The objective of this lab was to build foundational cloud infrastructure skills aligned with entry-level IT support and cloud operations roles.

## Environment Architecture

- Cloud Provider: Microsoft Azure (Free Tier)
- Resource Group: `rg-azure-homelab`
- Virtual Network: `vnet-homelab`
- Subnet: `subnet-workstations`
- Virtual Machine: Windows 10/11
- Identity Platform: Microsoft Entra ID
- Backup Vault: Recovery Services Vault
- Monitoring: Azure Monitor / VM Insights
- Management Interface: Azure Portal and Azure CLI

---

## Identity and Access Management

### Microsoft Entra ID Configuration

- Created multiple test user accounts
- Created security group (`Lab-Users`)
- Assigned users to group for centralized management
- Practiced basic role-based access concepts

### Security Defaults

- Enabled Security Defaults in Entra ID
- Enforced Multi-Factor Authentication (MFA)
- Strengthened account security using free-tier capabilities

---

## Networking Configuration

### Virtual Network Deployment

- Created Virtual Network with address space `10.0.0.0/16`
- Configured subnet `10.0.1.0/24`
- Attached VM to isolated subnet

### Network Security Hardening

- Configured Network Security Group (NSG) rules
- Restricted RDP access to specific public IP
- Reduced attack surface by limiting inbound traffic

---

## Virtual Machine Deployment

### Windows Virtual Machine

- Deployed Windows client VM using free-tier compatible size
- Configured administrator credentials
- Connected via Remote Desktop Protocol (RDP)
- Verified successful provisioning and networking

---

## Monitoring and Observability

### Azure Monitor

- Enabled VM Insights
- Monitored CPU usage and availability
- Reviewed performance metrics

### Log Review

- Examined system and security logs
- Observed event logging structure
- Practiced troubleshooting workflow using event data

---

## Backup and Recovery

### Recovery Services Vault

- Created Recovery Services Vault
- Configured VM backup policy
- Performed on-demand backup
- Reviewed restore options

## Azure CLI Usage

Installed Azure CLI locally and executed management commands:

```bash
az login
az group list
az vm list  sd


