# Wazuh 5.0.0 Home Lab: OVA Deployment & Windows Endpoint Log Monitoring

![Wazuh OVA Console](Screenshot%202026-12-19%20130142.png)
![Wazuh SSH Session](Screenshot%202026-12-19%20130124.png)
![PowerShell Agent Install](Screenshot%202026-12-19%20130029.png)
![Wazuh Dashboard Agents Summary](Screenshot%202026-12-19%20130105.png)
This repository documents the end-to-end deployment of **Wazuh 5.0.0** using the official all-in-one Virtual Machine (OVA), remote SSH administration, enrollment of a **Windows 10 Enterprise LTSC 2021** endpoint via **Wazuh Agent 5.0.0**, and verification of active log monitoring in the Wazuh Dashboard.

---

## Table of Contents

1. [Official Resources & Documentation](#1-official-resources--documentation)
2. [Architecture & Lab Inventory](#2-architecture--lab-inventory)
3. [Prerequisites & Hardware Requirements](#3-prerequisites--hardware-requirements)
4. [Part 1: Wazuh OVA 5.0.0 Deployment](#4-part-1-wazuh-ova-500-deployment)
5. [Part 2: Accessing the Wazuh VM & Dashboard](#5-part-2-accessing-the-wazuh-vm--dashboard)
6. [Part 3: Generating an Agent Enrollment Token](#6-part-3-generating-an-agent-enrollment-token)
7. [Part 4: Deploying Wazuh Agent 5.0.0 on Windows 10](#7-part-4-deploying-wazuh-agent-500-on-windows-10)
8. [Part 5: Verification & Monitoring Status](#8-part-5-verification--monitoring-status)
9. [Troubleshooting](#9-troubleshooting)
10. [Security Hygiene & Hardening](#10-security-hygiene--hardening)
11. [Next Steps](#11-next-steps)
12. [Repository Structure](#12-repository-structure)

---

## 1. Official Resources & Documentation

* **Wazuh Website:** [https://wazuh.com](https://wazuh.com)
* **Wazuh Installation Guide:** [https://documentation.wazuh.com/current/installation-guide/index.html](https://documentation.wazuh.com/current/installation-guide/index.html)
* **Virtual Machine (OVA) Guide:** [https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
* **Windows Agent Deployment:** [https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)
* **Wazuh 5.0.0 Packages List:** [https://documentation.wazuh.com/current/installation-guide/packages-list.html](https://documentation.wazuh.com/current/installation-guide/packages-list.html)

---

## 2. Architecture & Lab Inventory

Wazuh consists of three central components (**Wazuh indexer**, **Wazuh manager**, and **Wazuh dashboard**) plus the **Wazuh agent** deployed on monitored endpoints. In this lab, all central components run on a single OVA VM.

| Component | Role | Hostname / Agent Name | Agent ID | IP Address | OS / Version | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wazuh Server (OVA)** | Manager, Indexer & Dashboard | `wazuh` | `002` | `192.168.127.150` (`127.0.0.1` self-agent) | Wazuh OVA `5.0.0` (Amazon Linux 2023) | Active |
| **Windows Endpoint** | Log & telemetry collection | `window` | `003` | `192.168.127.130` | Windows 10 Enterprise LTSC 2021 (`10.0.19044.1288`), Agent `5.0.0` | Active |

---

## 3. Prerequisites & Hardware Requirements

* **Host OS:** 64-bit (`x86_64` / `AMD64`) with hardware virtualization enabled in BIOS/UEFI.
* **Hypervisor:** VMware Workstation, VirtualBox, or any OVA-compatible virtualization platform.
* **VM Resources:**
  * *Default OVA allocation:* 8 CPU cores, 16 GB RAM.
  * *Minimum recommended for small labs:* 4 CPU cores, 8 GB RAM.
* **Network:** Endpoint must be able to reach the Wazuh manager on **TCP port `1517`** for agent enrollment/communication, and your browser must reach **HTTPS (443)** on the VM IP.

---

## 4. Part 1: Wazuh OVA 5.0.0 Deployment

1. **Download the OVA:**
   Download `wazuh-5.0.0.ova` (~3.7 GB) from the official [Wazuh Virtual Machine documentation](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html).
2. **Verify integrity (optional):**
   ```bash
   sha512sum wazuh-5.0.0.ova
