# Defensive Security and Isolated Virtual Lab

[Portfolio index](../README.md)

## Objective

Develop practical skills in host monitoring, security event review and controlled network detection without exposing experimental systems to the wider network.

## Implementation

- Deploy a Wazuh manager and configure agents on Linux and Windows systems for security monitoring.
- Configure an OpenCanary honeypot environment and review generated security events.
- Create isolated Debian virtual machines using KVM/QEMU, libvirt and Cockpit.
- Practise reviewing service logs and validating a custom Suricata detection rule using benign HTTP traffic in the isolated lab.
- Apply firewall restrictions, network separation and controlled remote administration.

```mermaid
flowchart LR
    A[Lab virtual machine] --> B[Controlled benign test traffic]
    B --> C[Lab virtual machine]
    B --> D[Suricata detection practice]
    E[Monitored hosts] --> F[Wazuh agents]
    F --> G[Wazuh manager]
    D --> H[Log review]
    G --> H
```

## Verification and lessons

I confirmed agent reporting, verified the isolated virtual network and successfully tested the syntax of a custom Suricata rule against its configuration. Reviewing security events and related system logs has helped me practise distinguishing expected activity from events that require further investigation.

**Technologies:** Wazuh, OpenCanary, Suricata, Parrot Security, Debian, KVM/QEMU, libvirt, Cockpit, UFW.

**Scope:** Defensive educational exercises on my own equipment; no external systems tested and no live alert data or exploit instructions included.
