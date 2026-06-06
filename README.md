# Custom Linux Monitoring Stack

A production-grade monitoring stack built from scratch on Linux without Docker.
Collects, stores and visualizes Linux system metrics in real time.

## Stack
- Node Exporter v1.8.1 — collects Linux system metrics
- Prometheus v2.51.0 — scrapes and stores metrics every 15 seconds
- Grafana v13.0.2 — visualizes metrics as live dashboards

## Dashboards built
- CPU Usage %
- Memory Usage %
- Disk Usage %
- Network Traffic

## Architecture
Node Exporter (port 9100) → Prometheus (port 9090) → Grafana (port 3000)

## How to run
- Node Exporter: sudo systemctl start node_exporter
- Prometheus: sudo systemctl start prometheus
- Grafana: sudo systemctl start grafana-server
- Open browser: http://localhost:3000

## Key concepts learned
- systemd service management
- Prometheus scrape configuration
- PromQL queries
- Grafana data sources and dashboards
- Linux security — dedicated service users
- Principle of least privilege
