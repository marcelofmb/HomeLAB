# Homelab

A small homelab built to learn, experiment, and gain practical
experience with IT infrastructure, networking, Linux, and cybersecurity.

## Motivation

I started this project to understand how the systems and services I use
every day actually work. Instead of relying only on theory, I want to
build and manage my own environment, break things safely, troubleshoot
problems, and document what I learn.

My main interests are cybersecurity, networking, self-hosting, and
server administration.

## Goals

-   Improve my Linux and Windows Server administration skills.
-   Learn networking, VLANs, firewalling, and traffic monitoring.
-   Host useful services locally instead of relying on multiple
    subscriptions.
-   Build a safe environment for cybersecurity practice.
-   Experiment with virtualisation, containers, and monitoring.
-   Document configurations, problems, and solutions as I go.

## Hardware

| Device | Purpose | Docs |
| --- | --- | --- |
| GMKtec G3 Mini PC (Intel N100) | Always-on lightweight services (CasaOS) | [servers/gmktec-g3-n100](servers/gmktec-g3-n100/README.md) |
| Lenovo ThinkCentre M700 #1 | Proxmox VE virtualization & isolated lab VMs | [servers/thinkcentre-01-proxmox](servers/thinkcentre-01-proxmox/README.md) |
| Lenovo ThinkCentre M700 #2 | Ubuntu Server, Docker & security monitoring | [servers/thinkcentre-02-ubuntu](servers/thinkcentre-02-ubuntu/README.md) |
| NETGEAR GS308E | 8-port Gigabit managed switch | [hardware/network-topology.md](hardware/network-topology.md) |

Full specs and idle power measurement (`~23 W` combined) are documented in [hardware/equipment.md](hardware/equipment.md). The setup evolves over time, so hardware roles and services may shift.

## Software & Services

- **Proxmox VE** — virtualization and isolated lab environments
- **Ubuntu Server / Debian** — Linux server administration
- **Docker** — self-hosted containers and monitoring stack
- **Pi-hole** — network-wide DNS filtering
- **Twingate / Tailscale** — zero-trust remote access (Twingate active on N100; Tailscale used for per-service/node sharing experiments)
- **Minecraft server (Crafty)** — self-hosted game server
- **Suricata** — network intrusion detection
- **Grafana + Loki + Promtail** — metrics, log aggregation, and visualization
- **OWASP Juice Shop** — intentionally vulnerable web app for practice

Not every service runs on the same machine, and some are experimental.

## What I'm Learning

This homelab is a practical learning environment for system administration, networking, monitoring, virtualization, container management, and defensive security. Isolated VMs and intentionally vulnerable apps let me explore security concepts safely without touching always-on services.

## Documentation Index

- [Hardware Specifications & Power](hardware/equipment.md)
- [Network Topology & Telemetry Flow](hardware/network-topology.md)
- [GMKtec G3 N100 (CasaOS)](servers/gmktec-g3-n100/README.md)
- [ThinkCentre M700 #1 (Proxmox VE)](servers/thinkcentre-01-proxmox/README.md)
- [ThinkCentre M700 #2 (Ubuntu Server & Docker)](servers/thinkcentre-02-ubuntu/README.md)
- [Kali Linux Lab VM](cybersecurity/kali-linux/README.md)

The goal is not to build the biggest homelab, but to understand what I build and keep improving it.
