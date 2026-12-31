# Home Lab Portfolio

**John Mallon | Independent infrastructure and cybersecurity projects**

This portfolio describes systems I have built, configured and maintained for personal learning. The work is separate from my professional employment and focuses on the practical operation and recovery of Linux systems, network services and defensive security tooling.

## Project index

| Project | Skills demonstrated |
| --- | --- |
| [Linux and container operations](projects/linux-container-operations.md) | Linux administration, Docker Compose, systemd, service maintenance |
| [Infrastructure monitoring](projects/infrastructure-monitoring.md) | Prometheus, Grafana, service health, operational reporting |
| [Networking and VoIP](projects/networking-and-voip.md) | DNS, DHCP, VPNs, SIP, Asterisk, troubleshooting |
| [Defensive security lab](projects/defensive-security-lab.md) | Wazuh, OpenCanary, isolated VMs, Suricata rule validation |
| [Backup and recovery](projects/backup-and-recovery.md) | Restic, NAS, encrypted backups, integrity checks, restore testing |

## Architecture overview

The diagram is a functional overview of the lab. It intentionally excludes live network addresses, actual machine names, network paths and account details.

```mermaid
flowchart TD
    A[Linux systems and Raspberry Pi hosts] --> B[Container services]
    A --> C[Host and service monitoring]
    A --> D[Defensive security monitoring]
    A --> E[Backup and recovery]
    F[Network services and secure remote access] --> A
    G[Isolated virtual lab] --> D
    B --> C
    C --> H[Operational dashboards]
    E --> I[NAS and encrypted offline backup]
```

## What these projects demonstrate

I use this environment to practise deployment, troubleshooting, change planning, monitoring, documentation and recovery. I check service status after maintenance and test recovery paths independently of the services being protected.

The descriptions summarize completed or ongoing practical work. They do not contain a complete configuration export, credentials, production customer data, or claims of professional SOC/DevOps employment. Diagrams are simplified for public presentation.

[GitHub profile](https://github.com/jdmallon) · [Academic projects](../README.md#university-of-toronto-cybersecurity-boot-camp) · [LinkedIn](https://www.linkedin.com/in/john-mallon-10053a330/)
