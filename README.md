# Log Monitoring Stack

A complete log monitoring and observability stack using Grafana, Loki, Prometheus, and Fluent Bit, all containerized with Docker Compose.

## 🏗️ Architecture

This stack provides:

- **Grafana**: Visualization and dashboarding platform
- **Loki**: Log aggregation system
- **Prometheus**: Metrics collection and monitoring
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
| **Grafana** | http://localhost:3000 | admin/admin | Dashboards and visualization |
| **Prometheus** | http://localhost:9090 | None | Metrics and monitoring |
| **Loki API** | http://localhost:3100 | None | Log aggregation (API only) |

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
   ```
   up
   prometheus_tsdb_head_samples_appended_total
   ```

### Sending Custom Logs to Loki

```bash
# Send a test log message
curl -H "Content-Type: application/json" -XPOST "http://localhost:3100/loki/api/v1/push" \
--data-raw '{"streams": [{"stream": {"job": "test", "hostname": "localhost"}, "values": [["'$(date +%s%N)'", "Your log message here"]]}]}'
```

## 🔧 Management Commands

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

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
