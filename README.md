# Sumo Logic SIEM Installation & Log Monitoring Setup

> Portfolio project: deploy Sumo Logic (free tier), collect Windows/Linux logs, build dashboards, create alerts, and perform a simulated incident investigation.

---

## Table of Contents
- [Overview](#overview)
- [Objectives](#objectives)
- [Tech Stack & Tools](#tech-stack--tools)
- [Architecture Diagram (conceptual)](#architecture-diagram-conceptual)
- [Prerequisites](#prerequisites)
- [Step-by-step Installation & Configuration](#step-by-step-installation--configuration)
  - [1. Create Sumo Logic Account](#1-create-sumo-logic-account)
  - [2. Install Collector (Hosted or Installed)](#2-install-collector-hosted-or-installed)
  - [3. Windows Log Collection (Event Logs & Sysmon)](#3-windows-log-collection-event-logs--sysmon)
  - [4. Linux Log Collection (Syslog)](#4-linux-log-collection-syslog)
  - [5. Network / Firewall / Cloud Sources](#5-network--firewall--cloud-sources)
- [Dashboards & Visualizations](#dashboards--visualizations)
- [Alerts & Detection Rules](#alerts--detection-rules)
- [Investigation Playbook (Example Incident)](#investigation-playbook-example-incident)
- [Deliverables for Portfolio](#deliverables-for-portfolio)
- [Appendix: Useful Sumo Logic Queries](#appendix-useful-sumo-logic-queries)
- [License & Notes](#license--notes)

---

## Overview
This project shows how to deploy and configure **Sumo Logic** as a cloud SIEM for centralized log collection, detection, and response. The README documents installation, sample queries, dashboards, alerts, and a short incident investigation demonstrating practical use.

Use this repository to: 1) reproduce the environment in a lab, 2) show a hiring manager your SIEM skills, and 3) include evidence/screenshots in your portfolio.

---

## Objectives
- Deploy Sumo Logic collector and configure log sources
- Collect Windows Event Logs, Sysmon, Linux syslog, and firewall logs
- Build security-focused dashboards (authentication, process activity, network)
- Create alert rules for suspicious activity
- Perform a simulated incident and document an incident report

---

## Tech Stack & Tools
- **Sumo Logic (Cloud)** — Free trial / Free tier
- **Collector types**: Installed Collector (Windows/Linux) or Hosted Collector
- **Windows**: Event Logs (4624/4625/4688), Sysmon (optional)
- **Linux**: rsyslog or syslog-ng
- **Optional**: Sysmon, Fleet management (Wazuh/OSQuery for enrichment)
- **Networking**: Firewall logs (pfSense, Cisco ASA, Palo Alto, etc.)
- **Forensics**: PowerShell, Sysinternals, FTK Imager (for artifacts)

---

## Architecture Diagram (conceptual)
```
+----------------+      +----------------+      +-------------------+
| Windows/Linux  | ---> | Sumo Collector | ---> | Sumo Logic Cloud  |
| Endpoints/Logs |      | (Installed)    |      | (Ingest, Search,  |
+----------------+      +----------------+      | Dashboards, Alerts)|
                                                    +-------------------+

Other sources: Firewalls, Cloud logs, Application logs --> Hosted Collectors --> Sumo Logic
```

---

## Prerequisites
- Sumo Logic account (Free tier is sufficient for lab)
- A VM or lab host for Windows (10/11/Server) and/or Linux (Ubuntu/CentOS)
- Administrative access to the VMs to install collectors and agents
- Internet access from collectors to Sumo Logic ingestion endpoints

---

## Step-by-step Installation & Configuration

### 1. Create Sumo Logic Account
1. Sign up at Sumo Logic (use personal email for lab). Create organization.
2. In the Sumo UI: go to **Setup > Collectors** and choose an Installed or Hosted Collector.

> **Note:** For labs, an Installed Collector on a local VM gives more realistic ingestion paths.

### 2. Install Collector (Hosted or Installed)
**Windows (Installed Collector)**
1. Download the Windows Installer from the Collector setup page.
2. Run the installer as Administrator.
3. During setup, provide the Collector name and the Source (Windows Event) configuration.
4. Verify the collector is online in the Sumo UI.

**Linux (Installed Collector)**
```bash
# example for Debian/Ubuntu
wget https://collectors.sumologic.com/rest/download/tar
# follow Sumo's instructions (token/collector ID will be provided in UI)
sudo tar -xvf sumocollector.tar -C /opt
sudo /opt/sumocollector/install.sh
```

### 3. Windows Log Collection (Event Logs & Sysmon)
**a. Windows Event Logs (Event IDs to capture)**
- 4624 — Account Logon (successful)
- 4625 — Logon Failure
- 4688 — Process Creation (if not using Sysmon)
- 4672 — Special privileges assigned to new logon

In Sumo: Create a **Windows Event Source** under the installed collector and select the Event Logs to forward.

**b. Install Sysmon (recommended for richer telemetry)**
1. Download Sysmon from Microsoft Sysinternals.
2. Install with a config file (example):
```powershell
# from elevated PowerShell
.
\Sysmon.exe -i sysmon-config.xml
```
3. Configure the Collector to ingest the `Microsoft-Windows-Sysmon/Operational` event log.

**Example Sysmon rules (minimal):**
- Log process creations
- Log network connections
- Log driver and service changes

### 4. Linux Log Collection (Syslog)
**rsyslog example to forward to Sumo Collector**
1. Configure rsyslog to send logs to the Sumo installed collector endpoint or to a local file the collector reads.

`/etc/rsyslog.d/30-sumologic.conf` (example)
```
*.* @@<COLLECTOR_HOST>:514
```
2. Restart rsyslog: `sudo systemctl restart rsyslog`
3. In Sumo, create a Syslog Source attached to your Collector and verify logs arrive.

### 5. Network / Firewall / Cloud Sources
- Export firewall logs (e.g., pfSense) via syslog to the collector.
- For cloud logs (AWS CloudWatch/GuardDuty), use Sumo Logic Cloud connectors or API ingestion.

---

## Dashboards & Visualizations
Create dashboards focused on security telemetry. Example dashboard panels:
- **Authentication Overview**: Successful vs Failed logins over time; top source IPs
- **Impossible Travel / Geo-anomalies**: Logins from unexpected countries
- **Process Activity**: New processes created; suspicious cmd or PowerShell commands
- **Network Connections**: Outbound connections to rare IPs; high-volume connections

**Tips:**
- Use time-range controls and quick filters for `user`, `host`, `src_ip`.
- Annotate dashboards with notes explaining what each panel shows for portfolio reviewers.

---

## Alerts & Detection Rules
Create scheduled alerts in Sumo for high-confidence detection. Example rules:
- **Brute-force**: > 10 failed logins by same user or IP within 5 minutes
- **Privilege escalation**: `4688` or Sysmon event showing `runas` or `token` changes
- **Suspicious PowerShell**: PowerShell execution with encoded commands or download-from-Internet patterns
- **Data exfil**: Large outbound data transfer to rare external IPs

**Alert action**: send email to SOC, create ticket in tracker, and add to Incident Dashboard.

---

## Investigation Playbook (Example Incident)
**Scenario:** Multiple failed logins followed by a successful login from an unfamiliar country. Shortly after, a new process is created and an outbound connection to an unknown IP occurs.

**Steps:**
1. **Detect**: Receive alert for suspicious login and process creation.
2. **Triage**: Query logs for user, host, and src_ip across authentication and process logs.
3. **Contain**: Disable the user, isolate the host from the network.
4. **Collect**: Export relevant Windows Event Logs and Sysmon logs; collect memory image if needed.
5. **Eradicate**: Remove persistence, reimage the host if compromise confirmed.
6. **Recover**: Restore services from clean images; apply patches and change credentials.
7. **Lessons Learned**: Document root cause (e.g., phishing), update playbooks and training.

Include timeline screenshots and sample queries in the `/Report` folder of your repo.

---

## Deliverables for Portfolio
- `README.md` (this file)
- `/Evidence/` — screenshots of collector setup, dashboards, alerts
- `/Queries/` — Sumo Logic saved searches and queries used
- `/Report/` — short incident report (PDF)
- `/Playbooks/` — SOC playbook & runbook documents

---

## Appendix: Useful Sumo Logic Queries
**Failed logins (Windows Event ID 4625)**
```
_sourceCategory=WindowsEvent EventID=4625
| parse regex "Account Name: (?<user>\\S+)"
| count by user, _message, _sourceHost, src_ip
| sort by _count desc
```

**Successful logins from non-expected countries**
```
_sourceCategory=WindowsEvent EventID=4624
| parse regex "Source Network Address: (?<src_ip>\\S+)"
| iplookup src_ip
| where Country != "Canada"  # change country as appropriate for your org
| count by Country, user
```

**Process creation (Sysmon EventID 1)**
```
_sourceCategory=WindowsEvent "Sysmon" EventID=1
| parse "Image: *" as Image
| parse "CommandLine: *" as CommandLine
| where lower(CommandLine) matches "*download*" or Image matches "*powershell*"
| count by Image, CommandLine, _sourceHost
```

**Detect PowerShell encoded commands**
```
_sourceCategory=WindowsEvent EventID=4104 OR EventID=4688
| where Message matches "*EncodedCommand*" or Message matches "*-enc *"
| count by _sourceHost, user
```

---

## License & Notes
This project is for educational and portfolio purposes. Replace or remove any real IPs or corporate data before publishing publicly.

---

**Author:** Your Name (e.g. Riya Joseph)  
**Date:** YYYY-MM-DD


*End of README*

