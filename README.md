# CupraFlow

SecuryBlack's traffic agent. Since 0.2.0 it owns the server's Caddy proxy (`sb-caddy`): it installs it and manages one HTTPS route per app, and CromoForge asks it for routes. Multi-node routing, health checks and failover are not built yet. See the [workspace wiki](../sb-wiki/Producto/Estado%20actual.md).

## Use with SecuryBlack

SecuryBlack is a hosted panel for server metrics, security findings and alerts. This repository contains the native agent; the hosted panel is a separate part of the product.

CupraFlow remains under development. The demo introduces the broader SecuryBlack product; it does not demonstrate operational HA or networking support in this agent.

[Watch the 42-second product demo](https://securyblack.com/en?utm_source=github&utm_medium=referral&utm_campaign=agent_readme&utm_content=cupra-flow#how-it-works) · [Open the hosted panel](https://app.securyblack.com) · [Installation documentation](https://securyblack.com/en/docs/installation)

Follow the agent-specific installation and configuration instructions below. Use the hosted panel to obtain connection settings for your server.

[![Website](https://img.shields.io/badge/Website-securyblack.com-F97316?style=flat-square)](https://securyblack.com/en/agents/cupraflow)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-SecuryBlack-33E1BF?style=flat-square)](https://securyblack.com)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/built%20with-Rust-orange.svg)](https://www.rust-lang.org/)

> **Part of the SecuryBlack ecosystem:**
> [OxiPulse (Metrics)](https://github.com/securyblack/oxi-pulse) · [FerroSentry (Security)](https://github.com/securyblack/ferro-sentry) · **CupraFlow (Networking/HA development)** · [CromoForge (Docker/PostgreSQL)](https://github.com/securyblack/cromo-forge) · [TitanVault (Backups)](https://github.com/securyblack/titan-vault) · [SecuryBlack Cloud](https://securyblack.com)

---

## What it does today (0.2.0, Linux)

- Installs and owns `sb-caddy` (Caddy 2.10 in Docker, admin API on `127.0.0.1:2019`).
- Orders through the SecuryBlack panel: `proxy_install`, `proxy_status`, `route_set`, `route_remove`, `route_list`.
- Traffic per domain every minute (requests, 4xx/5xx and latency) to the panel, through the local Nexus agent.
- A local socket for CromoForge, so app deployments change their route through CupraFlow.

Planned, not built: several upstreams per route, health checks, load balancing and forwarding between nodes.

## Install (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/securyblack/cupra-flow/main/scripts/install.sh | sudo bash -s -- --token <TOKEN>
```

```bash
cupraflow status          # status socket snapshot
cupraflow top             # live TUI
journalctl -fu cupraflow  # logs
```

### Behind another proxy

If another proxy (Traefik, nginx…) already owns ports 80 and 443, set this in `/etc/cupraflow/config.toml` **before** installing Caddy from the panel:

```toml
behind_proxy = "172.18.0.1:8090"
```

Then restart the agent (`systemctl restart cupraflow`): the config is read at start. Reinstalling keeps the line.

Caddy then listens there in plain HTTP, trusting `X-Forwarded-*` from private networks (the front proxy), opens neither 80 nor 443 and gets no certificates: TLS is the front proxy's job. Point the front proxy's route for each domain at that address, keeping the `Host` header.

---

## 🌐 SecuryBlack Open Source Ecosystem

CupraFlow is the networking and high-availability pillar of the SecuryBlack modular agent suite:

| Agent | Core Focus | Official Website | Repository |
| :--- | :--- | :--- | :--- |
| **OxiPulse** | Server telemetry and OTLP metrics | [securyblack.com](https://securyblack.com/en/agents/oxipulse) | [securyblack/oxi-pulse](https://github.com/securyblack/oxi-pulse) |
| **FerroSentry** | Security audits, firewall and fail2ban/CrowdSec management | [securyblack.com](https://securyblack.com/en/agents/ferrosentry) | [securyblack/ferro-sentry](https://github.com/securyblack/ferro-sentry) |
| **CupraFlow** | Domains, HTTPS and traffic for your apps | [securyblack.com](https://securyblack.com/en/agents/cupraflow) | [securyblack/cupra-flow](https://github.com/securyblack/cupra-flow) |
| **CromoForge** | Docker containers, logs & PostgreSQL management | [securyblack.com](https://securyblack.com/en/agents/cromoforge) | [securyblack/cromo-forge](https://github.com/securyblack/cromo-forge) |
| **TitanVault** | Backups to S3-compatible storage, with restore | [securyblack.com](https://securyblack.com/en/agents/titanvault) | [securyblack/titan-vault](https://github.com/securyblack/titan-vault) |

All agents can be centrally managed with unified observability by connecting them to [SecuryBlack Cloud](https://securyblack.com).

---

## License

CupraFlow is licensed under the [Apache License, Version 2.0](LICENSE).
## Maintainer context (workspace)

English is the primary language for this repository's public documentation. Shared product decisions, commercial terms and the backlog live in the [workspace wiki](../sb-wiki/Índice.md), [current state](../sb-wiki/Producto/Estado%20actual.md) and [product log](../sb-wiki/Producto/Bitácora.md). These links require `sb-wiki` as a sibling checkout. Keep agent-specific usage and technical contracts here; update shared decisions in the wiki.
