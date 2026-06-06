<div align="center">

# 🛡️ SOC Home Lab — Wazuh SIEM Threat Detection

**Deploy · Detect · Investigate · Report**

![Wazuh](https://img.shields.io/badge/Wazuh-v4.14.5-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-lightgrey?style=flat-square)
![Attacks](https://img.shields.io/badge/Attacks_Simulated-3-red?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-Mapped-orange?style=flat-square)
![Reports](https://img.shields.io/badge/Incident_Reports-3-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

**A complete home Security Operations Center (SOC) lab built with Wazuh SIEM v4.14.5. Three real-world cyberattacks simulated on a Windows 10 endpoint and detected in real time — directly mirroring the daily work of a Tier 1 SOC Analyst.**

> ⚠️ All attack simulations were performed in an isolated VirtualBox lab on systems personally owned by the author. Never perform these on unauthorized systems.

</div>

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Lab Architecture](#-lab-architecture)
- [Attacks Simulated](#-attacks-simulated)
- [Screenshots](#-screenshots)
- [Incident Reports](#-incident-reports)
- [MITRE ATT&CK Coverage](#-mitre-attck-coverage)
- [Project Structure](#-project-structure)
- [Skills Demonstrated](#-skills-demonstrated)
- [Setup Guide](#-setup-guide)
- [Disclaimer](#-disclaimer)

---

## 🎯 Overview

This project documents a complete home SOC lab using **Wazuh SIEM v4.14.5** — an open-source Security Information and Event Management platform. A Windows 10 endpoint is monitored with the Wazuh agent and Sysmon (SwiftOnSecurity config). Three real-world attack techniques are simulated and detected in real time through the Wazuh dashboard.

Each detection is documented as a formal **Incident Report** with IOC extraction, timeline, MITRE ATT&CK mapping, and remediation recommendations — exactly as a real SOC analyst would produce.

---

## 🏗️ Lab Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  HOST MACHINE (Your PC)                      │
│                                                              │
│  ┌─────────────────────┐    ┌──────────────────────────┐    │
│  │  WAZUH OVA v4.14.5  │    │  WINDOWS 10 PRO VM       │    │
│  │  (SIEM Server)      │◄──►│  (Monitored Endpoint)    │    │
│  │  192.168.189.4      │    │  192.168.189.5           │    │
│  │  Dashboard: :443    │    │  Wazuh Agent + Sysmon    │    │
│  └─────────────────────┘    └──────────────────────────┘    │
│          └─────── Host-Only Network 192.168.189.0/24 ────────┘
└──────────────────────────────────────────────────────────────┘
```

| VM | Role | IP | Key Services |
|---|---|---|---|
| Wazuh OVA | SIEM Server | 192.168.189.4 | Dashboard, Manager, Indexer |
| Windows 10 | Monitored Endpoint | 192.168.189.5 | Wazuh Agent, Sysmon64 |

---

## ⚔️ Attacks Simulated

| # | Attack | MITRE Technique | Wazuh Rule | Windows Event | Severity |
|---|---|---|---|---|---|
| 1 | Brute Force Login | T1110.001 — Password Guessing | 60122 | 4625 × 10 | Medium |
| 2 | Privilege Escalation | T1136.001 — Create Local Account | 60002 | 4720 + 4732 | High |
| 3 | Encoded PowerShell | T1059.001 — PowerShell | 92200 | Sysmon EID 1 | High |

---

## 📸 Screenshots

### Lab Setup — Wazuh OVA Imported in VirtualBox
![VirtualBox](screenshots/01-wazuh-ova-imported.png)

### All 3 Wazuh Services Active (Running)
![Services](screenshots/02-wazuh-services-running.png)

### Wazuh Dashboard — Security Events Overview
![Dashboard](screenshots/03-wazuh-dashboard-home.png)

### Windows Agent Active in Wazuh Endpoints
![Agent](screenshots/04-agent-active-dashboard.png)

### Sysmon64 Installed — Events Flowing to Wazuh
![Sysmon](screenshots/05-sysmon-installed.png)

### Attack 1 — Brute Force PowerShell Script (10 Failures)
![BruteForce PS](screenshots/06-brute-force-powershell.png)

### Attack 1 — Rule 60122 Alerts in Wazuh Dashboard
![BruteForce Wazuh](screenshots/07-brute-force-wazuh-alerts.png)

### Attack 2 — Privilege Escalation — hacker Account Created
![PrivEsc PS](screenshots/08-privesc-powershell.png)

### Attack 2 — Rule 60002 Alert — New Admin Account
![PrivEsc Wazuh](screenshots/09-privesc-wazuh-alert.png)

### Attack 3 — Encoded PowerShell Detection + CyberChef Decode
![EncodedPS](screenshots/10-encoded-powershell-detection.png)

### MITRE ATT&CK Mapping — All 3 Techniques
![MITRE](screenshots/11-mitre-attack-mapping.png)

### Wazuh API Online — v4.14.5
![API](screenshots/12-wazuh-api-online.png)

---

## 📋 Incident Reports

| Report | Attack | Severity | MITRE |
|---|---|---|---|
| [IR-001 — Brute Force](incident-reports/IR-001-BruteForce.md) | 10 failed login attempts | Medium | T1110.001 |
| [IR-002 — Privilege Escalation](incident-reports/IR-002-PrivilegeEscalation.md) | Backdoor admin account created | High | T1136.001 |
| [IR-003 — Encoded PowerShell](incident-reports/IR-003-EncodedPowerShell.md) | Base64 obfuscated command | High | T1059.001 |

---

## 🎯 MITRE ATT&CK Coverage

| Technique | Name | Tactic | Detection |
|---|---|---|---|
| T1110.001 | Password Guessing | Credential Access | Rule 60122 — Event 4625 |
| T1136.001 | Create Local Account | Persistence + Privilege Escalation | Rule 60002 — Event 4720/4732 |
| T1059.001 | PowerShell | Execution + Defense Evasion | Rule 92200 — Sysmon EID 1 |

---

## 📁 Project Structure

```
SOC-HomeLab-Wazuh/
│
├── README.md
├── PROJECT_DOCUMENTATION.md
├── INSTALLATION.md
├── ARCHITECTURE.md
├── CHANGELOG.md  /  CONTRIBUTING.md  /  SECURITY.md
├── LICENSE  /  .gitignore
├── WazuhSOC_Complete_Report.docx    ← Full 25-page Word report
│
├── screenshots/                     ← 12 PNG screenshots
│   ├── 01-wazuh-ova-imported.png
│   ├── 02-wazuh-services-running.png
│   ├── 03-wazuh-dashboard-home.png
│   ├── 04-agent-active-dashboard.png
│   ├── 05-sysmon-installed.png
│   ├── 06-brute-force-powershell.png
│   ├── 07-brute-force-wazuh-alerts.png
│   ├── 08-privesc-powershell.png
│   ├── 09-privesc-wazuh-alert.png
│   ├── 10-encoded-powershell-detection.png
│   ├── 11-mitre-attack-mapping.png
│   └── 12-wazuh-api-online.png
│
├── incident-reports/
│   ├── IR-001-BruteForce.md
│   ├── IR-002-PrivilegeEscalation.md
│   └── IR-003-EncodedPowerShell.md
│
├── configs/
│   └── sysmonconfig.xml
│
└── docs/
    ├── lab-architecture-diagram.png
    └── attack-flow-diagram.png
```

---

## 💼 Skills Demonstrated

| Skill | Evidence |
|---|---|
| SIEM Deployment | Wazuh OVA imported, 3 services running, API online |
| Agent Management | Wazuh agent deployed on Windows 10, Active status |
| Sysmon Configuration | SwiftOnSecurity config — EID 1, 3, 7, 11 |
| Threat Detection | Rules 60122, 60002, 92200 — all 3 attacks detected |
| MITRE ATT&CK | T1110.001, T1136.001, T1059.001 mapped |
| Incident Response | 3 formal IR reports with IOCs, timelines, recommendations |
| Log Analysis | Windows Event IDs 4625, 4720, 4732, Sysmon EID 1 |
| Blue Team | Alert triage, investigation workflow, remediation |

---

## 🚀 Setup Guide

See [INSTALLATION.md](INSTALLATION.md) for full step-by-step setup.

**Quick start:**
```bash
# 1. Import Wazuh OVA into VirtualBox
# 2. Configure Host-Only networking on both VMs
# 3. Access dashboard: https://192.168.189.4
# 4. Deploy agent on Windows VM from dashboard
# 5. Install Sysmon with sysmonconfig.xml
# 6. Run attack simulations and detect in dashboard
```

---

## ⚠️ Disclaimer

All attacks documented here were simulated in a fully isolated VirtualBox lab environment on systems personally owned by the author. Unauthorized access to computer systems is illegal under the IT Act 2000 (India), CFAA (USA), and equivalent laws worldwide.

---

<div align="center">
Built by <strong>Bandari Trisha</strong> | SOC Home Lab Portfolio | November 2024 | ⭐ Star if helpful
</div>
