---
title: Network-Diagram
description: 
published: true
date: 2026-12-19T17:32:10.171Z
tags: 
editor: markdown
dateCreated: 2026-05-31T13:13:57.199Z
---

# Network Diagram

## Physical Network

```
Internet
  |
FRITZ!Box router (192.168.1.254)
  +-- eir box (192.168.1.253, access point only)
  |
LAN (192.168.1.0/24)
  |
  +-- Proxmox Host HL-HV01P
  |     +-- Core VM HL-CORE01V (192.168.1.4)
  |     +-- Services VM HL-SRV01V (192.168.1.5)
  |     +-- HAOS VM (192.168.1.6)
  |     +-- Observability VM HL-OBS01V (192.168.1.7)
  |
  +-- Open WebUI / Ollama (192.168.1.85)
  +-- Other LAN devices
```

## Traffic Flow

```
External device (Tailscale)
  |
  v
Tailscale network (100.x.x.x)
  |
  v
Core VM (192.168.1.4)
  |
  v
Traefik (:443)
  |
  +-- Core VM services (Docker network)
  |     +-- AdGuard (172.20.0.x:80)
  |     +-- Portainer (172.20.0.x:9000)
  |     +-- Authentik (172.20.0.x:9000)
  |     +-- Homepage (172.20.0.x:3000)
  |
  +-- Services VM services (LAN, via traefik-kop + Redis)
  |     +-- Actual Budget (192.168.1.5:5006)
  |     +-- Wealthfolio (192.168.1.5:8088)
  |     +-- Wiki.js (192.168.1.5:3000)
  |     +-- Mealie (192.168.1.5:9000)
  |     +-- Paperless-ngx (192.168.1.5:8000)
  |     +-- Wallos (192.168.1.5:8282)
  |     +-- SparkyFitness (192.168.1.5:3004)
  |     +-- Timeline (192.168.1.5:8080)
  |
  +-- Observability VM services (LAN)
  |     +-- Grafana (192.168.1.7:3000)
  |     +-- Prometheus (192.168.1.7:9090)
  |     +-- Uptime Kuma (192.168.1.7:3001)
  |
  +-- File-provider routes
        +-- Open WebUI (192.168.1.85)
```

## Docker Networks (Core VM)

```
traefik network (172.20.0.0/16)
  +-- traefik
  +-- adguard
  +-- portainer
  +-- authentik-server
  +-- authentik-worker
  +-- authentik-postgresql
  +-- redis
  +-- homepage
```

## DNS Flow

```
Device DNS query
  |
  v
AdGuard (192.168.1.4:53)
  |
  +-- *.lan.nathanryder.xyz -> 192.168.1.4 (local rewrite)
  |
  +-- Everything else -> 1.1.1.1 (upstream)
```

## Port Reference

See the Port Reference page for a full list of ports in use.

