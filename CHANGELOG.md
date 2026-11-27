# Changelog — TheSCI OS

All notable public milestones and platform upgrades for **TheSCI OS** (`https://thesci.co/platform`).

## [2026.11] — Production 17-Module Release
### Added
- Unified **17-module infrastructure schematic** across Caddy 2 HTTP/3, PowerDNS SQL, Postfix/Dovecot, and MariaDB.
- Live 4-node telemetry health monitoring integrated across the TheSCI production suite.
- Automated zero-downtime migration playbooks for teams moving off cPanel and Plesk.

### Improved
- Reduced steady-state Go + Fiber v2 control-plane idle footprint to **~15 MB RAM**.
- Hardened TLS cipher defaults and automated SPF/DKIM/DMARC mail DNS verification.
