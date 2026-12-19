# Virtual Infrastructure Setup

> **Note:** The core virtualization and base VM infrastructure for this module (Proxmox VE, Windows Server 2022 DC, Windows 11 client, Ubuntu Linux, and isolated `vmbr1` networking) is already built and documented in my **[Active-Directory-Homelab](https://github.com/iamdhruvtripathi/Active-Directory-Homelab)** repository. Rather than rebuilding the hypervisor from scratch, this project leverages that existing base environment and focuses on snapshot management, resource allocation documentation, and day-to-day IT support and administration workflows.

## Base Lab Overview

- In my Proxmox VE environment, I already have the core VMs deployed: **Windows Server 2022** (Domain Controller `DC01` on `vmbr1`), **Windows 11 Pro** (client workstation on `vmbr1`), and **Ubuntu Linux** (`vmbr0` + `vmbr1`).

*(Drop screenshot of Proxmox VM list / summary here)*

## Checking Resources & Networking

- Verified vCPU, RAM, and disk allocations across each VM and confirmed the isolated `vmbr1` network bridge is up and running so all lab traffic stays contained.

*(Drop screenshot of VM Hardware or Network settings here)*

## Taking a Baseline Snapshot

- Before making any changes for Module 02 (Active Directory & User Management), I selected the VM in Proxmox and went to **Snapshots → Take Snapshot**.
- Named it `clean-baseline-before-mod02` so I can always roll back if something breaks.

*(Drop screenshot of Proxmox Snapshot tab here)*

## Testing Snapshot Rollback

- To make sure snapshots actually work, I made a quick test change on the VM, went back to **Snapshots**, selected the baseline, and clicked **Rollback**.
- Verified the VM booted right back into its clean pre-change state.

*(Drop screenshot of Rollback confirmation / restored VM here)*
