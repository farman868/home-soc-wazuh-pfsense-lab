# Unified Home SOC & Automated DevSecOps Lab

A self-hosted, multi-VM cybersecurity environment built on **VMware Workstation Pro** that combines live **Security Operations (SOC/SIEM)** monitoring, **AI-assisted alert triage (Dify AI)**, **network discovery (NetAlertX)**, and an automated **DevSecOps** code-scanning pipeline aligned to **OWASP Top 10** and **SANS CWE** standards.

- **Portfolio Case Study:** https://farman868.github.io/
- **Proof of Work (LinkedIn):** https://www.linkedin.com/feed/update/urn:li:activity:7519413067089154048/

---

## Architecture Overview

```text
[ Kali Linux (Attacker VM) ]
        |  (Hydra RDP Brute Force / Traffic)
        v
[ pfSense Firewall & Routing ] <--> [ NetAlertX (Asset Discovery) ]
        |
        |-- Windows 10 (64-bit) + Windows Sysmon --.
        |-- Ubuntu 64-bit -------------------------+--> [ Wazuh SIEM (Manager & Agents) ]
        |                                                       |
        `-- Automated DevSecOps Pipeline                        | (POST /webhook)
                |-- SonarQube (SAST)                            v
                |-- Semgrep (SAST)                    [ Dify AI Webhook Bridge ]
                |-- Bandit (Python SAST)                        | (AI Summary + Action)
                |-- Gitleaks (Secret Scanning)                  v
                `-- OWASP Dependency-Check (SCA)     [ Grafana Dashboards ]
                                                     (NetAlertX | pfSense |
                                                      Wazuh Gauge | Dify AI)
```

---

## Lab Virtual Machines & Network Layout

| VM / Component | OS / Platform | Role in Lab |
| :--- | :--- | :--- |
| **pfSense** | pfSense VM | Gateway firewall, virtual subnet routing, blocked traffic logging (e.g., UDP `5355` multicast blocks) |
| **Ubuntu 64-bit** | Ubuntu Server | Hosts Wazuh SIEM, webhook listener (`POST /webhook`), and Grafana (`localhost:3000`) |
| **Windows 10 (64-bit)** | Windows 10 | Monitored endpoint with Windows Sysmon telemetry & Wazuh agent |
| **KALI** | Kali Linux | Red-team / attacker VM running `hydra` RDP brute-force simulations |
| **NetAlertX** | Network Scanner | Continuous LAN asset discovery & device status tracking |
| **Dify AI** | AI Integration | Receives forwarded Wazuh alerts via webhook and generates plain-English triage summaries & recommended actions |

---

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| **Virtualization & Networking** | VMware Workstation Pro, pfSense, NetAlertX, Custom Virtual Subnets |
| **SIEM & Endpoint Telemetry** | Wazuh SIEM (Manager & Agents), Windows Sysmon, Windows Event Logs |
| **AI Triage & Automation** | Dify AI API, Custom Python Webhook Forwarder (`POST /webhook` → `GET /api/latest`) |
| **Visualization & Dashboards** | Grafana (`Network Security and AI Operations` dashboard) |
| **Red-Team Simulation** | Kali Linux, Hydra (`rdp://`) |
| **SAST, SCA & Secret Scanning** | SonarQube, Semgrep, Bandit, Gitleaks, OWASP Dependency-Check |
| **Frameworks & Standards** | OWASP Top 10, SANS CWE |

---

## Live Attack & Detection Workflow (Demo Walkthrough)

1. **Attack Simulation (Kali Linux → Windows Target)**
   - Executed an RDP brute-force attack using `hydra` from Kali Linux against the Windows target VM (`-t 4 rdp://192.168.56.110`).
2. **Firewall & Network Telemetry (pfSense + NetAlertX)**
   - **NetAlertX** tracks active hosts, MAC addresses, device types, and newly joined devices.
   - **pfSense** logs and blocks unauthorized inbound traffic (e.g., `block` actions on UDP port `5355`).
3. **SIEM Ingestion & Alert Spike (Wazuh SIEM)**
   - **Wazuh** detects the activity and streams events into Grafana, where the **Wazuh Alert Gauge** updates in real time (spiking `max rule.firedtimes` from **40 → 168 → 172** during the demo at an average rule level of **7**).
4. **Automated AI Alert Enrichment (Wazuh → Dify AI → Grafana)**
   - A custom webhook listener on the Ubuntu VM receives each Wazuh alert (`Received alert from Wazuh. Forwarding to Dify API...`), sends it to the **Dify AI API**, maps the response to Grafana's Infinity datasource (`GET /api/latest`), and displays:
     - **AI Summary** (e.g., blocked inbound traffic / source IP / protocol / port)
     - **Alert Name**
     - **Recommended Actions** for SOC analyst triage.
5. **Automated DevSecOps Pipeline**
   - Integrates **SonarQube**, **Semgrep**, **Bandit**, **Gitleaks**, and **OWASP Dependency-Check** to map SAST, secret-scanning, and SCA findings against **OWASP Top 10** and **SANS CWE** categories in Grafana.

---

## Screenshots

Evidence screenshots are stored in the [`screenshots/`](./screenshots) folder.

<!-- Uncomment and replace with your actual filenames inside screenshots/
![Grafana Network Security and AI Operations Dashboard](screenshots/grafana-dashboard.png)
![Kali Linux Hydra RDP Simulation](screenshots/kali-hydra.png)
![Ubuntu Wazuh to Dify AI Webhook Forwarder](screenshots/dify-webhook.png)
-->

---

## Author

**Mohammed Farman** · SOC Analyst  
[Portfolio](https://farman868.github.io/) · [GitHub](https://github.com/farman868) · [LinkedIn](https://www.linkedin.com/in/mohammed-farman-a314542a4/)
