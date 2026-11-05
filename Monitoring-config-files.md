# Monitoring configuration files



## Telegraf — `/root/telegraf.d/telegraf.conf` on dh5 and the BlueField-3

```toml
# Working Telegraf config for dh5 and dh5bf3.
# Install as /root/telegraf.d/telegraf.conf


[[inputs.cpu]]
  percpu = true
  totalcpu = true
[[inputs.mem]]
[[outputs.opentelemetry]]
  service_address = "172.22.0.1:4317"
```

## Management compose — `/root/lab/docker-compose.yml`

```yaml
# Enough to rerun Telegraf -> collector -> Prometheus -> Grafana Explore.

services:
  otel-gw-collector:
    restart: unless-stopped
    image: docker.io/otel/opentelemetry-collector:0.92.0
    command: ["--config=/etc/otel-collector-config.yaml"]
    volumes:
      - ./grafana/otel-collector-config.yaml:/etc/otel-collector-config.yaml:z
    ports:
      - "1888:1888"
      - "8888:8888"
      - "8889:8889"
      - "13133:13133"
      - "4317:4317"
      - "55679:55679"
    networks:
      - opi

  prometheus:
    restart: unless-stopped
    image: docker.io/prom/prometheus:v2.48.1
    volumes:
      - ./grafana/prometheus.yaml:/etc/prometheus/prometheus.yml:z
    ports:
      - "9091:9090"
    networks:
      - opi

  grafana:
    restart: unless-stopped
    image: docker.io/grafana/grafana:10.2.3
    volumes:
      - ./grafana/grafana.ini:/etc/grafana/grafana.ini
      - ./grafana/grafana-datasources.yml:/etc/grafana/provisioning/datasources/datasource.yaml
    ports:
      - "3000:3000"
    networks:
      - opi

networks:
  opi:
```

## OpenTelemetry collector — `/root/lab/grafana/otel-collector-config.yaml`

```yaml
---
receivers:
  otlp:
    protocols:
      grpc:

exporters:
  prometheus:
    endpoint: "0.0.0.0:8889"
    const_labels:
      label1: value1

  logging:

processors:
  batch:

extensions:
  health_check:
  pprof:
    endpoint: :1888
  zpages:
    endpoint: :55679

service:
  extensions: [pprof, zpages, health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [logging, prometheus]
```

## Prometheus — `/root/lab/grafana/prometheus.yaml`

```yaml
---
scrape_configs:
  - job_name: 'otel-collector'
    scrape_interval: 10s
    static_configs:
      - targets: ['otel-gw-collector:8889']
      - targets: ['otel-gw-collector:8888']
```

## Grafana auth — `/root/lab/grafana/grafana.ini`

This is what makes `http://172.22.0.1:3000` open with no password.

```ini
[auth]
disable_login_form = true

[auth.anonymous]
enabled = true
org_name = Main Org.
org_role = Admin
```

## Grafana datasource — `/root/lab/grafana/grafana-datasources.yml`

This points Grafana Explore at Prometheus.

```yaml
# config file version
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    # Access mode - proxy (server in the UI) or direct (browser in the UI).
    url: http://prometheus:9090
    jsonData:
      httpMethod: POST
      manageAlerts: true
      disableRecordingRules: false
```

