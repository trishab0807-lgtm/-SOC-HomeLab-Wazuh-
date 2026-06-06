# Architecture Documentation
## SOC Home Lab — Wazuh SIEM v4.14.5

---

## Lab Network Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     HOST MACHINE (Windows 11)                    │
│                                                                  │
│   ┌──────────────────────┐       ┌────────────────────────────┐  │
│   │   WAZUH OVA v4.14.5  │       │   WINDOWS 10 PRO VM        │  │
│   │   Ubuntu 22.04       │       │   (Monitored Endpoint)     │  │
│   │   ─────────────────  │◄─────►│   ──────────────────────   │  │
│   │   Wazuh Manager      │       │   Wazuh Agent v4.14.5      │  │
│   │   Wazuh Dashboard    │       │   Sysmon64 (SwiftOnSec)    │  │
│   │   Wazuh Indexer      │       │   Windows Event Logging    │  │
│   │   IP: 192.168.189.4  │       │   IP: 192.168.189.5        │  │
│   └──────────────────────┘       └────────────────────────────┘  │
│            │                               │                     │
│            └───── Host-Only Network ───────┘                     │
│                   192.168.189.0/24                               │
│                   (Isolated — no internet)                       │
│                                                                  │
│   Browser → https://192.168.189.4 → Wazuh Dashboard             │
└──────────────────────────────────────────────────────────────────┘
```

---

## Network Adapter Configuration

| VM | Adapter 1 | Adapter 2 | IP |
|---|---|---|---|
| Wazuh OVA | NAT (internet) | Host-Only vboxnet0 | 192.168.189.4 |
| Windows 10 | Host-Only vboxnet0 | NAT (internet) | 192.168.189.5 |

---

## Wazuh Component Architecture

```
                    ┌─────────────────────────────────┐
                    │         Wazuh OVA Server         │
                    │                                  │
  Browser ─────────►│  Wazuh Dashboard (Port 443)      │
                    │         ↕                         │
                    │  Wazuh Indexer (OpenSearch)       │
                    │  Stores all logs + alerts         │
                    │         ↕                         │
                    │  Wazuh Manager (Port 1514)        │
                    │  Receives + processes agent logs  │
                    └──────────────┬──────────────────-┘
                                   │ TCP 1514 (encrypted)
                    ┌──────────────▼──────────────────-┐
                    │       Windows 10 Endpoint         │
                    │                                  │
                    │  Wazuh Agent                     │
                    │  ↑ collects from:                │
                    │  Sysmon (Event ID 1,3,7,11,12)   │
                    │  Windows Security Log (4625,4720)│
                    │  Windows System Log              │
                    └──────────────────────────────────┘
```

---

## Data Flow — Alert Detection

```
Attack on Windows 10
        ↓
Windows generates Event Log (e.g. 4625 — logon failure)
        ↓
Sysmon generates Event ID 1 (process creation with full command line)
        ↓
Wazuh Agent reads Windows Event Log + Sysmon log
        ↓
Agent sends encrypted log to Wazuh Manager (TCP 1514)
        ↓
Wazuh Manager applies detection rules (60122, 60002, 92200)
        ↓
Rule match → Alert generated
        ↓
Alert stored in Wazuh Indexer (OpenSearch)
        ↓
Analyst sees alert in Wazuh Dashboard
        ↓
Investigation → Incident Report written
```

---

## Key Ports

| Port | Protocol | Service | Direction |
|---|---|---|---|
| 443 | HTTPS | Wazuh Dashboard | Browser → Wazuh OVA |
| 1514 | TCP | Agent communication | Windows Agent → Wazuh Manager |
| 1515 | TCP | Agent enrollment | Windows Agent → Wazuh Manager |
| 55000 | HTTPS | Wazuh REST API | Internal |
| 9200 | HTTP | Wazuh Indexer | Internal |
