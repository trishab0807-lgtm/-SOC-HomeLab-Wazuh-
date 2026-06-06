# Project Documentation
## SOC Home Lab — Wazuh SIEM Threat Detection

| Field | Detail |
|---|---|
| **Project** | SOC Home Lab — Wazuh SIEM Threat Detection |
| **Version** | 1.0.0 |
| **Author** | Bandari Trisha |
| **Tools** | Wazuh v4.14.5, VirtualBox, Windows 10, Sysmon |
| **GitHub** | github.com/trishab0807-lgtm/SOC-HomeLab-Wazuh |
| **Category** | SOC Operations / SIEM / Endpoint Detection |

---

## 1. What This Project Does

This project documents the complete setup and operation of a home Security Operations Center (SOC) lab using Wazuh SIEM v4.14.5. Three real-world cyberattacks are simulated on a Windows 10 endpoint and detected using Wazuh — directly mirroring the daily work of a Tier 1 and Tier 2 SOC Analyst.

---

## 2. Lab Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    HOST MACHINE (Your PC)                   │
│                                                             │
│  ┌─────────────────────┐    ┌──────────────────────────┐   │
│  │   WAZUH OVA VM      │    │   WINDOWS 10 VM          │   │
│  │   (SIEM Server)     │◄───│   (Monitored Endpoint)   │   │
│  │   192.168.189.4     │    │   192.168.189.5          │   │
│  │   Port 443: Dashboard│   │   Wazuh Agent v4.14.5    │   │
│  │   Port 1514: Agent  │    │   Sysmon: Installed      │   │
│  └─────────────────────┘    └──────────────────────────┘   │
│            └────── Host-Only Network 192.168.189.0/24 ─────┘│
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Attacks Simulated

| # | Attack | MITRE Technique | Wazuh Rule | Severity |
|---|---|---|---|---|
| 1 | Brute Force Login | T1110.001 | 60122 | Medium |
| 2 | Privilege Escalation (New Admin Account) | T1136.001 | 60002 | High |
| 3 | Encoded PowerShell Execution | T1059.001 | 92200 | High |

---

## 4. Project File Structure

```
SOC-HomeLab-Wazuh/
├── README.md
├── PROJECT_DOCUMENTATION.md     ← This file
├── INSTALLATION.md
├── ARCHITECTURE.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── .gitignore
├── WazuhSOC_Complete_Report.docx  ← Full Word document with screenshots
│
├── screenshots/                   ← 12 realistic PNG screenshots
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

## 5. Skills Demonstrated

| Skill | Evidence |
|---|---|
| SIEM Deployment | Wazuh OVA imported, configured, all services running |
| Agent Management | Wazuh agent deployed on Windows 10, active and sending logs |
| Sysmon Configuration | SwiftOnSecurity config — process creation, network, registry |
| Threat Detection | 3 attacks detected via Wazuh rules 60122, 60002, 92200 |
| MITRE ATT&CK | T1110.001, T1136.001, T1059.001 mapped in incident reports |
| Incident Response | 3 formal IR reports with IOCs, timelines, recommendations |
| Blue Team Mindset | Alert triage, investigation, remediation guidance |

---

## 6. Disclaimer

This lab was conducted in a fully isolated VirtualBox environment on systems owned by the author. All attacks are simulated for educational purposes only.
