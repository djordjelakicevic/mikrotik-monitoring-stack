# MikroTik Monitoring Stack

A complete, Docker Compose-based monitoring stack for MikroTik network devices, combining two collection approaches with alerting and dashboards.

```
MikroTik Devices
    │
    ├── API (port 8728) ──→ MKTXP ──→ Prometheus ──→ Grafana
    │                                      │
    └── SNMP (port 161) ──→ Telegraf ──┘   │
                                           ▼
                                      Alertmanager ──→ Slack / PagerDuty
```

## Components

| Component | Purpose | Port |
|-----------|---------|------|
| **MKTXP** | MikroTik exporter via RouterOS API — detailed device metrics | 49090 |
| **Telegraf** | SNMP-based collection — interface counters, system OIDs | 9273 |
| **Prometheus** | Metrics storage, alerting rules engine | 9090 |
| **Alertmanager** | Alert routing and notification (Slack, PagerDuty) | 9093 |
| **Grafana** | Dashboards and visualization | 3000 |

### MKTXP vs Telegraf SNMP — when to use which?

Both collect MikroTik metrics, but they serve different purposes:

| | MKTXP (API) | Telegraf (SNMP) |
|---|---|---|
| **Protocol** | RouterOS API | SNMP v2c/v3 |
| **Depth** | Deep — DHCP leases, firewall rules, routes, queues, BGP, PoE | Standard — interfaces, CPU, memory, system |
| **Setup** | Needs API user per device | Needs SNMP community |
| **Multi-vendor** | MikroTik only | Any SNMP device |
| **Best for** | MikroTik-specific monitoring | Unified fleet monitoring alongside other vendors |

**Recommendation:** Use MKTXP as primary for MikroTik-specific metrics. Use Telegraf SNMP if you also monitor non-MikroTik devices (Arista, Cisco, etc.) and want a single collection pipeline.

## Quick Start

### Prerequisites

- Docker and Docker Compose v2+
- Network access to MikroTik devices (API port 8728 and/or SNMP port 161)
- A dedicated read-only API user on each MikroTik device (for MKTXP)

### 1. Clone the repo

```bash
git clone https://github.com/djordjelakicevic/mikrotik-monitoring-stack.git
cd mikrotik-monitoring-stack
```

### 2. Configure your devices

**MKTXP** — edit `mktxp/mktxp.conf`:
```ini
[my-router]
    enabled = True
    hostname = 192.168.88.1
    port = 8728
    username = mktxp_user
    password = your_password
```

**Telegraf SNMP** — edit `telegraf/telegraf.conf`:
```toml
[[inputs.snmp]]
  agents = ["udp://192.168.88.1:161"]
  community = "your_community"
```

### 3. Configure Grafana credentials

```bash
cp .env.example .env
# Edit .env and set a secure password
```

### 4. Start the stack

```bash
docker compose up -d
```

### 5. Access services

| Service | URL |
|---------|-----|
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |

### 6. Verify metrics

```bash
# Check MKTXP targets
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job=="mktxp")'

# Check Telegraf targets
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job=="telegraf")'
```

## MikroTik Device Setup

### For MKTXP (API access)

Create a dedicated read-only user on each MikroTik device:

```
/user group add name=mktxp_group policy=api,read
/user add name=mktxp_user group=mktxp_group password=<SECURE_PASSWORD>
```

> **Security note**: Use a strong, unique password. The API user should have **read-only** access.

### For Telegraf (SNMP access)

Enable SNMP on each device:

```
/snmp set enabled=yes
/snmp community set 0 name=<COMMUNITY_STRING> addresses=<TELEGRAF_IP>/32
```

> **Security note**: Restrict SNMP access to the Telegraf host IP only. Use SNMPv3 in production for encrypted transport.

## Alert Rules

The stack includes production-tested alert rules in `prometheus/rules/mikrotik.yml`:

- **Availability**: device down, device disappeared (deadman)
- **Health**: CPU, memory, temperature, voltage
- **Interfaces**: link down, RX errors
- **System**: reboot detection, firmware version mismatch

Configure alert routing in `alertmanager/alertmanager.yml`. For a complete routing setup with Slack and PagerDuty, see the [prometheus-alert-rules](https://github.com/djordjelakicevic/prometheus-alert-rules) repo.

## Dashboards

Place your Grafana dashboard JSON files in `grafana/dashboards/`. They are auto-provisioned on startup.

See `grafana/dashboards/README.md` for export instructions.

## Customization

### Disable a component

If you only need MKTXP (no SNMP), comment out the `telegraf` service in `docker-compose.yml` and remove the `telegraf` scrape job from `prometheus/prometheus.yml`.

### Add more devices

- **MKTXP**: Add a new `[device-name]` section in `mktxp/mktxp.conf`
- **Telegraf**: Add the device IP to the `agents` list in `telegraf/telegraf.conf`

No restart of Prometheus needed — MKTXP and Telegraf serve all device metrics on their single endpoint.

### Persistent data

Prometheus, Alertmanager, and Grafana data are stored in Docker named volumes. To use bind mounts instead:

```yaml
# docker-compose.yml
volumes:
  - ./data/prometheus:/prometheus
```

## Project Structure

```
.
├── docker-compose.yml
├── .env.example
├── prometheus/
│   ├── prometheus.yml          # Scrape config
│   └── rules/
│       └── mikrotik.yml        # Alert rules
├── alertmanager/
│   └── alertmanager.yml        # Alert routing
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/
│   │   │   └── prometheus.yml
│   │   └── dashboards/
│   │       └── dashboards.yml
│   └── dashboards/
│       └── README.md           # Dashboard export guide
├── mktxp/
│   ├── mktxp.conf              # Device list
│   └── _mktxp.conf             # Server settings
└── telegraf/
    └── telegraf.conf            # SNMP collection config
```

## Related Projects

- [prometheus-alert-rules](https://github.com/djordjelakicevic/prometheus-alert-rules) — Production-tested alert rules for databases, networking, infrastructure, and observability

## License

MIT License. See [LICENSE](LICENSE).

## Author

**Djordje Lakicevic** — DevOps-oriented System Administrator
[LinkedIn](https://www.linkedin.com/in/djordje-lakicevic-813756227/) · [GitHub](https://github.com/djordjelakicevic)