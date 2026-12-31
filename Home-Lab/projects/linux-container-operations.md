# Linux and Container Operations

[Portfolio index](../README.md)

## Objective

Build and maintain a multi-host Linux environment for learning service administration, container deployment and repeatable maintenance.

## Environment

Physical Linux machines and Raspberry Pi hosts run Ubuntu, Fedora, Debian-based systems and containerized services. I use SSH and Cockpit for administration and Docker Compose and Portainer for application deployment.

## Implementation

- Maintain Linux packages, systemd services and timers, remote access and host firewalls.
- Deploy containerized applications with persistent configuration and data volumes.
- Use Portainer and Dozzle to inspect container state and logs.
- Develop maintenance reporting to distinguish available updates, required reboots and reporting health.
- Preserve configuration backups before significant upgrades and check the affected services afterward.

## Verification and lessons

I have performed package and container upgrades, reviewed service status and logs after changes, and checked maintenance reports against host state. This work reinforces the importance of separating application configuration from persistent data and verifying service availability after updates.

**Technologies:** Linux, Bash, systemd, SSH, Cockpit, Docker, Docker Compose, Portainer, Dozzle.

**Scope:** Independent lab work and ongoing maintenance.
