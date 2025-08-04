# Log Monitoring Stack

A complete log monitoring and observability stack using Grafana, Loki, Prometheus, and Fluent Bit, all containerized with Docker Compose.

## 🏗️ Architecture

This stack provides:

- **Grafana**: Visualization and dashboarding platform
- **Loki**: Log aggregation system
- **Prometheus**: Metrics collection and monitoring
- **Node Exporter**: Host system metrics (CPU, memory, disk, network)
- **Fluent Bit**: Log collection and forwarding agent

## 📋 Prerequisites

- Docker Desktop installed and running
- Docker Compose
- macOS/Linux/Windows with Docker support

## 🚀 Quick Start

1. **Clone or navigate to the project directory:**
   ```bash
   cd log-monitoring-stack
   ```

2. **Start the stack:**
   ```bash
   docker-compose up -d
   ```

3. **Verify all services are running:**
   ```bash
   docker-compose ps
   ```

## 🌐 Access Points

| Service | URL | Credentials | Purpose |
|---------|-----|-------------|---------|
| **Grafana** | <http://localhost:3000> | admin/admin | Dashboards and visualization |
| **Prometheus** | <http://localhost:9090> | None | Metrics and monitoring |
| **Node Exporter** | <http://localhost:9100> | None | Host system metrics |
| **Loki API** | <http://localhost:3100> | None | Log aggregation (API only) |

## 📊 Services Overview

