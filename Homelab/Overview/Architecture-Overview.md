---
title: Architecture Overview
description: 
published: true
date: 2026-12-19T17:34:58.985Z
tags: 
editor: markdown
dateCreated: 2026-05-31T13:13:55.443Z
---

# Architecture Overview

## Physical Setup

A single Proxmox host (`HL-HV01P`, a TRIGKEY S5 mini PC) runs four VMs on a home LAN (`192.168.1.0/24`). The router is a FRITZ!Box at `192.168.1.254`; the old eir Sagemcom box (`192.168.1.253`) is now only an access point.

## VMs

| VM               | Hostname   | IP          | Purpose                            |
| ---------------- | ---------- | ----------- | ---------------------------------- |
| Core VM          | HL-CORE01V | 192.168.1.4 | Infrastructure and networking      |
| Services VM      | HL-SRV01V  | 192.168.1.5 | User-facing applications           |
| Observability VM | HL-OBS01V  | 192.168.1.7 | Observability, logging, monitoring |
| HAOS VM          | -          | 192.168.1.6 | Home Assistant OS                  |

## Core VM

Runs all infrastructure and networking services. Everything on this VM is Docker-based using rootless Docker running as the `dockeruser` user. Services include:

- Traefik - reverse proxy and SSL termination
- AdGuard Home - DNS server and ad blocker
- Authentik - identity provider and SSO
- Portainer - Docker management UI
- Redis - shared cache, used by Authentik and traefik-kop
- Homepage - service dashboard

## Services VM

Runs user-facing applications. Also uses rootless Docker. Services include:

- Actual Budget - budgeting
- Wealthfolio - investment and wealth tracking
- Wiki.js - documentation
- Mealie - recipes, meal plans, shopping lists
- Wallos - subscription tracking
- Paperless-ngx - document management (with Gotenberg, Tika, Valkey and its own Postgres)
- SparkyFitness - fitness and nutrition tracking (frontend + server images, keep them on the same version)
- Timeline - own app (`ghcr.io/nathanryder/timeline-app`)
- traefik-kop - publishes Docker labels to Redis for Traefik auto-discovery
- Socket Proxy - exposes read-only Docker API for Homepage

## Observability VM

Runs monitoring and logging. Rootless Docker like the other VMs. Services include:

- Grafana - dashboards (Authentik OIDC, admin role from the `Admin` group)
- Prometheus - metrics; scrapes node-exporter on every host plus Traefik and AdGuard metrics
- Loki - log storage (not routed through Traefik; there is no UI to expose)
- Uptime Kuma - uptime monitoring (behind Authentik forward auth); monitors are created by a script in the repo

On every VM (and the Proxmox host for node-exporter):

- Alloy - ships Docker/container logs to Loki at `192.168.1.7:3100` by IP, so logging doesn't depend on Traefik or AdGuard
- node-exporter - host metrics on `:9100`

cAdvisor was tried and removed (container names didn't come through properly).

## Other hosts

- Open WebUI / Ollama - separate host at `192.168.1.85`, published through a Traefik file-provider route (`openwebui.lan.nathanryder.xyz`)

## HAOS VM

Runs Home Assistant OS. Not Docker-managed - HAOS manages its own services via its addon supervisor. Key addons include Mosquitto, Zigbee2MQTT, and VS Code Server.

## Traffic Flow

All web traffic enters through Traefik on the Core VM. Traefik handles HTTPS termination and routing. Services on the Core VM are reached via the shared `traefik` Docker network. Services on the Services VM are reached via LAN IP and port.

```
Browser
  -> AdGuard (DNS resolves *.lan.nathanryder.xyz to 192.168.1.4)
  -> Traefik (192.168.1.4:443)
  -> Authentik (forward auth check or OIDC)
  -> Core VM service (via Docker network)
     OR
  -> Services VM service (via 192.168.1.5:PORT)
```

## Auto-Discovery

Traefik auto-discovers Core VM services via the Docker socket and container labels. For Services VM services, traefik-kop runs on the Services VM, reads container labels, and publishes routes to Redis. Traefik reads from Redis via the Redis provider.

Homepage auto-discovers Core VM containers via the local Docker socket, and Services VM containers via a read-only socket proxy running on the Services VM.

## DNS

AdGuard Home runs on the Core VM and serves as the DNS server for the network. A wildcard DNS rewrite maps `*.lan.nathanryder.xyz` to `192.168.1.4` so all internal services resolve locally without internet access.

The Core VM itself uses `1.1.1.1` directly in `/etc/resolv.conf` to avoid a circular dependency. Individual containers that need to resolve internal domains have `dns: 192.168.1.4` set in their compose files.

## Remote Access

Tailscale is installed on the VMs at the host level (not in Docker). Remote access is via Tailscale only - no ports are forwarded on the router and there is no Cloudflare Tunnel currently configured.

## Deployment and updates

Compose files live in the `nathanryder/script-libraries` GitHub repo (`docker/<service>/`). Stacks are deployed with Portainer as git-backed stacks. Image versions are pinned and updated by Renovate PRs. See Runbooks.
