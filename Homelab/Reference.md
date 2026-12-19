---
title: Reference
description: 
published: true
date: 2026-12-19T17:32:13.302Z
tags: 
editor: markdown
dateCreated: 2026-05-31T13:14:00.524Z
---

# Reference

## IP Addresses

| Host             | IP            | Hostname    |
| ---------------- | ------------- | ----------- |
| Router (FRITZ!Box) | 192.168.1.254 |           |
| eir box (access point) | 192.168.1.253 |       |
| Proxmox host     | 192.168.1.3   | HL-HV01P    |
| Core VM          | 192.168.1.4   | HL-CORE01V  |
| Services VM      | 192.168.1.5   | HL-SRV01V   |
| Observability VM | 192.168.1.7   | HL-OBS01V   |
| HAOS VM          | 192.168.1.6   |             |
| Open WebUI / Ollama | 192.168.1.85 |            |
| External Dedi    | 192.99.0.159  | SYS-MISC01P |

## Domain Reference

| Service        | URL                                            | VM       | Auth                            |
| -------------- | ---------------------------------------------- | -------- | ------------------------------- |
| Homepage       | https://homepage.lan.nathanryder.xyz           | Core     | None                            |
| Traefik        | https://traefik.lan.nathanryder.xyz/dashboard/ | Core     | Authentik forward auth          |
| AdGuard        | https://adguard.lan.nathanryder.xyz            | Core     | Authentik forward auth          |
| Portainer      | https://portainer.lan.nathanryder.xyz          | Core     | Authentik OIDC                  |
| Authentik      | https://auth.lan.nathanryder.xyz               | Core     |                                 |
| Wiki.js        | https://wiki.lan.nathanryder.xyz               | Services | Authentik OIDC                  |
| Actual Budget  | https://actualbudget.lan.nathanryder.xyz       | Services | Authentik OIDC                  |
| Wealthfolio    | https://wealthfolio.lan.nathanryder.xyz        | Services | Authentik forward auth          |
| Mealie         | https://mealie.lan.nathanryder.xyz             | Services | Authentik OIDC                  |
| Paperless-ngx  | https://paperless.lan.nathanryder.xyz          | Services | Authentik OIDC                  |
| Wallos         | https://wallos.lan.nathanryder.xyz             | Services |                                 |
| SparkyFitness  | https://sparky.lan.nathanryder.xyz             | Services |                                 |
| Timeline       | https://timeline.lan.nathanryder.xyz           | Services | App's own OIDC                  |
| Grafana        | https://grafana.lan.nathanryder.xyz            | Obs      | Authentik OIDC                  |
| Prometheus     | https://prometheus.lan.nathanryder.xyz         | Obs      |                                 |
| Uptime Kuma    | https://uptime.lan.nathanryder.xyz             | Obs      | Authentik forward auth          |
| Open WebUI     | https://openwebui.lan.nathanryder.xyz          | .85      |                                 |
| Home Assistant | https://homeassistant.lan.nathanryder.xyz      | HAOS     | Authentik OIDC                  |
| Proxmox        | https://proxmox.lan.nathanryder.xyz            | Host     | Authentik OIDC + local fallback |

## Port Reference (Core VM)

| Port | Protocol | Service | Notes |
|---|---|---|---|
| 53 | TCP/UDP | AdGuard | DNS |
| 80 | TCP | Traefik | HTTP, redirects to 443 |
| 443 | TCP | Traefik | HTTPS |
| 8000 | TCP | Portainer | Edge agent communication |
| 8080 | TCP | AdGuard | Web UI (mapped from container port 80) |
| 6379 | TCP | Redis | Not exposed externally, Docker network only |
| 9000 | TCP | Portainer | Internal HTTP (not exposed, Traefik routes to it) |
| 9443 | TCP | Portainer | Internal HTTPS (not used, HTTP enabled instead) |

## Port Reference (Services VM)

| Port | Protocol | Service         | Notes                                |
| ---- | -------- | --------------- | ------------------------------------ |
| 2375 | TCP      | Socket Proxy    | Read-only Docker API for Homepage    |
| 3000 | TCP      | Wiki.js         |                                      |
| 3004 | TCP      | SparkyFitness   | Frontend                             |
| 8000 | TCP      | Paperless-ngx   |                                      |
| 8080 | TCP      | Timeline        |                                      |
| 8282 | TCP      | Wallos          |                                      |
| 9000 | TCP      | Mealie          |                                      |
| 5006 | TCP      | Actual Budget   |                                      |
| 8088 | TCP      | Wealthfolio     |                                      |
| 9001 | TCP      | Portainer Agent | Edge agent (if using standard agent) |

## Port Reference (Observability VM)

| Port  | Protocol | Service       | Notes                                  |
| ----- | -------- | ------------- | -------------------------------------- |
| 3000  | TCP      | Grafana       |                                        |
| 3001  | TCP      | Uptime Kuma   |                                        |
| 3100  | TCP      | Loki          | Push target for Alloy, no Traefik route |
| 9090  | TCP      | Prometheus    |                                        |

## Ports on every host

| Port  | Service       | Notes                              |
| ----- | ------------- | ---------------------------------- |
| 9100  | node-exporter | Scraped by Prometheus (incl. Proxmox host) |
| 12345 | Alloy         | Alloy UI/metrics                   |

## Direct Access (Bypasses Traefik)

| Service        | URL                      | Notes                             |
| -------------- | ------------------------ | --------------------------------- |
| Proxmox        | https://192.168.1.3:8006 | Always accessible, local auth     |
| AdGuard        | http://192.168.1.4:8080  | Fallback if Traefik is down       |
| Portainer      | http://192.168.1.4:8000  | Edge agent port, also fallback UI |