### Grafana (Port 3000)
- **Login**: admin/admin (you'll be prompted to change on first login)
- **Pre-configured data sources**: Prometheus and Loki
- **Features**: 
  - Create dashboards for metrics and logs
  - Explore logs and metrics
  - Set up alerts and notifications

### Prometheus (Port 9090)

- **Access**: Direct web interface, no authentication required
- **Purpose**: Metrics collection and time-series database
- **Features**:
  - Query metrics using PromQL
  - View targets and service discovery
  - Browse available metrics

### Node Exporter (Port 9100)

- **Access**: Direct metrics endpoint, no authentication required
- **Purpose**: Host system metrics collection
- **Metrics provided**:
  - CPU usage and load averages
  - Memory utilization
  - Disk space and I/O statistics
  - Network interface statistics
  - System uptime and hardware info

### Loki (Port 3100)
- **Access**: API endpoints only (no web UI)
- **Purpose**: Log aggregation and storage
- **Key endpoints**:
  - `/ready` - Health check
  - `/metrics` - Prometheus metrics
  - `/loki/api/v1/push` - Log ingestion
  - `/loki/api/v1/query` - Log querying

### Fluent Bit
- **Purpose**: Log collection and forwarding to Loki
- **Configuration**: Automatically configured to send logs to Loki
- **Source**: Collects logs from `/var/log` directory

## 🛠️ Configuration Files

```
├── docker-compose.yml           # Main orchestration file
├── grafana/
│   └── provisioning/
│       └── datasources/
│           └── datasource.yml   # Pre-configured data sources
├── prometheus/
│   └── prometheus.yml           # Prometheus configuration
└── fluent-bit/
    ├── fluent-bit.conf         # Fluent Bit main configuration
    └── parsers.conf            # Log parsing rules
```

## 📝 Using the Stack

### Viewing Logs in Grafana

1. Open Grafana at http://localhost:3000
2. Login with admin/admin
3. Navigate to "Explore" in the left menu
4. Select "Loki" as the data source
5. Use LogQL queries like:
   ```
   {job="fluent-bit"}
   {hostname="localhost"}
   ```

### Viewing Metrics in Grafana

1. In Grafana, go to "Explore"
2. Select "Prometheus" as the data source
3. Use PromQL queries like:

   ```promql
   up
   node_cpu_seconds_total
   node_memory_MemTotal_bytes
   prometheus_tsdb_head_samples_appended_total
   ```

### Monitoring System Resources

With Node Exporter, you can query system metrics:

```promql
# CPU usage percentage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage percentage
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk usage percentage
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)
```

### Sending Custom Logs to Loki

```bash
# Send a test log message
curl -H "Content-Type: application/json" -XPOST "http://localhost:3100/loki/api/v1/push" \
--data-raw '{"streams": [{"stream": {"job": "test", "hostname": "localhost"}, "values": [["'$(date +%s%N)'", "Your log message here"]]}]}'
```

## � Exporters and Metrics

### Available Exporters

This stack includes several exporters to provide comprehensive monitoring:

- **Node Exporter**: Collects host-level metrics (CPU, memory, disk, network)
- **Prometheus**: Self-monitoring metrics
- **Loki**: Log aggregation system metrics
- **Grafana**: Dashboard platform metrics

### Key Metrics Available

**System Metrics (Node Exporter):**
- `node_cpu_seconds_total` - CPU usage by core and mode
- `node_memory_MemTotal_bytes` - Total system memory
- `node_memory_MemAvailable_bytes` - Available memory
- `node_filesystem_size_bytes` - Filesystem sizes
- `node_network_receive_bytes_total` - Network RX bytes
- `node_load1`, `node_load5`, `node_load15` - System load averages

**Application Metrics:**
- `up` - Service availability (1=up, 0=down)
- `prometheus_tsdb_head_samples_appended_total` - Prometheus ingestion rate
- `loki_distributor_ingester_clients` - Loki distributor clients
- `grafana_http_request_duration_seconds` - Grafana request latencies

### Useful PromQL Queries

**System Monitoring:**
```promql
# CPU usage percentage
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage percentage  
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Disk usage percentage
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)

# Network throughput (bytes/sec)
rate(node_network_receive_bytes_total[5m])
```

**Service Monitoring:**
```promql
# Service uptime
up

# Prometheus ingestion rate
rate(prometheus_tsdb_head_samples_appended_total[5m])

# Loki log ingestion rate
rate(loki_distributor_lines_received_total[5m])
```

## �🔧 Management Commands

### Start the stack
```bash
docker-compose up -d
```

### Stop the stack
```bash
docker-compose down
```

### View logs from a specific service
```bash
docker logs grafana
docker logs loki
docker logs prometheus
docker logs fluent-bit
```

### Restart a specific service
```bash
docker-compose restart grafana
```

### Update and restart
```bash
docker-compose down
docker-compose pull
docker-compose up -d
```

## 🐛 Troubleshooting

### Common Issues

**1. Loki returns 404 on root URL**
- This is expected behavior - Loki doesn't serve a web UI
- Use the API endpoints or access through Grafana

**2. Docker daemon not running**
```bash
# Start Docker Desktop on macOS
open -a Docker
```

**3. Containers failing to start**
```bash
# Check container logs
docker-compose logs

# Check system resources
docker system df
```

**4. Data sources not appearing in Grafana**
- Wait a few seconds for Grafana to fully start
- Check that all containers are running: `docker-compose ps`
- Restart Grafana: `docker-compose restart grafana`

### Health Checks

**Check Loki health:**
```bash
curl http://localhost:3100/ready
curl http://localhost:3100/metrics
```

**Check Prometheus health:**

```bash
curl http://localhost:9090/-/healthy
```

**Check Node Exporter metrics:**

```bash
curl http://localhost:9100/metrics | head -20
```

**Test Prometheus targets:**

```bash
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | {job: .labels.job, health: .health}'
```

**Test log ingestion:**
```bash
# Send test log
TIMESTAMP=$(date +%s%N)
curl -H "Content-Type: application/json" -XPOST "http://localhost:3100/loki/api/v1/push" \
--data-raw "{\"streams\": [{\"stream\": {\"job\": \"test\"}, \"values\": [[\"${TIMESTAMP}\", \"Test message\"]]}]}"

# Query logs in Grafana or via API
curl -s "http://localhost:3100/loki/api/v1/labels"
```

## 🔒 Security Notes

- Default credentials are admin/admin - change them in production
- Services are exposed on localhost only
- For production use, consider:
  - Setting up proper authentication
  - Using environment variables for secrets
  - Implementing TLS/SSL
  - Network security configurations

## 📈 Scaling and Production

For production deployments, consider:

- Using external volumes for data persistence
- Setting up proper monitoring and alerting
- Implementing backup strategies
- Using secrets management
- Load balancing and high availability

## 📊 Recommended Dashboards

To get started quickly with visualization, consider importing these popular Grafana dashboards:

**Node Exporter Dashboard:**
- **Dashboard ID**: 1860 (Node Exporter Full)
- **Dashboard ID**: 11074 (Node Exporter for Prometheus Dashboard)

**Prometheus Dashboard:**
- **Dashboard ID**: 3662 (Prometheus 2.0 Overview)

**Loki Dashboard:**
- **Dashboard ID**: 13639 (Loki Dashboard)

**Import Instructions:**
1. Go to Grafana → Dashboards → Import
2. Enter the Dashboard ID or upload JSON
3. Select Prometheus as the data source
4. Configure and save

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
