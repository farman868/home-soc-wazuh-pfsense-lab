# Unified Home SOC & Automated DevSecOps Lab

A self-hosted, multi-VM cybersecurity environment built on **VMware Workstation Pro** that combines live **Security Operations (SOC/SIEM)** monitoring with an automated **DevSecOps** code-scanning pipeline aligned to **OWASP Top 10** and **SANS CWE** standards.

- **Portfolio Case Study:** https://farman868.github.io/
- **Proof of Work (LinkedIn):** https://www.linkedin.com/feed/update/urn:li:activity:7519413067089154048/

---

## Architecture Overview

```text
[ Custom Virtual Subnets (VMware Workstation Pro) ]
        │
        ├── pfSense Firewall & Routing
        │       └── Isolates subnets & logs inter-segment traffic
        │
        ├── Windows Endpoint (Windows Sysmon) ──┐
        ├── Ubuntu Server ──────────────────────┼──► Wazuh SIEM (Manager & Agents)
        │                                       │            │
        └── Automated DevSecOps Pipeline        │            ▼
                ├── SonarQube (SAST)            │    Grafana Dashboards
                ├── Semgrep (SAST)              │    (SOC Telemetry +
                ├── Bandit (Python SAST)        │     OWASP Top 10 / SANS CWE)
                ├── Gitleaks (Secret Scanning)  │
                └── OWASP Dependency-Check (SCA)┘
