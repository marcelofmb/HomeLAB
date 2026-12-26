# Network Topology

This is a high-level overview of the homelab network. The setup is
evolving; this diagram does not claim to show configured VLANs, firewall
rules or exact IP addresses.

## Physical layout

``` mermaid
flowchart TD
    Internet((Internet)) --- Router[Home router]
    Router --- Switch[NETGEAR GS308E]
    Switch --- N100[GMKtec N100]
    Switch --- M700A[ThinkCentre M700 #1<br/>Proxmox VE]
    Switch --- M700B[ThinkCentre M700 #2<br/>Ubuntu Server]
```

## Log & Security Telemetry Flow

```mermaid
flowchart LR
    subgraph PVE["ThinkCentre M700 #1 — Proxmox VE (Isolated Lab)"]
        Kali["Kali Linux VM"]
        WinSrv["Windows Server VMs"]
    end

    subgraph UBU["ThinkCentre M700 #2 — Ubuntu Server / Docker"]
        Juice["OWASP Juice Shop"]
        AuthLog["/var/log/auth.log"]
        Suricata["Suricata IDS (eve.json)"]
        Promtail["Promtail"]
        Loki["Loki"]
        Grafana["Grafana Dashboards"]

        AuthLog --> Promtail
        Suricata --> Promtail
        Juice -.->|Lab Traffic| Suricata
        Promtail --> Loki
        Loki --> Grafana
    end

    Kali -.->|Authorized Lab Tests| Juice
```

## Network goals

- Understand IP addressing, DNS, and DHCP.
- Practise managed switching and VLAN configuration.
- Learn firewall rules and network segmentation.
- Monitor traffic and investigate suspicious activity.
- Keep security experiments isolated from always-on services.

## Services and technologies

| Technology | Purpose | Status |
| --- | --- | --- |
| NETGEAR GS308E | Managed switching | In use |
| Twingate / Tailscale | Secure remote access | Twingate active on N100; Tailscale for node-sharing experiments |
| Pi-hole | DNS filtering | Active on N100 |
| Suricata | Network threat detection | Lab use |
| Grafana / Loki / Promtail | Log aggregation & dashboards | Active on M700 #2 |
| VLANs | Separate devices and experiments | Learning / planned |

