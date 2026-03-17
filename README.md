# Project 4 — Observability Stack (Prometheus + Grafana)

A complete monitoring and alerting stack deployed on Kubernetes using Prometheus for metrics collection, Grafana for dashboards, Alertmanager for notifications, node-exporter for host metrics, and kube-state-metrics for cluster-level visibility.

## Architecture

```
                    k3s Kubernetes Cluster
                    (monitoring namespace)

  ┌──────────────┐     scrapes      ┌──────────────────┐
  │  Prometheus  │ ◄──────────────  │  node-exporter   │
  │  :9090       │                  │  (DaemonSet)      │
  │              │ ◄──────────────  │  :9100 per node  │
  │  stores      │                  └──────────────────┘
  │  time-series │ ◄──────────────  ┌──────────────────┐
  │  metrics     │                  │ kube-state-metrics│
  └──────┬───────┘                  │  :8080           │
         │                          └──────────────────┘
         │ query
         ▼
  ┌──────────────┐      alerts      ┌──────────────────┐
  │   Grafana    │                  │  Alertmanager    │
  │  :30300      │   Prometheus ──► │  :9093           │
  │  dashboards  │                  │  email/Slack     │
  └──────────────┘                  └──────────────────┘
```

## Stack

| Component | Role | Port |
|-----------|------|------|
| Prometheus | Scrapes and stores metrics every 15s | 9090 / NodePort 30090 |
| Grafana | Visualises metrics with dashboards | 80 / NodePort 30300 |
| Alertmanager | Routes alerts to email/Slack/PagerDuty | 9093 |
| node-exporter | CPU, memory, disk, network per node | 9100 |
| kube-state-metrics | Pod restarts, deployment health, K8s state | 8080 |

## Project Structure

```
04-observability/
├── prometheus/
│   ├── prometheus-deployment.yaml    # Prometheus pod + NodePort service
│   └── prometheus-configmap.yaml     # Scrape configs and alert rules
├── grafana/
│   └── grafana-deployment.yaml       # Grafana pod + NodePort service
├── alertmanager/
│   └── alertmanager-deployment.yaml  # Alertmanager pod + config
├── alerts/
│   └── alert-rules.yaml              # CPU, memory, pod restart alerts
├── node-exporter-daemonset.yaml      # DaemonSet — runs on every node
└── kube-state-metrics.yaml           # Cluster state metrics exporter
```

## Setup

### 1. Create the monitoring namespace
```bash
kubectl create namespace monitoring
```

### 2. Deploy node-exporter (runs on every node)
```bash
kubectl apply -f node-exporter-daemonset.yaml
```

### 3. Deploy kube-state-metrics
```bash
kubectl apply -f kube-state-metrics.yaml
```

### 4. Deploy Prometheus with scrape config
```bash
kubectl apply -f prometheus/prometheus-configmap.yaml
kubectl apply -f prometheus/prometheus-deployment.yaml
```

### 5. Deploy Alertmanager
```bash
kubectl apply -f alertmanager/alertmanager-deployment.yaml
```

### 6. Deploy Grafana
```bash
kubectl apply -f grafana/grafana-deployment.yaml
```

### 7. Verify everything is running
```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

## Accessing the Stack

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | `http://<NODE_IP>:30300` | admin / admin |
| Prometheus | `http://<NODE_IP>:30090` | None (no auth) |

**Grafana first login:** You will be prompted to change the password from `admin` to something secure.

### Add Prometheus as a data source in Grafana
1. Settings → Data Sources → Add data source
2. Choose **Prometheus**
3. URL: `http://prometheus-service:9090`
4. Click Save & Test

### Import dashboards
- **Node Exporter Full** → Import ID: `1860`
- **Kubernetes Cluster Overview** → Import ID: `315`

## Prometheus Scrape Config (Key Lesson)

The standard `kubernetes_sd_configs` (service discovery) approach requires extra RBAC that k3s restricts by default. Use `static_configs` with the actual node IPs instead:

```yaml
scrape_configs:
  - job_name: 'kubernetes-nodes'
    static_configs:
      - targets:
          - '10.0.1.122:9100'   # master node
          - '10.0.1.177:9100'   # worker node

  - job_name: 'kube-state-metrics'
    static_configs:
      - targets: ['kube-state-metrics:8080']
```

Get your node IPs with:
```bash
kubectl get nodes -o wide
```

## Sample Alert Rules

```yaml
groups:
  - name: cluster-alerts
    rules:
      - alert: HighCPU
        expr: 100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU usage above 80% for 5 minutes"

      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) * 60 * 15 > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Pod is crash-looping"
```

## What This Demonstrates

- **Observability pillars** — metrics collection, dashboards, alerting
- **DaemonSet pattern** — node-exporter runs exactly one pod per node automatically
- **Prometheus pull model** — Prometheus scrapes targets on a schedule (not pushed to)
- **PromQL** — query language for time-series data (rates, aggregations, thresholds)
- **Grafana data sources** — connecting visualisation to a metrics backend
- **Alert routing** — rules define conditions, Alertmanager handles notification delivery
- **Static vs service discovery** — practical approach for fixed-size clusters
- **hostNetwork + hostPID** — required for node-exporter to see real host-level metrics
