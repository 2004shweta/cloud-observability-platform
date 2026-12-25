# Cloud Observability Platform

Centralized self-hosted observability stack built with Docker Compose on WSL2 Ubuntu:

- **Prometheus** (`v3.13.7` LTS) — metrics collection, storage, and alerting rules
- **Node Exporter** (`v1.10.2`) — host CPU, memory, disk, and network metrics
- **Blackbox Exporter** (`v0.30.0`) — HTTP/HTTPS, TCP, and DNS synthetic probes
- **Alertmanager** (`v0.35.1`) — alert grouping, deduplication, inhibition, and routing
- **Loki** (`3.5.12`) — log aggregation (TSDB `v13`, 14-day retention)
- **Grafana Alloy** (`v1.23.0`) — Docker container and host log collector
- **Grafana** (`13.4.1`) — dashboards and unified visualization (bound only to `127.0.0.1:3000`)

All internal services run on the private `observability` Docker bridge network with no host port exposure. Data is persisted using five Docker named volumes.

## Architecture

```mermaid
flowchart LR
    User["Local Browser\n127.0.0.1:3000"] --> Grafana["Grafana\n(13.4.1)"]

    subgraph Net["Private Docker Bridge Network: observability"]
        Grafana -->|PromQL| Prometheus["Prometheus\n(v3.13.7)"]
        Grafana -->|LogQL| Loki["Loki\n(3.5.12)"]
        Grafana -->|Proxy API v2| Alertmanager["Alertmanager\n(v0.35.1)"]

        Prometheus -->|scrape| NodeExp["Node Exporter\n(v1.10.2)"]
        Prometheus -->|/probe| Blackbox["Blackbox Exporter\n(v0.30.0)"]
        Prometheus -->|scrape| Loki
        Prometheus -->|scrape| Alloy["Grafana Alloy\n(v1.23.0)"]
        Prometheus -->|scrape| Alertmanager
        Prometheus -->|scrape| Grafana
        Prometheus -->|firing alerts| Alertmanager

        Alloy -->|push logs| Loki
    end

    DockerSock["/var/run/docker.sock\n(ro)"] --> Alloy
    HostLogs["/var/log/syslog & auth.log\n(ro)"] --> Alloy
    HostProc["/proc, /sys, / (ro)"] --> NodeExp
```

### Persistent Volumes

| Volume | Service | Container Path | Purpose |
| --- | --- | --- | --- |
| `cloud-observability-platform_prometheus_data` | `prometheus` | `/prometheus` | TSDB blocks, WAL, head chunks |
| `cloud-observability-platform_alertmanager_data` | `alertmanager` | `/alertmanager` | Silences and notification logs |
| `cloud-observability-platform_loki_data` | `loki` | `/loki` | Log chunks, TSDB index, WAL, compactor |
| `cloud-observability-platform_alloy_data` | `alloy` | `/var/lib/alloy/data` | Log tail positions and component state |
| `cloud-observability-platform_grafana_data` | `grafana` | `/var/lib/grafana` | SQLite DB (`grafana.db`), plugins, state |

## Service URLs

Only **Grafana** is published to the host (`127.0.0.1:3000`). All other services are reachable only inside the `observability` Docker network.

| Service | Host URL | Internal Docker URL | Exposure |
| --- | --- | --- | --- |
| Grafana | `http://localhost:3000` (`http://127.0.0.1:3000`) | `http://grafana:3000` | Loopback only (`127.0.0.1:3000`) |
| Prometheus | *Not exposed* | `http://prometheus:9090` | Internal only |
| Node Exporter | *Not exposed* | `http://node-exporter:9100` | Internal only |
| Blackbox Exporter | *Not exposed* | `http://blackbox-exporter:9115` | Internal only |
| Alertmanager | *Not exposed* | `http://alertmanager:9093` | Internal only |
| Loki | *Not exposed* | `http://loki:3100` | Internal only |
| Grafana Alloy | *Not exposed* | `http://alloy:12345` | Internal only |

## Directory Structure

```text
cloud-observability-platform/
├── docker-compose.yml
├── .env.example
├── .env                      # Local secrets (gitignored, mode 0600)
├── .gitignore
├── README.md
├── prometheus/
│   ├── prometheus.yml
│   ├── rules/
│   │   ├── host_alerts.yml
│   │   ├── blackbox_alerts.yml
│   │   └── observability_stack_alerts.yml
│   └── targets/
│       ├── nodes.yml
│       ├── blackbox_http.yml
│       └── blackbox_tcp.yml
├── blackbox/
│   └── blackbox.yml
├── alertmanager/
│   └── alertmanager.yml
├── loki/
│   └── loki-config.yml
├── alloy/
│   └── config.alloy
└── grafana/
    ├── provisioning/
    │   ├── datasources/datasources.yml
    │   └── dashboards/dashboards.yml
    └── dashboards/
        ├── node-exporter.json
        ├── blackbox-exporter.json
        ├── loki-logs.json
        └── stack-health.json
```

