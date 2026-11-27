<p align="left">
  <img src="https://raw.githubusercontent.com/The-SCI/.github/main/assets/icons/os.svg" width="44" height="44" align="absmiddle" alt="TheSCI OS" />
</p>

# TheSCI OS — Sovereign Compiled Cloud Server Operating System

[![Platform](https://img.shields.io/badge/Live_Specs-thesci.co%2Fplatform-0EA5E9?style=for-the-badge)](https://thesci.co/platform)
[![Pricing](https://img.shields.io/badge/Pricing-thesci.co%2Fpricing-F59E0B?style=for-the-badge)](https://thesci.co/pricing)
[![Agency Services](https://img.shields.io/badge/Custom_Migrations-thesci.co.in-1E293B?style=for-the-badge)](https://thesci.co.in)
[![Source Status](https://img.shields.io/badge/Core_Source-Private_Proprietary-334155?style=for-the-badge)](https://thesci.co)

> **Public Product Hub Notice:** This repository hosts public architectural documentation, benchmarks, release changelogs, roadmap tracking, and customer issue reports for **TheSCI OS**. Proprietary Go core source code is maintained in private repositories by **The SCI SolCielo Innovacion Private Limited™**.

---

## Overview

**TheSCI OS** is an ultra-low-overhead, single-binary **Go + Fiber v2** server control panel and cloud orchestration engine designed to replace bloated per-account hosting panels like **cPanel**, **Plesk**, and **CyberPanel**.

Instead of consuming 1.5 GB+ of RAM with heavy PHP/Perl daemons before hosting a single workload, TheSCI OS idles at **~15 MB RAM** while orchestrating **17 production infrastructure modules** cleanly on bare-metal or VPS Linux servers.

## Core Architecture & 17 Built-In Modules

| Layer | Underlying Engine | Key Advantages |
| :--- | :--- | :--- |
| **Reverse Proxy & Edge TLS** | Caddy 2 (HTTP/3 + QUIC) | Zero-touch Let's Encrypt auto-SSL, automatic HTTP/3, instant virtual host reload |
| **Authoritative DNS** | PowerDNS Native SQL Backend | Instant zone propagation, API-driven DNS records, DNSSEC readiness |
| **Enterprise Mail Stack** | Postfix + Dovecot + DKIM/SPF/DMARC | Automated mailbox provisioning, anti-spam policy enforcement, TLS transport |
| **Database Layer** | MariaDB + PostgreSQL Management | Pooled database provisioning, automated backups, per-tenant isolation |
| **Control Plane Binary** | Compiled Go + Fiber v2 | ~15 MB idle RAM footprint, sub-millisecond API latency, systemd-hardened services |

## TheSCI OS vs Legacy Control Panels

| Metric | TheSCI OS | cPanel / WHM | Plesk |
| :--- | :---: | :---: | :---: |
| **Idle Control-Plane RAM** | **~15 MB** | 1,500–2,500 MB | 1,200–2,000 MB |
| **Per-Account Licensing Tax** | **Zero (Flat Licensing)** | Scales steeply per cPanel account | Scales per domain tier |
| **Native HTTP/3 & Auto-SSL** | **Built-in (Caddy 2)** | Add-on / Manual tuning | Extension-dependent |
| **Data & Server Sovereignty** | **100% Private VPS / Bare-Metal** | Proprietary lock-in | Proprietary lock-in |

## Feedback, Roadmap & Enterprise Onboarding

- **Request a Feature or Integration:** Open an issue using the [Feature Request template](./.github/ISSUE_TEMPLATE/feature_request.yml).
- **Report a Bug:** Open an issue using the [Bug Report template](./.github/ISSUE_TEMPLATE/bug_report.yml).
- **Zero-Downtime cPanel Migration & Managed DevOps:** Partner with our engineering team at **[thesci.co.in](https://thesci.co.in)** or email `support@thesci.co.in`.

---

**Portals:** [thesci.co](https://thesci.co) · [thesci.co/platform](https://thesci.co/platform) · [thesci.co.in](https://thesci.co.in)  
**Legal Entity:** The SCI SolCielo Innovacion Private Limited™ (`CIN: U62011JH2025PTC025797`)
