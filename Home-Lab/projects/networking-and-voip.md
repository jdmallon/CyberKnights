# Networking and VoIP Services

[Portfolio index](../README.md)

## Objective

Practise administering common network services and troubleshooting a private voice-over-IP environment.

## Implementation

- Configure local DNS and DHCP services and DNS filtering with AdGuard Home.
- Use WireGuard and Tailscale for secure remote administration.
- Work with firewalls, reverse proxies and secure application access.
- Deploy a containerized Asterisk PBX and configure SIP endpoints and an analogue telephone adapter.
- Configure routing for test extensions, voicemail and an incoming call group.
- Investigate connectivity and audio issues by checking service configuration, call signalling and media flow.

## Verification and lessons

I verified local extension-to-extension calls, echo and voicemail tests, inbound routing and two-way audio. I also added PBX monitoring and configuration backup routines.

The PBX project provided practical experience in the distinction between SIP signalling and media transport and the importance of checking both when diagnosing one-way audio.

**Technologies:** TCP/IP, DNS, DHCP, AdGuard Home, WireGuard, Tailscale, Asterisk, SIP, Grandstream ATA, Docker, Uptime Kuma.

**Scope:** Personal network and lab services; no subscriber or telephone records included.