## Quick Start (WSL2 Ubuntu)

### Prerequisites

- **WSL2 Ubuntu** (or a Linux host with Docker Engine)
- **Docker Engine / Docker Desktop** with WSL2 integration enabled
- **Docker Compose v2+** (`docker compose version`)
- **Python 3** (used below to generate a random `.env` password)
- **Git**

Run all Docker commands from your **WSL2 Ubuntu** shell.

### Setup

1. Clone the repository and enter the project directory (replace `<your-username>` with your GitHub handle):

   ```bash
   git clone https://github.com/<your-username>/cloud-observability-platform.git
   cd cloud-observability-platform
   ```

2. Create `.env` from `.env.example` and generate a secure Grafana admin password (avoid `$` characters to prevent Docker Compose interpolation issues; never commit `.env`):

   ```bash
   python3 -c '
   import os, secrets, shutil
   shutil.copyfile(".env.example", ".env")
   pw = secrets.token_urlsafe(24)
   with open(".env", "r") as f:
       content = f.read()
   with open(".env", "w") as f:
       f.write(content.replace("CHANGE_ME_TO_A_STRONG_PASSWORD", pw))
   os.chmod(".env", 0o600)
   '
   ```

   To retrieve your generated password locally when signing in (do not share or commit it):

   ```bash
   grep '^GRAFANA_ADMIN_USER=' .env
   grep '^GRAFANA_ADMIN_PASSWORD=' .env
   ```

3. Review and replace placeholder `.invalid` alert receivers in `alertmanager/alertmanager.yml` before using in production.

