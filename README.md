# my-enterprise-homelab

# Enterprise Virtual Home-Lab & SOC Deployment
An isolated, enterprise-grade virtual network environment built on a single physical host to simulate enterprise Systems Administration and Security Operations Center (SOC) workflows.

## Project Overview & Objective
This project demonstrates the deployment of a hardened enterprise network built on a single HP ProDesk 400 G3 utilizing Proxmox VE. The goal is to build, secure, monitor, and simulate attacks against a hybrid Active Directory and Linux Environment.

### Key Deliverables Proven
**Hypervisor Management:** Proxmox VE installation, LXC container deployment, and resource optimization.

**Network Engineering:** Virtual routing via OPNsense, VLAN segmentation, and firewall ACL creation.

**Systems Administration:** Windows Server Core Active Directory deployment, Group Policy hardening, and PowerShell automation.

**Security Operations:** Centralized log collection with Wazuh SIEM, Windows Sysmon engineering, and attack emulation.

## Topology



## Phase Implementation Progress
**Phase 1: Hypervisor & Networking** | In Progress | Installed Proxmox VE; Deployed OPNsense with WAN/LAN; Configured VLANS.

**Phase 2: Active Directory** | Planned | Deploying Windows Server Core; Scripting user Creation.

**Phase 3: SOC Integration** | Planned | Deploying Wazuh via Docker; Configuring Sysmon forwarding.

**Phase 4: Adversary Simulation** | Planned | Executing Atomic Red Team tests; Writing custom Wazuh rules.

## Performance & Resource Tuning (16GB RAM Constraints)
Operating on a physical limit of 16GB RAM, the following engineering optimizations were implemented to maintain system stability:
1. **Headless Active Directory:** Deployed Windows Server in **Core mode** (No GUI) to reduce DC idle footprint from 4GB to 1.7GB.

2.  **Endpoint Optimization:** Utilized AtlasOS playbooks on the Windows Client, lowering idle RAM to 1.5GB.

3.  **Containerization:** Deployed Kali Linux as an LXC container and Wazuh via Docker to eliminate hypervisor overhead.
