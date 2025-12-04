
# 🛡️ Project 1: Installation and Configuration of a SIEM Tool

## 📌 Overview
This project documents the installation and configuration of a Security Information and Event Management (SIEM) tool to collect, analyze, and visualize security logs. The goal was to build a functional monitoring environment capable of detecting suspicious activities and supporting basic incident response.

---

## 🎯 Objectives
- Install and configure a SIEM tool (Wazuh + ELK / Splunk Free)
- Collect logs from Windows and Linux endpoints
- Create dashboards for monitoring authentication events
- Set up alerts for failed logins and privilege escalation
- Validate visibility by performing test attacks and reviewing logs

---

## 🏗️ Tools & Technologies
- **Wazuh SIEM** (Manager, Indexer, Dashboard)  
- **ELK Stack** (Elasticsearch, Logstash, Kibana)  
- **Splunk Free** (optional alternate setup)  
- Windows 10 VM  
- Ubuntu Server VM  
- VirtualBox / VMware  
- Filebeat / Wazuh Agent  
- Sysmon (for enhanced Windows logging)

---

## ⚙️ Installation Steps

### **1. Deploy SIEM Server**
- Installed Ubuntu Server as the SIEM host.
- Added required repositories and installed:
  - Wazuh Manager  
  - Wazuh Indexer  
  - Wazuh Dashboard  
- Verified all services were active and communicating.

### **2. Configure Endpoints**
- Installed **Wazuh Agent** on:
  - Windows 10 machine  
  - Ubuntu client machine  
- Linked agents to the SIEM manager using authentication keys.

### **3. Enable Advanced Logging**
- Installed and configured **Sysmon** on Windows 10.
- Enabled system, authentication, and process creation logs.
- Forwarded logs using Filebeat to the SIEM server.

### **4. Create Dashboards & Alerts**
- Built visual dashboards for:
  - Failed login attempts  
  - Successful logins  
  - Privilege escalation events  
  - Process creation  
- Configured alerts for:
  - Multiple failed logins (brute force)  
  - Suspicious processes  
  - Unexpected admin activity  

---

## 🔍 Testing & Validation
Performed several test events:
- Multiple failed RDP login attempts  
- Privilege escalation via `runas`  
- Suspicious process execution  
- Linux SSH login attempts  

All events were successfully ingested and displayed in dashboards.

---

## 📊 Key Results
- Fully functional SIEM environment collecting real-time logs  
- Visibility into Windows and Linux endpoints  
- Automated alerts for suspicious activity  
- Strong foundation for threat hunting and incident response exercises  

---

## 📁 Project Files
- Configuration files  
- Sysmon config  
- Dashboard screenshots  
- Alert rules  
- Log samples  

*(Add these to your GitHub repository folders.)*

---

## 📝 Conclusion
This project demonstrates the end-to-end setup of a SIEM solution suitable for home labs, security training, and baseline monitoring. It forms the foundation for future projects such as threat hunting, alert tuning, incident response, and vulnerability correlation.
