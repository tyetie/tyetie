# Tyler Williams — Cybersecurity & Infrastructure Engineering
> **Focus:** B.S. in Cybersecurity & Information Assurance (in progress) · Shipping sanitized Linux/Zero-Trust automation  
> **Active Certs:** CompTIA A+, Network+, Security+, Project+ · ITIL Foundations · Linux Essentials

> **Engineering note:** I treat homelabs like production with training wheels—sanitized templates, automated CI/CD gates, and documented failure modes over *"works on my box."*

Building repeatable, automated, and Zero-Trust security infrastructure on Linux. Every repository below is sanitized for public review, includes offline demo modes or templates, and is continuously gated by automated CI/CD security scanning (**pytest**, **Bandit**, **ShellCheck**, and **Trivy**).

```mermaid
flowchart LR
  A["1. Harden & IaC<br/>(Ubuntu / Compose)"] --> B["2. Detect & Enrich<br/>(Wazuh / AbuseIPDB)"]
  B --> C["3. Zero-Trust Access<br/>(Tailscale / WireGuard)"]
  C --> D["4. Scan, Backup & Audit<br/>(Trivy / Restic / Host)"]
```
## 90-Second Recruiter Map

| If You Care About | Start Here | What to Look For |
| :--- | :--- | :--- |
| **Hardening & IaC** | `atlas-hardened-homelab` | Ubuntu baseline, Compose controls, Caddy wildcard HTTPS (DNS-01), Wazuh FIM exclusions, Discord alerting |
| **Detection & Triage** | `atlas-threat-enricher` & `atlas-container-vuln-scanner` | Deduplication, allowlists, fixable CVE filtering |
| **Zero-Trust & DR** | `atlas-zero-trust-access`, `atlas-restic-dr`, `atlas-host-auditor` | STRIDE notes, `--demo` fixtures, restore verification |

## Featured Security Portfolio

