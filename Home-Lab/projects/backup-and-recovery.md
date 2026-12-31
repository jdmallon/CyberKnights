# Backup Recovery and Integrity Verification

[Portfolio index](../README.md)

## Objective

Reduce the risk of data loss during maintenance, hardware failure or accidental changes, and practise verifying that backup data can be recovered.

## Implementation

- Maintain NAS-based backups and independent copies of selected services and configuration.
- Use encrypted Restic backups on offline storage.
- Schedule routine backup checks and plan periodic restoration and repository integrity tests.
- Preserve data and configuration before application upgrades.
- Verify backup freshness, integrity and selected restore operations without overwriting live data.

```mermaid
flowchart LR
    A[Selected service data and configuration] --> B[NAS backup]
    A --> C[Encrypted offline backup]
    B --> D[Verification]
    C --> D
    D --> E[Representative restore test]
    E --> F[Recovery documentation]
```

## Verification and lessons

I have verified backup file integrity and freshness, maintained pre-upgrade snapshots and performed recovery checks. Representative restore tests are used to supplement backup job status. Full repository integrity checks are planned as periodic maintenance rather than assuming a successful backup run proves every file is recoverable.

**Technologies:** Restic, Synology NAS, Linux, encrypted offline storage, checksums, systemd timers.

**Scope:** Personal lab backup and recovery practice. No backup locations, keys, credentials or personal files are included.
