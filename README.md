# Unified Home SOC & Automated DevSecOps Lab

A self-hosted, multi-VM cybersecurity environment built on **VMware Workstation Pro** that combines live **Security Operations (SOC/SIEM)** monitoring with an automated **DevSecOps** code-scanning pipeline aligned to **OWASP Top 10** and **SANS CWE** standards.

- **Portfolio Case Study:** [https://farman868.github.io/](https://farman868.github.io/)
- **Proof of Work (LinkedIn):** [https://www.linkedin.com/feed/update/urn:li:activity:7519413067089154048/](https://www.linkedin.com/feed/update/urn:li:activity:7519413067089154048/)

---

## Architecture Overview

```text
[ Custom Virtual Subnets (VMware Workstation Pro) ]
        |
        |-- pfSense Firewall & Routing
        |       `-- Isolates subnets & logs inter-segment traffic
        |
        |-- Windows Endpoint (Windows Sysmon) --.
        |-- Ubuntu Server ----------------------+--> Wazuh SIEM (Manager & Agents)
        |                                       |            |
        `-- Automated DevSecOps Pipeline        |            v
                |-- SonarQube (SAST)            |    Grafana Dashboards
                |-- Semgrep (SAST)              |    (SOC Telemetry +
                |-- Bandit (Python SAST)        |     OWASP Top 10 / SANS CWE)
                |-- Gitleaks (Secret Scanning)  |
                `-- OWASP Dependency-Check (SCA)'
```

---

## Tech Stack

| Layer | Tools |
| :--- | :--- |
| **Virtualization & Networking** | VMware Workstation Pro, pfSense, Custom Virtual Subnets |
| **SIEM & Endpoint Telemetry** | Wazuh SIEM (Manager & Agents), Windows Sysmon, Windows Event Logs |
| **Visualization & Dashboards** | Grafana |
| **SAST, SCA & Secret Scanning** | SonarQube, Semgrep, Bandit, Gitleaks, OWASP Dependency-Check |
| **Operating Systems** | Ubuntu Server, Windows |
| **Frameworks & Standards** | OWASP Top 10, SANS CWE |

---

## High-Level Setup Steps

1. **Virtual Network Segmentation (pfSense)**
   - Provisioned isolated virtual subnets in **VMware Workstation Pro**.
   - Deployed **pfSense** as the gateway firewall/router to segment lab traffic and monitor inter-subnet flows.

2. **SIEM & Endpoint Monitoring (Wazuh + Sysmon)**
   - Deployed the **Wazuh SIEM** manager on Ubuntu Server.
   - Installed **Wazuh agents** on Windows and Linux endpoints.
   - Configured **Windows Sysmon** to forward detailed endpoint telemetry into Wazuh for centralized log ingestion and alert monitoring.

3. **Automated DevSecOps Pipeline**
   - Integrated **SonarQube**, **Semgrep**, and **Bandit** for Static Application Security Testing (SAST).
   - Configured **Gitleaks** for hardcoded secret detection.
   - Integrated **OWASP Dependency-Check** for Software Composition Analysis (SCA) and vulnerable dependency detection.

4. **Centralized Visualization (Grafana)**
   - Connected telemetry and scan results to **Grafana** dashboards to visualize security alerts alongside **OWASP Top 10** and **SANS CWE** mappings.

---

## Screenshots

Evidence screenshots are stored in the [`screenshots/`](./screenshots) folder.

---

## What I Tested & Validated

- Verified virtual subnet routing and firewall rule enforcement through **pfSense**.
- Confirmed **Windows Sysmon** event ingestion into **Wazuh SIEM**.
- Executed automated SAST, secret-scanning, and SCA checks across sample codebases.
- Validated unified visibility of SOC events and compliance findings inside **Grafana**.

---

## Author

**Mohammed Farman** · SOC Analyst  
[Portfolio](https://farman868.github.io/) · [GitHub](https://github.com/farman868) · [LinkedIn](https://www.linkedin.com/in/mohammed-farman-a314542a4/)
