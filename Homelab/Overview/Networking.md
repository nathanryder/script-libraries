---
title: Networking
description: 
published: true
date: 2026-12-19T17:32:11.717Z
tags: 
editor: markdown
dateCreated: 2026-05-31T13:13:58.879Z
---

# Networking

## Overview

The homelab runs on a home LAN (`192.168.1.0/24`) behind a FRITZ!Box router at `192.168.1.254`. The old eir Sagemcom box is at `192.168.1.253` and is only used as an access point.

All VMs have static IPs configured via cloud-init (Core VM, Services VM) or via the HAOS network configuration interface (HAOS VM).

## DNS

AdGuard Home runs on the Core VM at `192.168.1.4:53` and serves as the DNS server for the network. It handles:

- Ad blocking via blocklists
- Local DNS rewrites for `*.lan.nathanryder.xyz`
- Upstream DNS forwarding to Cloudflare (`1.1.1.1`)

The Core VM itself does not use AdGuard for DNS - it uses `1.1.1.1` directly via a locked `/etc/resolv.conf` file. This avoids a circular dependency where AdGuard going down would take out the Core VM's ability to pull Docker images or reach the internet.

Individual Docker containers that need to resolve internal domains have `dns: 192.168.1.4` configured in their compose files.

### Handing out AdGuard as DNS

Unlike the eir router, the FRITZ!Box can give LAN clients AdGuard as their DNS server over DHCP: Home Network > Network > Network Settings > IPv4 Settings > Local DNS server = `192.168.1.4`.

## Reverse Proxy

All web traffic goes through Traefik on the Core VM at `192.168.1.4:443`. Traefik terminates TLS and routes requests to the appropriate backend service.

## Remote Access

Tailscale provides encrypted remote access. It is installed at the host level on the VMs (not in Docker). Remote devices need the Tailscale app installed and must be logged into the same Tailscale account.

No ports are forwarded on the router. There is no public IP exposure.

## Sections

- IP Reference - all IP addresses in use
- Domain Reference - all internal domains
- DNS Configuration - AdGuard setup and rewrites
- Tailscale - setup and device list

