<div align="center">

# Enterprise IT Support & Systems Administration Lab

**A hands-on enterprise environment for IT support, Windows administration, infrastructure management, and troubleshooting**

<p>
  <img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox"/>
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server"/>
  <img src="https://img.shields.io/badge/Windows_11-0078D4?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows 11"/>
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu"/>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell"/>
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"/>
</p>

</div>

## 📖 Overview

This project simulates the responsibilities of an IT Support Specialist / Junior Systems Administrator within a small enterprise environment of approximately 10 employees. 

The lab focuses on building, managing, and maintaining virtual enterprise infrastructure while practicing everyday IT administration tasks, including employee account management, Windows troubleshooting, networking, permissions, hardware support, and basic cloud administration. Through hands-on scenarios and practical documentation, the goal is to develop technical skills commonly used in entry-level IT support and systems administration roles.

| 🖥️ Systems Administration | 🛠️ IT Support |
| :--- | :--- |
| Active Directory and Group Policy | Windows desktop troubleshooting |
| User and group management | Hardware and peripheral support |
| DNS, DHCP, and networking | Application and connectivity issues |
| PowerShell administration | Remote support and troubleshooting |
| Virtual infrastructure management | Employee account assistance |

---

## 🧭 Table of Contents

- [🎯 Project Objectives](#-project-objectives)
- [🖥️ Environment & Technologies](#️-environment--technologies)
- [📚 Lab Modules](#-lab-modules)

---

## 🎯 Project Objectives

- Build and maintain a virtual enterprise environment.
- Practice Windows Server and desktop administration.
- Manage employee identities, accounts, groups, and permissions.
- Configure and troubleshoot basic network services.
- Develop practical PowerShell administration skills.
- Investigate common hardware and software issues.
- Understand remote support and security fundamentals.
- Explore Microsoft Entra ID, Azure, and Microsoft 365 administration.

---

## 🖥️ Environment & Technologies

| Category | Technologies |
| :--- | :--- |
| **Virtualization** | Proxmox VE, VirtualBox / VMware |
| **Operating Systems** | Windows Server 2022, Windows 10/11, Ubuntu |
| **Identity Management** | Active Directory, Microsoft Entra ID |
| **Networking** | DNS, DHCP, TCP/IP, VPN |
| **Administration** | PowerShell, Windows Admin Center |
| **Cloud & Productivity** | Microsoft Azure, Microsoft 365 |
| **Troubleshooting** | Event Viewer, Task Manager, Device Manager |

---

## 📚 Lab Modules

### Module 01 — Virtual Infrastructure Setup
Set up and configure a virtual IT environment by managing virtual machines, allocating system resources, configuring network settings, and testing connectivity. Ensure the environment is functional, organized, and ready for future enterprise IT labs.

> **Note:** The core virtualization and base VM infrastructure for this module (Proxmox VE, Windows Server 2022 DC, Windows 11 client, Ubuntu Linux, and isolated `vmbr1` networking) is already built and documented in my **[Active-Directory-Homelab](https://github.com/iamdhruvtripathi/Active-Directory-Homelab)** repository. Rather than rebuilding the hypervisor from scratch, this project leverages that existing base environment and focuses on snapshot management, resource allocation documentation, and day-to-day IT support and administration workflows