4. Validate the Compose file and all service configs (see [Validation Commands](#validation-commands)).

5. Start the stack and wait for all seven containers to become healthy:

   ```bash
   docker compose up -d --wait --wait-timeout 180
   ```

6. Open Grafana at [http://localhost:3000](http://localhost:3000) (or [http://127.0.0.1:3000](http://127.0.0.1:3000)) and sign in with `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD`. Starter dashboards are provisioned under the **Observability** folder:
   - **Node Exporter - Host Overview**
   - **Blackbox Exporter - Endpoint Probes**
   - **Loki - Container & Host Logs**
   - **Observability Stack Health**

## Validation Commands

Run these before starting or after editing configurations:

### 1. Validate Docker Compose syntax and interpolation

Use `--quiet` so secrets from `.env` are not printed to the terminal:

```bash
docker compose config --quiet
docker compose config --services
```

### 2. Validate Prometheus config and alerting rules

```bash
docker run --rm \
  -v "$(pwd)/prometheus:/etc/prometheus:ro" \
  --entrypoint promtool \
  prom/prometheus:v3.13.7 \
  check config /etc/prometheus/prometheus.yml

docker run --rm \
  -v "$(pwd)/prometheus:/etc/prometheus:ro" \
  --entrypoint sh \
  prom/prometheus:v3.13.7 \
  -c "promtool check rules /etc/prometheus/rules/*.yml"
```

### 3. Validate Alertmanager config

```bash
docker run --rm \
  -v "$(pwd)/alertmanager:/etc/alertmanager:ro" \
  --entrypoint amtool \
  prom/alertmanager:v0.35.1 \
  check-config /etc/alertmanager/alertmanager.yml
```

### 4. Validate Blackbox Exporter config

```bash
docker run --rm \
  -v "$(pwd)/blackbox:/etc/blackbox_exporter:ro" \
  prom/blackbox-exporter:v0.30.0 \
  --config.file=/etc/blackbox_exporter/blackbox.yml \
  --config.check
```

### 5. Validate Loki config

```bash
docker run --rm \
  -v "$(pwd)/loki:/etc/loki:ro" \
  grafana/loki:3.5.12 \
  -config.file=/etc/loki/loki-config.yml \
  -verify-config
```

### 6. Validate Grafana Alloy config

```bash
docker run --rm \
  -e ENVIRONMENT=local \
  -v "$(pwd)/alloy:/etc/alloy:ro" \
  grafana/alloy:v1.23.0 \
  validate /etc/alloy/config.alloy
```

### 7. Check container health after startup

```bash
docker compose ps
docker compose logs --tail=50
```

## Validation Results (Local WSL2 Ubuntu)

Environment: Ubuntu on WSL2 with Docker Desktop (WSL2 integration) and Docker Compose.

| Check | Status | Details |
| --- | --- | --- |
| `.env` & Secrets | PASS | Generated from `.env.example` with 32-char random password, mode `0600`, gitignored in `.gitignore`, no secret committed or printed |
| Docker Compose & Configs | PASS | Compose (`--quiet`), Prometheus config + 14 alert rules (`promtool`), Alertmanager (`amtool`), Blackbox Exporter (`--config.check`), Loki (`-verify-config`), and Alloy (`validate`) all passed |
| Containers | PASS | 7/7 healthy (`prometheus`, `node-exporter`, `blackbox-exporter`, `alertmanager`, `loki`, `alloy`, `grafana`) |
| Prometheus Targets | PASS | 13/13 active targets `UP` with empty `lastError` (`prometheus`, `alertmanager`, `loki`, `alloy`, `grafana`, `node_exporter`, 4 `blackbox_http`, 3 `blackbox_tcp`) |
| Blackbox Probes | PASS | 7/7 probes returning `probe_success = 1` (HTTP: grafana, prometheus, loki, alertmanager; TCP: grafana, prometheus, loki) |
| Node Exporter Metrics | PASS | Host CPU, memory, and filesystem metrics scraped and queryable via Prometheus |
| Prometheus Alert Rules | PASS | 3 groups, 14 rules, 0 evaluation errors; read-only filesystem false positives excluded |
| Alertmanager | PASS | Cluster status `ready`, 0 config errors logged; placeholder `.invalid` receivers remain unconfigured by design |
| Loki Log Ingestion | PASS | Ingesting `job="docker"` (all 7 stack containers plus any other running Docker containers on the host) and `job="host_logs"` (`/var/log/syslog`), labeled with `env="local"` |
| Grafana Connectivity | PASS | `/api/health` HTTP 200 (`database: ok`, v`13.4.1`) on both `127.0.0.1:3000` and `localhost:3000`; unauthenticated `/api/datasources` returns HTTP 401; 4 dashboards provisioned under **Observability** |
| Grafana Datasources | PASS | `Prometheus` health OK, `Loki` health OK; `Alertmanager` proxy `/api/v2/status` and `/api/v2/alerts` return HTTP 200 (see Troubleshooting note on `/health`) |
| Persistence | PASS | All 5 named volumes created and actively populated (`prometheus_data`, `alertmanager_data`, `loki_data`, `alloy_data`, `grafana_data`) |
| Port Isolation | PASS | `127.0.0.1:3000` OPEN; `127.0.0.1` ports `9090`, `9100`, `9115`, `9093`, `3100`, `12345` all CLOSED |
| Alerting & Recovery Test | PASS | `HostDown` alert and recovery test verified by stopping and restoring `node-exporter` (see below) |

### Active Fixes Applied During Local Setup

1. **`docker-compose.yml` (`node-exporter` volume mount)**: Changed `/:/rootfs:ro,rslave` to `/:/rootfs:ro` because Docker Desktop WSL2 mounts `/` without shared propagation (`path / is mounted on / but it is not a shared mount`).
2. **`prometheus/rules/host_alerts.yml` (`HostDiskSpaceLow` & `HostDiskSpaceCritical`)**: Added `unless on(instance, mountpoint, device, fstype) (node_filesystem_readonly == 1)` so read-only mounts (such as kernel header mounts reported at 100%) do not raise false-positive disk alerts.

## Alerting Test & Recovery (`HostDown`)

The end-to-end alerting pipeline was verified using the `HostDown` rule (`up{job="node_exporter"} == 0`, `for: 2m`, `severity: critical`) because `node-exporter` is stateless and stopping it does not impact Grafana, Prometheus, Loki, Alloy, Alertmanager, or Blackbox probes.

1. **Simulate outage** (preserves container and volumes):

   ```bash
   docker compose stop node-exporter
   ```

2. **Confirm detection in Prometheus**: After one scrape interval (~15s), `up{job="node_exporter"}` drops to `0` and `HostDown` enters `pending`:

   ```bash
   docker compose exec -T prometheus wget -qO- "http://127.0.0.1:9090/api/v1/query?query=up%7Bjob%3D%22node_exporter%22%7D"
   docker compose exec -T prometheus wget -qO- "http://127.0.0.1:9090/api/v1/alerts"
   ```

3. **Confirm firing & Alertmanager routing**: After `for: 2m` (plus Alertmanager `group_wait: 10s`), `HostDown` transitions to `firing` in Prometheus and `active` in Alertmanager (routed to `critical-webhook`; webhook delivery logs an expected error while `.invalid` placeholder URLs remain configured):

   ```bash
   docker compose exec -T prometheus wget -qO- "http://alertmanager:9093/api/v2/alerts"
   ```

4. **Restore the service**:

   ```bash
   docker compose start node-exporter
   docker compose ps node-exporter
   ```

5. **Confirm recovery**: `node-exporter` returns to `healthy`, `up{job="node_exporter"}` returns to `1`, `HostDown` clears from Prometheus on the next rule evaluation (`15s`), and Alertmanager clears the resolved alert after `resolve_timeout: 5m`.

**Verified outcome**: `node-exporter` was stopped, `HostDown` fired and recovered cleanly, and `node-exporter` is back to `healthy` with `HostDown` inactive in Prometheus and Alertmanager.

## Troubleshooting

- **`node-exporter` fails with `path / is mounted on / but it is not a shared mount`**:
  Docker Desktop on WSL2 does not use shared mount propagation for `/`. This repo uses `/:/rootfs:ro` in `docker-compose.yml`. On bare-metal Linux hosts where dynamic mount propagation is needed, you can switch back to `/:/rootfs:ro,rslave`.
- **Alloy / Loki log `timestamp too old` HTTP 400 errors**:
  On first startup, Alloy tails all existing Docker containers from the beginning of their log files. If an unrelated long-running container on your host has historical logs older than Loki's `reject_old_samples_max_age: 168h` (7 days), Loki rejects those old entries while continuing to ingest all recent and live logs normally.
- **Grafana `GET /api/datasources/uid/alertmanager/health` returns HTTP 500 (`Plugin unavailable`)**:
  In Grafana `13.4.1`, the built-in `alertmanager` datasource operates as a frontend/proxy plugin without a backend health-check handler. Verify Alertmanager connectivity via the Grafana proxy endpoints instead: `/api/datasources/proxy/uid/alertmanager/api/v2/status` and `/api/datasources/proxy/uid/alertmanager/api/v2/alerts` (both return HTTP 200).
- **`HostDiskSpaceLow` / `HostDiskSpaceCritical` on `/mnt/c`, `/Docker/host`, `/usr/lib/wsl/drivers`**:
  All three are WSL2 `9p` mounts exposing the Windows `C:` drive. When the host drive exceeds 85%/95% utilization, Prometheus accurately flags them. Free space on the Windows drive to clear these alerts, or explicitly exclude `fstype="9p"` if you only want to alert on Linux filesystems.
- **Alertmanager webhook delivery errors after alerts fire**:
  `alertmanager/alertmanager.yml` ships with RFC 2606 `.invalid` placeholder webhook URLs so no secrets or unintended external calls are committed. Replace them with real receivers (preferably via `*_file` secret mounts) when ready.
- **Windows vs WSL2 shell**:
  If `docker` fails from a sandboxed or non-WSL shell, open your WSL2 Ubuntu terminal and run `docker compose` commands from `~/cloud-observability-platform`.

## Day-2 Operations

- **Add HTTP/HTTPS or TCP probe targets**: Edit `prometheus/targets/blackbox_http.yml` or `prometheus/targets/blackbox_tcp.yml`. Prometheus reloads `file_sd` targets automatically every 30s.
- **Add remote Node Exporter hosts**: Edit `prometheus/targets/nodes.yml`.
- **Reload Prometheus config/rules** (without restarting):

  ```bash
  docker compose exec prometheus wget --post-data="" -qO- http://127.0.0.1:9090/-/reload
  ```

- **Stop the stack (preserving data volumes)**:

  ```bash
  docker compose down
  ```

## Security & Hardening Notes

- **No secrets in Git**: `.env` is ignored by `.gitignore` and restricted to mode `0600`.
- **Loki image upgrade note**: Loki is pinned to `3.5.12` because BusyBox/`wget` was removed in Loki `3.6+`. If upgrading to `3.6+` or `3.7.x`, replace the in-container `healthcheck` with an external probe.
- **Grafana exposure**: Only `127.0.0.1:3000` is published. For remote cloud access later, place a TLS-terminating reverse proxy (Caddy/Nginx/ALB) in front of Grafana and update `GRAFANA_ROOT_URL`.
- **ICMP probes**: Uncomment the `icmp` module in `blackbox/blackbox.yml` and `cap_add: [NET_RAW]` on `blackbox-exporter` in `docker-compose.yml` only if ICMP checks are needed.
- **Remote cloud ingestion**: To accept metrics from remote Alloy agents later, uncomment `--web.enable-remote-write-receiver` on Prometheus and expose Prometheus/Loki only behind TLS and authentication.
- **Backup named volumes**: Back up `prometheus_data`, `loki_data`, `alertmanager_data`, and `grafana_data` regularly. For multi-node cloud scale, migrate Loki storage from `filesystem` to S3/GCS/Azure Blob.
