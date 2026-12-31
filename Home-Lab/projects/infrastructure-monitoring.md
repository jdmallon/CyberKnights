# Infrastructure Monitoring and Operational Reporting

[Portfolio index](../README.md)

## Objective

Improve visibility of system availability, resource usage and maintenance requirements across several Linux hosts.

## Implementation

- Configure Prometheus to collect host metrics from node exporters.
- Build and maintain Grafana monitoring dashboards.
- Configure Uptime Kuma to track service availability and scheduled health reports.
- Use Dozzle for container log review and Beszel for host visibility.
- Integrate maintenance summaries into an operations dashboard so update status and reboot requirements can be reviewed together.

```mermaid
flowchart LR
    A[Linux hosts] --> B[Node exporters]
    B --> C[Prometheus]
    C --> D[Grafana]
    E[Service availability checks] --> F[Uptime Kuma]
    G[Container logs] --> H[Dozzle]
    I[Maintenance reports] --> J[Operations dashboard]
```

## Verification and lessons

During a December 2026 monitoring review, Prometheus targets were confirmed as UP across the configured Linux hosts. I also validated thermal metrics, added new hosts to monitoring and configured service health checks.

A service can be reachable while an underlying component is unhealthy. Host metrics, application checks and log review provide different kinds of evidence and are useful together during troubleshooting.

**Technologies:** Prometheus, Grafana, node exporter, Uptime Kuma, Dozzle, Beszel, Bash, systemd.

**Scope:** Independent lab implementation and ongoing monitoring.
