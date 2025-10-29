# SIEM-Lab | Security Information and Event Management

## Overview
This is my second cybersecurity lab project where I set up a **SIEM environment** to collect, analyze, and visualize security logs.  
The goal was to learn **log management, threat detection, and alerting** in a controlled lab.

---

## Tools & Technologies
- **Virtualization:** VMware Workstation Pro  
- **SIEM Platform:** Wazuh Manager + ELK Stack (Elasticsearch, Logstash, Kibana)  
- **Servers:** Ubuntu Server (for SIEM), Windows Server (for log sources)  
- **Clients:** Windows 10, Ubuntu Clients  
- **Other Tools:** Filebeat/Winlogbeat agents, Wireshark, Nmap  

---

## Architecture Overview
The lab consists of:

| Component         | Purpose |
|------------------|---------|
| Wazuh Manager     | Collects and analyzes logs, manages alerts |
| ELK Stack         | Stores, indexes, and visualizes logs |
| Agents (Win/Ubuntu) | Send logs from clients to SIEM |
| Test Servers      | Generate sample events and attacks |

- Logs from all machines are sent to the **Wazuh Manager**, then forwarded to **Elasticsearch** for storage.  
- **Kibana** provides dashboards for monitoring and visualizing security events.  

---

## Setup Steps
1. **Create VMs** in VMware Workstation Pro for the SIEM server and log sources.  
2. **Install Ubuntu Server** for the SIEM environment.  
3. **Install Wazuh Manager and ELK Stack** on the SIEM server.  
4. **Install Wazuh Agents** on Windows and Linux clients.  
5. **Configure log forwarding** from agents to the manager.  
6. **Test alerts** by generating events (failed logins, network scans, etc.).  
7. **Visualize data** using Kibana dashboards.  

---

## Screenshots / Proof
*(I added screenshots of dashboards, alerts, and log activity here.)*  

- Wazuh dashboard showing alerts  
- Kibana visualizations of network events  
- Example logs from Windows and Linux clients  
- Alerts triggered by simulated attacks  

---

## Learning Notes
- I learned how **SIEM works in real-time** to detect potential threats.  
- Configuring agents helped me understand **log collection** from different platforms.  
- I practiced **creating alerts and visualizations** to monitor critical events.  
- This project strengthened my knowledge of **ELK Stack and cybersecurity monitoring**.  

---

## Next Steps
- Integrate **additional log sources**, like firewalls or web servers.  
- Automate deployment using **Ansible** or scripts.  
- Combine this SIEM with my **Network-Lab** to monitor the virtual company network.  

---

**Author:** Ayoub Khachane
