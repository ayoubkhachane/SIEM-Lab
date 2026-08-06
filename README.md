# SIEM-Lab | Security Information and Event Management

## Overview
This is my second cybersecurity lab project, building directly on top of [Network-Lab](https://github.com/ayoubkhachane/Network-Lab). The goal was to deploy a SIEM (Security Information and Event Management) platform into the existing virtual enterprise network to collect, analyze, and alert on security logs from every segment — the domain controller, the DMZ web server, and the user workstation.

The project turned into a deep troubleshooting exercise. The initial plan was a manual Wazuh install on Ubuntu 24.04, but after hitting documented installer bugs and resource walls, I pivoted to Wazuh's official OVA and tuned it to run within an 8GB RAM host. The result is a working SIEM with three active agents, real-time alert generation, and MITRE ATT&CK mapping.

---

## Tools & Technologies
- **Virtualization:** VMware Workstation Pro (25H2)
- **SIEM Platform:** Wazuh 4.14.7 (Indexer + Manager + Dashboard, all-in-one)
- **Deployment Method:** Wazuh Official OVA (Amazon Linux 2023)
- **Network:** Existing Network-Lab infrastructure (pfSense, 3 VLANs)
- **Agents:** Wazuh Agent 4.14.7 on Windows Server 2019, Windows 10, Ubuntu 24.04
- **Other Tools:** systemd-networkd, OpenSearch securityadmin, Python HTTP server, PowerShell

---

## Network Design

The SIEM server sits on VLAN30 (Servers/DMZ) alongside the Ubuntu web server, receiving logs from all three VLANs through pfSense-routed connections.

| Component | VLAN | IP Address | Role |
|---|---|---|---|
| Wazuh-Manager | 30 (Servers) | 192.168.30.20 | SIEM — collects, indexes, and visualizes logs |
| DC01 | 10 (Admin) | 192.168.10.10 | Domain Controller — forwards Windows Security/Event logs |
| Ubuntu-DMZ | 30 (Servers) | 192.168.30.10 | Web server — forwards system/auth logs, FIM |
| Client01-Win10 | 20 (Users) | 192.168.20.10 | User workstation — forwards endpoint security events |
| pfSense | All | .10.1 / .20.1 / .30.1 | Firewall/router between VLANs |

- **Wazuh Indexer** (OpenSearch) stores and indexes all incoming logs.
- **Wazuh Manager** processes logs, runs analysis engines, and generates alerts.
- **Wazuh Dashboard** provides the web UI for querying alerts and visualizing threats.
- Agents communicate over **TCP 1514/1515**; the dashboard is served over **HTTPS 443**.

![Network Diagram](images/SIEM-Lab-network-diagram.svg)

---

## Setup Steps

### Phase 1: Initial Attempt — Manual Install on Ubuntu 24.04
1. Created a new Ubuntu 24.04 VM (4GB RAM, 25GB disk) on VLAN30.
2. Attempted to install Wazuh 4.14.7 using the official `wazuh-install.sh` automated script.
3. Hit repeated failures at the `securityadmin.sh` / internal-users initialization step (`ConnectionClosedException`, "backup could not be created").
4. Troubleshot extensively: increased RAM (3GB → 4GB → 5GB), expanded disk (25GB → 100GB), added swap, extended systemd timeouts, purged and reinstalled repeatedly.
5. Root cause identified: accumulated corrupted state from failed installs, compounded by a documented Wazuh installer issue where partial rollback leaves broken package metadata.

### Phase 2: Pivot to Wazuh OVA
6. Deleted the broken Ubuntu VM and switched to Wazuh's official pre-built OVA (Amazon Linux 2023).
7. Imported the OVA into VMware, changed the network adapter to VMnet4 (VLAN30).
8. Discovered Amazon Linux uses `systemd-networkd` instead of netplan/nmcli — wrote a `.network` file to set the static IP.
9. Hit a Java/OpenSearch startup timeout on first boot (systemd's default 90-second limit was too short). Fixed with a systemd drop-in override: `TimeoutStartSec=600`.
10. Dashboard initialized but the API connection failed after the IP change. Fixed by pointing the dashboard's Wazuh API config to `127.0.0.1` and restarting the service.

### Phase 3: Hardware Tuning
11. Adjusted Wazuh VM RAM to fit alongside pfSense and one agent VM on the 8GB host.
12. Added swap to compensate for the reduced RAM headroom.
13. Tuned the OpenSearch JVM heap to prevent out-of-memory kills.
14. Cleaned up corrupted OpenSearch indices and re-initialized security settings.

### Phase 4: Agent Deployment (One at a Time)
15. **DC01** (Windows Server 2019 Core): downloaded the MSI via `Invoke-WebRequest`, installed silently with `WAZUH_MANAGER="192.168.30.20"`, started the service.
16. **Ubuntu-DMZ:** downloaded the `.deb` package, installed with `dpkg`, enabled and started `wazuh-agent`.
17. **Client01-Win10:** used the Wazuh-Manager VM as a temporary HTTP server (`python3 -m http.server`) to host the MSI locally when direct download wasn't available, then installed and started the agent.
18. Added pfSense firewall rules on the USERS interface allowing TCP 1514–1515 from VLAN20 → VLAN30 for agent communication.

### Phase 5: Alert Generation
19. **Ubuntu-DMZ:** triggered sudo activity and created a test file under `/tmp/` to exercise File Integrity Monitoring.
20. **DC01:** created and deleted a test domain user via `net user`, generating Windows Security Event IDs 4720/4726.
21. **Win10:** triggered multiple failed network authentications using `net use` with invalid credentials.
22. Verified all alerts appeared in `/var/ossec/logs/alerts/alerts.log` and were queryable in the Wazuh Dashboard.

---

## Screenshots / Proof

![Wazuh Dashboard Overview](images/01-wazuh-overview.png)
![Agents Page — All 3 Endpoints Active](images/02-wazuh-agents.png)
![Threat Hunting — MITRE ATT&CK Mapping](images/03-mitre-attack-mapping.png)
![Real-Time Security Events Table](images/04-security-events-table.png)

### Alert examples

**DC01 — Domain Account Tampering**
| Time | Agent | Description | Level | Rule ID |
|---|---|---|---|---|
| Aug 5, 2026 @ 20:25:41 | DC01 | User account enabled or created | 8 | 60109 |
| Aug 5, 2026 @ 20:25:59 | DC01 | User account disabled or deleted | 8 | 60111 |

Created and deleted a test account — Wazuh mapped this to MITRE ATT&CK technique **T1136 (Create Account)**.

**Win10 — Authentication Failure**
| Time | Agent | Description | Level | Rule ID |
|---|---|---|---|---|
| Aug 5, 2026 @ 20:19:53 | Client01-Win10 | Logon Failure - Unknown user | 5 | 60122 |

Failed `net use` authentication attempts detected as unknown-user logon failures.

**Ubuntu-DMZ — Privilege Escalation & FIM**
| Time | Agent | Description | Level | Rule ID |
|---|---|---|---|---|
| Aug 5, 2026 @ 20:20:31 | Wazuh-Manager | Successful sudo to ROOT executed | 3 | 5402 |
| Aug 6, 2026 @ 02:55:54 | Ubuntu-DMZ | File created under /tmp/ | — | — |

Sudo activity logged and a file creation under `/tmp/` flagged by File Integrity Monitoring.

---

## Challenges

- **Wazuh's automated installer hit a documented bug on Ubuntu 24.04.** After 5+ failed attempts with `wazuh-install.sh`, every run failed at the same `securityadmin.sh` / `ConnectionClosedException` step. The script's rollback partially succeeds, leaving broken package metadata that poisons subsequent install attempts.
- **The OVA pivot introduced its own surprises.** Amazon Linux 2023 uses `systemd-networkd` instead of the netplan/NetworkManager tooling used elsewhere in this lab — writing a `.network` file and restarting the service was the correct path, but took a few attempts to get the interface name right.
- **Java/OpenSearch startup timeouts.** With constrained VM RAM, OpenSearch's JVM initialization exceeded systemd's default 90-second timeout. Fixed with a systemd drop-in extending the timeout, alongside JVM heap tuning and added swap.
- **Dashboard API disconnected after the IP change.** The OVA ships pre-configured for its original NAT IP; after switching to a static IP on VMnet4, the dashboard's API config needed to be manually updated.
- **8GB RAM is a real constraint, not just an inconvenience.** Wazuh's official minimum is 4GB dedicated to a single-node all-in-one deployment; running it alongside pfSense and rotating agent VMs on an 8GB host required strict discipline — never more than 3 VMs powered on at once, suspend immediately after use.
- **Agent installation without direct internet access.** One client couldn't reach package servers directly at the time of install — solved by hosting the installer temporarily on the Wazuh-Manager VM itself via a local Python HTTP server.
- **pfSense rule needed for agent ports.** Users (VLAN20) → Servers (VLAN30) was originally only allowed on HTTP/HTTPS; Wazuh agents need TCP 1514/1515, so a dedicated pass rule was added on the USERS interface.

---

## Learning Notes
- SIEM deployment is not just running an installer — the real work is reading logs, understanding service startup dependencies (indexer → manager → dashboard), and tuning the system to fit real hardware.
- Resource constraints force good engineering decisions: rotating VMs, using swap strategically, tuning JVM heap, and learning the difference between "works" and "works reliably."
- Agent deployment across heterogeneous environments (Windows MSI, Linux `.deb`, firewall rules for agent communication) is its own skill separate from the SIEM platform itself.
- MITRE ATT&CK mapping makes alerts genuinely actionable — seeing "Account Manipulation" or "Valid Accounts" instead of a raw Event ID is what makes SIEM output useful to an analyst.
- Documenting the real troubleshooting path — installer bugs, the OVA pivot, hardware tuning — is more valuable for a portfolio than a sanitized "everything worked" narrative.

---

## Next Steps
- Configure Wazuh to ingest pfSense firewall logs via syslog (UDP 514).
- Enable Vulnerability Detection to scan all agents for CVEs.
- Build custom detection rules — e.g., alert on new local admin creation or `/etc/passwd` modification.
- Build custom dashboards for higher-level reporting (severity trends, top MITRE techniques, agent health).
- Integrate with Network-Lab's planned vulnerable machines to capture full attack chains end-to-end.

---

**Author:** Ayoub Khachane

**Previous Project:** [Network-Lab](https://github.com/ayoubkhachane/Network-Lab)