| Phase | Project | Focus | CI/CD Status |
| :--- | :--- | :--- | :--- |
| **1. Build Securely** | [`atlas-hardened-homelab`](https://github.com/tyetie/atlas-hardened-homelab) | Infrastructure as Code (Docker Compose), day-one Ubuntu hardening baseline, zero-port-forward wildcard HTTPS (Caddy + Cloudflare DNS-01), Wazuh SIEM/FIM with custom Discord alerting, and automated misconfiguration scanning. | ![CI](https://github.com/tyetie/atlas-hardened-homelab/actions/workflows/security-scan.yml/badge.svg) |
| **2. Monitor Automatically** | [`atlas-threat-enricher`](https://github.com/tyetie/atlas-threat-enricher) | Stateful Python SOC pipeline: UFW log parsing, AbuseIPDB enrichment, SQLite deduplication, benign-scanner filtering, and Discord alerting. | ![CI](https://github.com/tyetie/atlas-threat-enricher/actions/workflows/ci.yml/badge.svg) |
| **3. Access Safely** | [`atlas-zero-trust-access`](https://github.com/tyetie/atlas-zero-trust-access) | Zero-Trust remote access blueprint (Tailscale Funnel, WireGuard, locked-down MeshCentral), STRIDE threat model, and tested Python TLS posture auditor. | ![CI](https://github.com/tyetie/atlas-zero-trust-access/actions/workflows/ci.yml/badge.svg) |
| **4. Manage Vulnerabilities** | [`atlas-container-vuln-scanner`](https://github.com/tyetie/atlas-container-vuln-scanner) | Scheduled Python container vulnerability scanner (Docker + Trivy): filters for fixable High/Critical CVEs, surfaces installed-vs-fixed upgrades, and posts prioritized Discord summaries. | ![CI](https://github.com/tyetie/atlas-container-vuln-scanner/actions/workflows/ci.yml/badge.svg) |
| **5. Verify Backups & DR** | [`atlas-restic-dr`](https://github.com/tyetie/atlas-restic-dr) | Encrypted Restic-over-SFTP backup & DR harness with pre-backup DB dump hooks, exclusion templates, 5% subset integrity checks, Discord alerting, and non-destructive restore testing. | [![CI](https://github.com/tyetie/atlas-restic-dr/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-restic-dr/actions/workflows/ci.yml) |
| **6. Shift-Left Opsec** | [`atlas-repo-hygiene`](https://github.com/tyetie/atlas-repo-hygiene) | Python CLI, pre-commit hook & CI guard catching leaked webhooks/tokens/IPs/tailnet domains and risky Compose tags (`:latest` DBs, missing `no-new-privileges`). | [![CI](https://github.com/tyetie/atlas-repo-hygiene/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-repo-hygiene/actions/workflows/ci.yml) |
| **7. Audit Posture** | [`atlas-host-auditor`](https://github.com/tyetie/atlas-host-auditor) | Read-only Python posture auditor with built-in redaction and offline `--demo` fixtures reporting SSH/UFW, Docker hardening, TLS expiry, and backup freshness as Markdown/JSON. | [![CI](https://github.com/tyetie/atlas-host-auditor/actions/workflows/ci.yml/badge.svg)](https://github.com/tyetie/atlas-host-auditor/actions/workflows/ci.yml) |

## Trade-Offs & Restraint

- **Hardware-aware scope:** Tuned for constrained hosts and edge nodes—favoring lean scripts, SQLite state, and offline `--demo` fixtures over bloated lab sprawl.
- **Signal over volume:** Built around deduplication, allowlists, and severity routing so alerts stay actionable instead of turning into background noise.
- **Pruned, not padded:** Retired experiments stay out of active claims; every linked repo reflects a real failure mode or repeatable control.

> **Sanitization contract:** LAN IPs, tailnet hostnames, webhook tokens, and live credentials are stripped or replaced with placeholders before commit, backed by `gitleaks`, Bandit, ShellCheck, and Trivy gates.

## Real Bugs I Fixed

- **FIM noise vs. signal:** Excluded high-churn database/journal paths (like `mongodb_data` and SQLite WAL/SHM files) so real config drift wasn't buried.
- **Python 3.10 f-string trap:** Caught a backslash escaping failure inside a webhook integration that broke alert delivery.
- **CI drift:** Pinned/updated broken action tags and scoped static-analysis suppressions instead of disabling security gates.


## Core Stack
- **Security & Operations:** Linux (Ubuntu) Hardening, UFW, Fail2Ban, Wazuh SIEM & FIM, Zero-Trust Networking (Tailscale/WireGuard), STRIDE Threat Modeling, TLS/PKI Auditing, Container Vulnerability Management
- **Automation & DevSecOps:** Python, Bash, Docker Compose, GitHub Actions, Pytest, Bandit, ShellCheck, Trivy

### Additional Security Automation & Auditing Projects

| Project | Purpose | Key Controls & Stack |
| :--- | :--- | :--- |
| **[atlas-restic-dr](https://github.com/tyetie/atlas-restic-dr)** | Automated Encrypted Backup & Restore Harness | Restic-over-SFTP, pre-backup DB dump hooks, exclusion templates, 5% subset integrity checks, non-destructive restore testing, Discord alerts (ShellCheck, `pytest`, Trivy) |
| **[atlas-repo-hygiene](https://github.com/tyetie/atlas-repo-hygiene)** | Config Drift & Secret-Sanitization Guard | Shift-left Python CLI, pre-commit hook & CI guard catching leaked webhooks/tokens/IPs/tailnet domains and risky Compose tags (`:latest` DBs, missing `no-new-privileges`) (`pytest`, Bandit, Trivy) |
| **[atlas-host-auditor](https://github.com/tyetie/atlas-host-auditor)** | Read-Only Host Posture Auditor | Read-only Python collector with built-in redaction and offline `--demo` fixtures reporting SSH/UFW, Docker hardening, TLS expiry & backup freshness (`pytest`, Bandit, Trivy) |
