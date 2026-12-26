# Equipment

A quick inventory of the hardware currently used in my homelab. The setup is evolving, so I update this page when equipment or roles change.

## Hardware Specifications

| Device | Model | CPU | RAM | Storage | Role |
| --- | --- | --- | --- | --- | --- |
| Main Server | [GMKtec G3](../servers/gmktec-g3-n100/README.md) | Intel N100 | 8 GB | 254 GB | Lightweight always-on services (CasaOS) |
| Server 1 | [Lenovo ThinkCentre M700 #1](../servers/thinkcentre-01-proxmox/README.md) | Intel Core i5-6500T | 8 GB | 128 GB | Proxmox VE & isolated lab VMs |
| Server 2 | [Lenovo ThinkCentre M700 #2](../servers/thinkcentre-02-ubuntu/README.md) | Intel Core i5-6500T | 8 GB | 128 GB | Ubuntu Server, Docker & monitoring |
| Switch | NETGEAR GS308E | — | — | — | 8-port Gigabit managed switch |

## GMKtec N100

- Processor: Intel N100
- Intended role: Run lightweight services that should remain available.
- Services: Minecraft server (Crafty), Pi-hole, Twingate, and Immich (Tailscale experiments ongoing).

## Lenovo ThinkCentre M700 #1

- Current software: Proxmox VE
- Lab VMs: Kali Linux, Windows Server Core, Windows Server GUI
- Role: Virtualization and isolated cybersecurity experiments.

## Lenovo ThinkCentre M700 #2

- Operating system: Ubuntu Server
- Container platform: Docker
- Workloads/tools: Suricata, Grafana, Loki, Promtail, OWASP Juice Shop, and RackPeek.

## NETGEAR GS308E

- 8-port Gigabit Easy Smart Managed Switch
- Role: Connect homelab devices and support managed-network experiments.

## Power

A previous idle measurement for the three computers and the switch together was approximately **23 W**. Consumption varies with workload.
