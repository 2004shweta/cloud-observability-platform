# ⚡ Cloud Observability & Alerting Platform

**End-to-End Infrastructure Monitoring · Centralized Logging · Automated Alerting**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Loki](https://img.shields.io/badge/Loki-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 🔍 Overview

A containerized observability platform designed to monitor infrastructure health, track endpoint availability, centralize system logs, and detect operational failures.

Built around the **Prometheus + Grafana ecosystem**, this project integrates metrics collection, blackbox probing, log aggregation, and alert management into a unified monitoring environment.

It demonstrates practical infrastructure monitoring, failure detection, centralized logging, and operational troubleshooting across Linux hosts and Docker containers.

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph INFRA["Infrastructure Layer"]
        NODE["Node Exporter"]
        HOST["Linux Host Logs"]
        ENDPOINTS["HTTP / HTTPS / TCP / DNS"]
    end

    subgraph COLLECTION["Collection Layer"]
        PROM["Prometheus"]
        BLACKBOX["Blackbox Exporter"]
        ALLOY["Grafana Alloy"]
    end

    subgraph STORAGE["Storage & Alerting"]
        LOKI["Loki"]
        ALERT["Alertmanager"]
    end

    subgraph VIS["Visualization"]
        GRAFANA["Grafana Dashboards"]
    end

    NODE --> PROM
    ENDPOINTS --> BLACKBOX
    BLACKBOX --> PROM
    PROM --> ALERT
    PROM --> GRAFANA
    HOST --> ALLOY
    ALLOY --> LOKI
    LOKI --> GRAFANA
    ALERT --> GRAFANA
```

## 🧰 Technology Stack

| Technology | Purpose |
|---|---|
| ![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?logo=prometheus&logoColor=white) **Prometheus** | Metrics scraping, time-series storage and alert evaluation |
| **Node Exporter** | Linux host CPU, memory, disk and network metrics |
| **Blackbox Exporter** | HTTP, HTTPS, TCP and DNS endpoint probing |
| ![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white) **Grafana** | Monitoring dashboards and visualization |
| **Loki** | Centralized log aggregation and querying |
| **Grafana Alloy** | Docker container and host log collection |
| **Alertmanager** | Alert grouping and routing |
| ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) **Docker Compose** | Multi-container orchestration |
| ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) **Python** | Configuration validation |
| ![Linux](https://img.shields.io/badge/-Linux-FCC624?logo=linux&logoColor=black) **Linux / Bash** | Host administration and troubleshooting |
| ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) **Git** | Version control |

## ✨ Core Capabilities

### 📊 Infrastructure Monitoring

- CPU utilization and system load monitoring.
- Memory usage and availability.
- Disk and filesystem utilization.
- Network traffic and host health.
- Linux metrics collected through Node Exporter.

### 🌐 Endpoint Availability Monitoring

- HTTP and HTTPS availability checks.
- TCP connectivity probes.
- DNS resolution monitoring.
- Probe success and response-time tracking.
- Blackbox Exporter integration with Prometheus.

### 📁 Centralized Logging

- Docker container log collection.
- Linux host log collection.
- Grafana Alloy as the telemetry collector.
- Loki for centralized log storage and querying.
- Log exploration through Grafana.

### 🚨 Alerting & Incident Detection

- 14 custom Prometheus alert rules.
- Host availability and resource alerts.
- Endpoint probe failure alerts.
- Monitoring stack health alerts.
- Alert grouping and routing through Alertmanager.

## 📈 Grafana Dashboards

Four preconfigured dashboards provide visibility into the monitoring environment.

| Dashboard | Monitoring Focus |
|---|---|
| **Node Exporter – Host Overview** | CPU, RAM, disk, filesystem and network |
| **Blackbox Exporter – Endpoint Probes** | Availability and probe response times |
| **Loki – Container & Host Logs** | Docker and Linux system logs |
| **Observability Stack Health** | Service status, targets and alert activity |

## 🧪 Failure Detection & Recovery Testing

Validated the monitoring workflow by deliberately stopping Node Exporter and observing how the system responds.

**1. Simulate a failure**

```bash
docker compose stop node-exporter
```

**2. Observe the failure**

- Prometheus detects the unavailable target.
- The `HostDown` alert transitions from pending to firing.
- Alertmanager receives the active alert.

**3. Restore the service**

```bash
docker compose start node-exporter
```

Prometheus detects the recovered target, and the alert returns to inactive.

This validates the failure-detection and recovery workflow.

> **Note:** Alertmanager is configured with placeholder webhook endpoints. Configure a valid notification receiver to deliver external notifications.

## 📂 Project Structure

```text
cloud-observability-platform/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
├── validate.py
│
├── prometheus/
│   ├── prometheus.yml
│   ├── rules/
│   │   ├── host_alerts.yml
│   │   ├── blackbox_alerts.yml
│   │   └── observability_stack_alerts.yml
│   └── targets/
│
├── blackbox/
│   └── blackbox.yml
│
├── alertmanager/
│   └── alertmanager.yml
│
├── loki/
│   └── loki-config.yml
│
├── alloy/
│   └── config.alloy
│
└── grafana/
    └── provisioning/
        ├── datasources/
        ├── dashboards/
        └── dashboard-json/
```

## 🚀 Getting Started

### Prerequisites

- Ubuntu / Linux or WSL2
- Docker Engine or Docker Desktop with WSL2 integration
- Docker Compose v2+
- Python 3
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/2004shweta/cloud-observability-platform.git

cd cloud-observability-platform
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Update the Grafana administrator password inside `.env` with a strong password.

### 3. Start the Platform

```bash
docker compose up -d
```

### 4. Verify Container Status

```bash
docker compose ps
```

### 5. Access Grafana

**Dashboard URL:** http://localhost:3000

Log in using the administrator credentials configured in `.env`.

Grafana data sources and dashboards are provisioned automatically.

## 🔧 Configuration Validation

Run the project's validation script:

```bash
python3 validate.py
```

The validation process checks:

- Docker Compose configuration.
- Prometheus configuration and alert rules.
- Alertmanager configuration.
- Blackbox Exporter configuration.
- Loki configuration.
- Grafana Alloy configuration.

## 🔐 Security Considerations

- Grafana is bound to `127.0.0.1:3000`.
- Internal services communicate over a dedicated Docker network.
- Persistent data uses named Docker volumes.
- Container security options include `no-new-privileges` and dropped capabilities.
- Environment secrets are excluded from version control.
- Webhook endpoints use placeholders until a real notification receiver is configured.

> **Production consideration:** Grafana Alloy uses the Docker socket for container log collection. A read-only socket mount does not restrict Docker API operations. Use a restricted socket proxy or another controlled collection architecture before production deployment.

## 🛣️ Future Enhancements

- AWS EC2 deployment and remote host monitoring.
- Secure external alert notifications.
- TLS and authentication for remote access.
- Infrastructure provisioning with Terraform.
- CI-based monitoring configuration validation.

## 👩‍💻 Author

**Shweta Jaiswal**

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/2004shweta)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shwetajaiswal2004/)

---

**Monitor. Detect. Investigate. Recover.**

*Built to explore practical infrastructure observability and operational reliability.*
