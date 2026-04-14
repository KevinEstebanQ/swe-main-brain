---
title: Monitoring & Observability
type: topic
tags: [monitoring, observability, devops, sre, grafana, prometheus]
sources: [monitoring-notes]
created: 2026-04-14
updated: 2026-04-14
---


# Monitoring & Observability

See [[topics/sdlc]], [[entities/kubernetes]] (prod environment).

---

## The Four Golden Signals

1. **Latency** — time to service a request (completed vs sent)
2. **Traffic** — demand on the service (requests/sec, active users)
3. **Errors** — rate of failed requests; define what "error" means; fix before users are affected
4. **Saturation** — how "full" the service is (CPU %, memory, queue depth) → triggers scaling decisions

---

## Monitoring vs Observability

- **Monitoring** — collecting raw measurements (metrics) from system resources
- **Observability** — analyzing, recognizing, and understanding the monitored data to infer internal state from external outputs

---

## Three Pillars of Observability

| Pillar | Description |
|--------|-------------|
| **Logs** | Human-readable sequential records of events; what happened |
| **Metrics** | Numerical time-series data; system health at a glance; polling strategy |
| **Traces** | Follow a request end-to-end across multiple services; identify bottlenecks |

---

## Monitoring Types

**RUM (Real User Monitoring)**
- Passive; captures real user interactions via JavaScript
- Returns: response times, load times, errors, browser types, locations

**Synthetic Monitoring (SM)**
- Active; simulates user transactions from distributed checkpoints
- Identifies problems proactively; tracks availability and responsiveness
- Flow: monitoring → checkpoint → records result → if error, test from another checkpoint → confirm → alert

---

## Alerting

Responsive component of monitoring. Defined thresholds trigger automated responses or human escalation. Critical for: defining what constitutes a failure, enabling system disengagement, bringing in human intervention when needed.

---

## Trackable Metric Categories

- **Host-based** — CPU, memory, disk space, running processes
- **Application** — service health, dependencies, component performance
- **Network/Connectivity** — connectivity, error rates, packet loss, latency, bandwidth
- **Server Pool** — individual servers and collection health

---

## Tools

| Tool | Purpose |
|------|---------|
| **Prometheus** | Metrics collection and storage; pull-based |
| **Grafana** | Visualization dashboards for Prometheus and other sources |
| **OpenTelemetry** | Vendor-neutral instrumentation standard for logs, metrics, traces |
| **Instana** | APM — automated infrastructure monitoring |

---

## Prometheus — Setup & Usage

Pull-based metrics collection. Scrapes configured HTTP endpoints at a set interval.

**Run with Docker:**
```bash
docker network create monitor
docker pull bitnami/prometheus:latest

# Create prometheus.yml config
docker run -d --name prometheus -p 9090:9090 --network monitor \
  -v $(pwd)/prometheus.yml:/opt/bitnami/prometheus/conf/prometheus.yml \
  bitnami/prometheus:latest
```

**`prometheus.yml` example:**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter1:9100']
        labels:
          group: 'monitoring_node_ex1'
```

**Flask integration:**
```python
from prometheus_flask_exporter import PrometheusMetrics
from flask import Flask

app = Flask(__name__)
metrics = PrometheusMetrics.for_app_factory()
metrics.init_app(app)
```

**Common PromQL queries for Flask:**
```
flask_http_request_duration_seconds_bucket
flask_http_request_total
process_virtual_memory_bytes
```

---

## Grafana — Setup

Cross-platform open-source visualization and analytics. Connects to Prometheus (and other sources), query → visualize → alert.

**Run with Docker:**
```bash
docker run --name=grafana -dp 3000:3000 --network monitor grafana/grafana
```

Access at `localhost:3000`. Add Prometheus as a data source, then create dashboards with PromQL queries.

---

## OpenTelemetry — Python

Vendor-neutral instrumentation standard. Three concepts: **Provider** (API entry point, holds config), **Processor** (method of sending spans), **Tracer** (creates spans).

```bash
pip install opentelemetry-instrumentation-flask flask
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
```

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor, ConsoleSpanExporter

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer(__name__)

@app.route("/roll")
def roll():
    with tracer.start_as_current_span("server_request", attributes={"endpoint": "/roll"}):
        span = trace.get_current_span()
        result = randint(1, 6)
        span.add_event("log", {"roll.result": result})
        return str(result)
```

**Auto-instrumentation (no code changes):**
```bash
opentelemetry-instrument --traces_exporter console flask run
```

---

## HTTP Log Format

Standard Apache/nginx access log structure:
```
IP - - [date] "METHOD /path HTTP/1.1" status_code bytes "-" "User-Agent"

136.145.136.38 - - [15/Nov/2018:18:21:30 +0000] "GET / HTTP/1.1" 200 553 "-" "Mozilla/5.0..."
```

Fields: IP address | identity | user identity | timestamp | request (method + path + protocol) | status code | response size | referrer | user agent.

---

> [!gap] No notes on: PromQL advanced queries, Grafana dashboard setup in detail, distributed tracing with Jaeger/Zipkin, or ELK stack (Elasticsearch, Logstash, Kibana).
