# Tyler Williams — Cybersecurity & Infrastructure Engineering

> **Engineering note:** I treat homelabs like production with training wheels—sanitized templates, automated CI/CD gates, and documented failure modes over *"works on my box."*

Building repeatable, automated, and Zero-Trust security infrastructure on Linux. Every repository below is sanitized for public review, includes offline demo modes or templates, and is continuously gated by automated CI/CD security scanning (**pytest**, **Bandit**, **ShellCheck**, and **Trivy**).

```mermaid
flowchart LR
  A["1. Harden & IaC<br/>(Ubuntu / Compose)"] --> B["2. Detect & Enrich<br/>(Wazuh / AbuseIPDB)"]
  B --> C["3. Zero-Trust Access<br/>(Tailscale / WireGuard)"]
  C --> D["4. Scan, Backup & Audit<br/>(Trivy / Restic / Host)"]
```
## Featured Security Portfolio

| Phase | Project | Focus | CI/CD Status |
| :--- | :--- | :--- | :--- |
| **1. Build Securely** | [`atlas-hardened-homelab`](https://github.com/tyetie/atlas-hardened-homelab) | Infrastructure as Code (Docker Compose), day-one Ubuntu hardening baseline, Wazuh SIEM/FIM with custom Discord alerting, and automated misconfiguration scanning. | ![CI](https://github.com/tyetie/atlas-hardened-homelab/actions/workflows/security-scan.yml/badge.svg) |
| **2. Monitor Automatically** | [`atlas-threat-enricher`](https://github.com/tyetie/atlas-threat-enricher) | Stateful Python SOC pipeline: UFW log parsing, AbuseIPDB enrichment, SQLite deduplication, benign-scanner filtering, and Discord alerting. | ![CI](https://github.com/tyetie/atlas-threat-enricher/actions/workflows/ci.yml/badge.svg) |
| **3. Access Safely** | [`atlas-zero-trust-access`](https://github.com/tyetie/atlas-zero-trust-access) | Zero-Trust remote access blueprint (Tailscale Funnel, WireGuard, locked-down MeshCentral), STRIDE threat model, and tested Python TLS posture auditor. | ![CI](https://github.com/tyetie/atlas-zero-trust-access/actions/workflows/ci.yml/badge.svg) |
| **4. Manage Vulnerabilities** | [`atlas-container-vuln-scanner`](https://github.com/tyetie/atlas-container-vuln-scanner) | Scheduled Python container vulnerability scanner (Docker + Trivy): filters for fixable High/Critical CVEs, surfaces installed-vs-fixed upgrades, and posts prioritized Discord summaries. | ![CI](https://github.com/tyetie/atlas-container-vuln-scanner/actions/workflows/ci.yml/badge.svg) |
| **5. Verify Backups & DR** | [`atlas-restic-dr`](https://github.com/tyetie/atlas-restic-dr) | Encrypted Restic-over-SFTP backup & DR harness with pre-backup DB dump hooks, exclusion templates, 5% subset integrity checks, Discord alerting, and non-destructive restore testing. | [![CI](https://github.com/tyetie/atlas-restic-dr/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-restic-dr/actions/workflows/ci.yml) |
| **6. Shift-Left Opsec** | [`atlas-repo-hygiene`](https://github.com/tyetie/atlas-repo-hygiene) | Python CLI, pre-commit hook & CI guard catching leaked webhooks/tokens/IPs/tailnet domains and risky Compose tags (`:latest` DBs, missing `no-new-privileges`). | [![CI](https://github.com/tyetie/atlas-repo-hygiene/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-repo-hygiene/actions/workflows/ci.yml) |
| **7. Audit Posture** | [`atlas-host-auditor`](https://github.com/tyetie/atlas-host-auditor) | Read-only Python posture auditor with built-in redaction and offline `--demo` fixtures reporting SSH/UFW, Docker hardening, TLS expiry, and backup freshness as Markdown/JSON. | [![CI](https://github.com/tyetie/atlas-host-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-host-auditor/actions/workflows/ci.yml) |

## Core Stack
- **Security & Operations:** Linux (Ubuntu) Hardening, UFW, Fail2Ban, Wazuh SIEM & FIM, Zero-Trust Networking (Tailscale/WireGuard), STRIDE Threat Modeling, TLS/PKI Auditing, Container Vulnerability Management
- **Automation & DevSecOps:** Python, Bash, Docker Compose, GitHub Actions, Pytest, Bandit, ShellCheck, Trivy

### Additional Security Automation & Auditing Projects

| Project | Purpose | Key Controls & Stack |
| :--- | :--- | :--- |
| **[atlas-restic-dr](https://github.com/tyetie/atlas-restic-dr)** | Automated Encrypted Backup & Restore Harness | Restic-over-SFTP, pre-backup DB dump hooks, exclusion templates, 5% subset integrity checks, non-destructive restore testing, Discord alerts (ShellCheck, `pytest`, Trivy) |
| **[atlas-repo-hygiene](https://github.com/tyetie/atlas-repo-hygiene)** | Config Drift & Secret-Sanitization Guard | Shift-left Python CLI, pre-commit hook & CI guard catching leaked webhooks/tokens/IPs/tailnet domains and risky Compose tags (`:latest` DBs, missing `no-new-privileges`) (`pytest`, Bandit, Trivy) |
| **[atlas-host-auditor](https://github.com/tyetie/atlas-host-auditor)** | Read-Only Host Posture Auditor | Read-only Python collector with built-in redaction and offline `--demo` fixtures reporting SSH/UFW, Docker hardening, TLS expiry & backup freshness (`pytest`, Bandit, Trivy) |
