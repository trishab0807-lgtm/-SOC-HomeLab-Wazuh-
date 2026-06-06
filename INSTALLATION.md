# Installation Guide
## SOC Home Lab — Wazuh SIEM v4.14.5

---

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| Host RAM | 8 GB | 16 GB |
| Host Storage | 80 GB free | 120 GB free |
| OS | Windows 10/11, Ubuntu 20.04 | Windows 11 64-bit |
| VirtualBox | 7.0+ | Latest |

---

## Step 1 — Install VirtualBox

1. Go to **virtualbox.org** → Downloads → Download for Windows
2. Run installer with all default settings
3. Restart if prompted

---

## Step 2 — Download Wazuh OVA

1. Go to **documentation.wazuh.com** → Deployment → Virtual Machine
2. Download **Wazuh v4.14.5 OVA** (~5GB)
3. Also download a **Windows 10 ISO** from Microsoft

---

## Step 3 — Import Wazuh OVA

```
VirtualBox → File → Import Appliance → Select .ova file → Next → Import
```
Wait 2-3 minutes. The OVA contains Ubuntu + Wazuh Manager + Dashboard + Indexer — all pre-installed.

---

## Step 4 — Configure Network Adapters

**Wazuh OVA VM:**
- Adapter 1: NAT (for internet updates)
- Adapter 2: Host-Only Adapter (vboxnet0) — Promiscuous Mode: Allow All

**Windows 10 VM:**
- Adapter 1: Host-Only Adapter (vboxnet0)
- Adapter 2: NAT (to download Wazuh agent)

---

## Step 5 — Start Wazuh and Verify

```bash
# Login to Wazuh OVA terminal:
# Username: wazuh-user
# Password: wazuh

sudo systemctl status wazuh-manager    # Must show: active (running)
sudo systemctl status wazuh-dashboard  # Must show: active (running)
sudo systemctl status wazuh-indexer    # Must show: active (running)
ip a  # Note your 192.168.x.x Host-Only IP
```

---

## Step 6 — Access Dashboard

1. On your real PC, open browser
2. Go to: `https://192.168.189.4`
3. Click Advanced → Proceed (SSL warning is normal)
4. Login: `admin` / `admin`

---

## Step 7 — Deploy Windows Agent

1. Dashboard → Menu → Endpoints → Deploy New Agent
2. Fill: OS=Windows, Architecture=x86_64, Server IP=192.168.189.4, Name=Windows-Endpoint
3. Copy the generated PowerShell command
4. On Windows VM → PowerShell as Administrator → Paste and run
5. Run: `NET START WazuhSvc`
6. Verify in Dashboard: Windows-Endpoint shows **Active** ✓

---

## Step 8 — Install Sysmon

On Windows VM, PowerShell as Administrator:

```powershell
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile C:\Sysmon.zip
Expand-Archive C:\Sysmon.zip -DestinationPath C:\Sysmon
Invoke-WebRequest -Uri https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml -OutFile C:\Sysmon\sysmonconfig.xml
C:\Sysmon\Sysmon64.exe -accepteula -i C:\Sysmon\sysmonconfig.xml
Get-Service Sysmon64  # Should show: Running
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Services fail after reboot | Run `sudo reboot` on Wazuh OVA |
| Dashboard not loading | Wait 5 minutes — indexer takes time |
| Agent shows Disconnected | Check Host-Only network IP is 192.168.189.x |
| Sysmon events not in Wazuh | Restart Wazuh agent: `NET STOP WazuhSvc && NET START WazuhSvc` |
