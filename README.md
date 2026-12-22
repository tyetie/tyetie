# Tyler Williams — Cybersecurity & Infrastructure Engineering

Building repeatable, automated, and Zero-Trust security infrastructure on Linux. Every repository below is sanitized for public review, includes offline demo modes or templates, and is continuously gated by automated CI/CD security scanning (**pytest**, **Bandit**, **ShellCheck**, and **Trivy**).

## Featured Security Portfolio

| Phase | Project | Focus | CI/CD Status |
| :--- | :--- | :--- | :--- |
| **1. Build Securely** | [`atlas-hardened-homelab`](https://github.com/tyetie/atlas-hardened-homelab) | Infrastructure as Code (Docker Compose), day-one Ubuntu hardening baseline, Wazuh SIEM/FIM with custom Discord alerting, and automated misconfiguration scanning. | ![CI](https://github.com/tyetie/atlas-hardened-homelab/actions/workflows/security-scan.yml/badge.svg) |
| **2. Monitor Automatically** | [`atlas-threat-enricher`](https://github.com/tyetie/atlas-threat-enricher) | Stateful Python SOC pipeline: UFW log parsing, AbuseIPDB enrichment, SQLite deduplication, benign-scanner filtering, and Discord alerting. | ![CI](https://github.com/tyetie/atlas-threat-enricher/actions/workflows/ci.yml/badge.svg) |
| **3. Access Safely** | [`atlas-zero-trust-access`](https://github.com/tyetie/atlas-zero-trust-access) | Zero-Trust remote access blueprint (Tailscale Funnel, WireGuard, locked-down MeshCentral), STRIDE threat model, and tested Python TLS posture auditor. | ![CI](https://github.com/tyetie/atlas-zero-trust-access/actions/workflows/ci.yml/badge.svg) |
| **4. Manage Vulnerabilities** | [`atlas-container-vuln-scanner`](https://github.com/tyetie/atlas-container-vuln-scanner) | Scheduled Python container vulnerability scanner (Docker + Trivy): filters for fixable High/Critical CVEs, surfaces installed-vs-fixed upgrades, and posts prioritized Discord summaries. | ![CI](https://github.com/tyetie/atlas-container-vuln-scanner/actions/workflows/ci.yml/badge.svg) |

## Core Stack
- **Security & Operations:** Linux (Ubuntu) Hardening, UFW, Fail2Ban, Wazuh SIEM & FIM, Zero-Trust Networking (Tailscale/WireGuard), STRIDE Threat Modeling, TLS/PKI Auditing, Container Vulnerability Management
- **Automation & DevSecOps:** Python, Bash, Docker Compose, GitHub Actions, Pytest, Bandit, ShellCheck, Trivy
