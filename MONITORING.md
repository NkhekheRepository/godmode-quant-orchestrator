# Monitoring Guide

This guide covers setting up and using the observability features of the God Mode Quant Trading Orchestrator, including Prometheus metrics and Grafana dashboards.

## Overview

The orchestrator provides comprehensive observability through:

| Component | Purpose | Default Port |
|-----------|---------|--------------|
| **Prometheus Metrics** | Time-series metrics collection | 8000/metrics |
| **Grafana Dashboards** | Visualization and alerting | 3000 |
| **Telegram Alerts** | Real-time notifications | - |
| **WebSocket Stream** | Real-time dashboard updates | 8000/ws |

## Prometheus Metrics

### Enable Metrics

Metrics are automatically exposed at `/metrics` endpoint:

```bash
# Test metrics endpoint
curl http://localhost:8000/metrics
```

### Available Metrics

#### Portfolio Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `portfolio_value` | Gauge | Current portfolio total value in USD |
| `portfolio_cash` | Gauge | Available cash |
| `portfolio_leverage` | Gauge | Current leverage multiplier |
| `portfolio_positions` | Gauge | Number of open positions |

#### Performance Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `sharpe_ratio` | Gauge | Current Sharpe ratio |
| `total_pnl` | Counter | Cumulative profit/loss |
| `daily_pnl` | Gauge | Profit/loss for current day |
| `max_drawdown` | Gauge | Maximum drawdown from peak |
| `win_rate` | Gauge | Percentage of profitable trades |
| `total_trades` | Counter | Total number of executed trades |

#### Risk Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `var_95` | Gauge | Value at Risk (95% confidence) |
| `var_99` | Gauge | Value at Risk (99% confidence) |
| `cvar_99` | Gauge | Conditional Value at Risk |
| `safety_level` | Gauge | Current safety level (0-3) |
| `kill_switch_active` | Gauge | Kill switch status (0/1) |
| `risk_score` | Gauge | Overall risk score (0-100) |

#### Strategy Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `strategies_active` | Gauge | Number of active strategies |
| `strategies_total` | Gauge | Total strategies in pool |
| `strategy_confidence` | Gauge | Confidence of best strategy |
| `strategy_sharpe` | Gauge | Sharpe ratio of best strategy |

#### Agent Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `agents_active` | Gauge | Active RL agents |
| `agents_total` | Gauge | Total RL agents |
| `agent_confidence` | Gauge | Average agent confidence |

#### Execution Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `orders_placed_total` | Counter | Total orders placed |
| `orders_filled_total` | Counter | Total orders filled |
| `orders_cancelled_total` | Counter | Total orders cancelled |
| `orders_rejected_total` | Counter | Total orders rejected |
| `avg_slippage` | Histogram | Average slippage in basis points |
| `execution_latency` | Histogram | Order execution latency in ms |

#### System Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `component_status` | Gauge | Component health (0/1) |
| `api_request_duration` | Histogram | API request latency |
| `api_request_total` | Counter | Total API requests |

### Prometheus Configuration

#### Option 1: Service Discovery

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'godmode-orchestrator'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: keep
        regex: godmode-orchestrator
      - source_labels: [__meta_kubernetes_pod_ip]
        action: replace
        regex: (.+)
        replacement: $1:8000
        target_label: __address__
```

#### Option 2: Static Configuration

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'godmode-orchestrator'
    static_configs:
      - targets: ['orchestrator:8000']
```

#### Option 3: Docker Compose

```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"

  godmode-orchestrator:
    # ... existing config
```

### Query Examples

#### Portfolio Value Over Time
```promql
portfolio_value[1h]
```

#### Daily PnL
```promql
rate(total_pnl[24h])
```

#### Average Slippage
```promql
avg(avg_slippage_bucket)
```

#### Safety Level
```promql
safety_level{service="monitoring_risk"}
```

#### Orders by Status
```promql
sum(rate(orders_placed_total[5m])) by (status)
```

## Grafana Dashboard

### Import Dashboard

1. Open Grafana at http://localhost:3000
2. Navigate to Dashboards → Import
3. Upload `deployments/monitoring/grafana-dashboard.json`
4. Select Prometheus data source
5. Click Import

### Dashboard Panels

| Panel | Type | Description |
|-------|------|-------------|
| Portfolio Value | Graph | Portfolio value over time |
| Total PnL | Graph | Cumulative profit/loss |
| Sharpe Ratio | Graph | Sharpe ratio trend |
| Leverage Used | Graph | Current leverage |
| Safety Level | Stat | Current safety mode |
| Active Positions | Stat | Open position count |
| Active Strategies | Stat | Running strategies |
| Risk Score | Gauge | Overall risk (0-100) |
| Orders Placed | Graph | Order rate by symbol |
| Component Status | Table | Engine health |

### Create Custom Panels

#### Portfolio Panel
```json
{
  "title": "Portfolio Value",
  "type": "graph",
  "targets": [
    {
      "expr": "portfolio_value",
      "legendFormat": "Value"
    }
  ]
}
```

#### Risk Metrics Panel
```json
{
  "title": "Risk Metrics",
  "type": "gauge",
  "targets": [
    {
      "expr": "risk_score",
      "legendFormat": "Risk Score"
    }
  ],
  "fieldConfig": {
    "defaults": {
      "min": 0,
      "max": 100,
      "thresholds": {
        "mode": "absolute",
        "steps": [
          {"value": 0, "color": "green"},
          {"value": 50, "color": "yellow"},
          {"value": 80, "color": "red"}
        ]
      }
    }
  }
}
```

### Alert Rules

#### High Drawdown Alert
```yaml
groups:
  - name: trading_alerts
    rules:
      - alert: HighDrawdown
        expr: max_drawdown > 0.10
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Portfolio drawdown exceeds 10%"
```

#### Kill Switch Alert
```yaml
      - alert: KillSwitchActivated
        expr: kill_switch_active == 1
        for: 1m
        labels:
          severity: emergency
        annotations:
          summary: "Kill switch has been activated!"
```

#### Low Sharpe Alert
```yaml
      - alert: LowSharpeRatio
        expr: sharpe_ratio < 1.5
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Sharpe ratio below target"
```

## Telegram Alerts

### Configuration

```bash
# Environment variables
TELEGRAM_ENABLED=true
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
```

### Alert Levels

| Level | Trigger | Example |
|-------|---------|---------|
| **DEBUG** | Detailed debug info | Strategy iteration |
| **INFO** | Normal operations | Signal generated, order filled |
| **WARNING** | Warning conditions | Drawdown > 5%, high volatility |
| **CRITICAL** | Critical conditions | Drawdown > 10%, VaR exceeded |
| **EMERGENCY** | Emergency conditions | Kill switch activated |

### Example Alerts

```
🚨 EMERGENCY: Kill Switch Activated
━━━━━━━━━━━━━━━━━━━━━━━━━
Reason: Max drawdown exceeded 25%
Time: 2024-01-20 15:30:00 UTC
Action: All positions closed
```

```
⚠️ WARNING: High Drawdown
━━━━━━━━━━━━━━━━━━━━━━━━━
Current: 8.5%
Threshold: 7.5%
Recommendation: Consider reducing leverage
```

```
✅ INFO: Signal Executed
━━━━━━━━━━━━━━━━━━━━━━━━━
Symbol: BTC/USDT
Action: BUY
Amount: 0.1 BTC
Entry: $42,500
Confidence: 85%
```

## WebSocket Real-Time Updates

### Connect

```javascript
const ws = new WebSocket('ws://localhost:8000/ws');

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
};
```

### Message Format

```json
{
  "type": "update",
  "timestamp": "2024-01-20T15:30:00Z",
  "portfolio": {
    "total_value": 125000.50,
    "leverage": 10.0,
    "daily_pnl": 1250.00
  },
  "monitoring": {
    "safety_level": "normal",
    "kill_switch": false,
    "risk_score": 25
  },
  "regime": {
    "current": "BULL_LOW_VOL",
    "probabilities": {
      "BULL_LOW_VOL": 0.65
    }
  }
}
```

### Subscribe to Streams

```javascript
// Subscribe to specific streams
ws.send(JSON.stringify({
  type: "subscribe",
  streams: ["portfolio", "signals", "orders"]
}));
```

## Health Checks

### Endpoint

```bash
curl http://localhost:8000/health
```

### Response

```json
{
  "status": "healthy",
  "timestamp": "2024-01-20T15:30:00Z",
  "components": {
    "api": "healthy",
    "config": "healthy",
    "security": "healthy",
    "orchestrator": "healthy",
    "ade": "healthy",
    "rl": "healthy",
    "sms": "healthy",
    "execution": "healthy",
    "portfolio": "healthy",
    "monitoring": "healthy",
    "logging": "healthy"
  }
}
```

### Kubernetes Liveness Probe

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 3
```

## Logging

### Log Levels

| Level | Usage |
|-------|-------|
| DEBUG | Detailed debugging info |
| INFO | Normal operations |
| WARNING | Warning conditions |
| ERROR | Errors that don't stop operation |
| CRITICAL | Critical errors requiring action |

### Structured Logging

Logs are output in JSON format with correlation IDs:

```json
{
  "timestamp": "2024-01-20T15:30:00.123Z",
  "level": "INFO",
  "logger": "execution_engine",
  "message": "Order executed",
  "correlation_id": "corr_abc123",
  "order_id": "ord_xyz789",
  "symbol": "BTCUSDT",
  "side": "BUY",
  "amount": 0.1,
  "price": 42500.00,
  "latency_ms": 15
}
```

### Log Aggregation

#### EFK Stack (Elasticsearch, Fluentd, Kibana)

```yaml
# docker-compose.logging.yml
services:
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
    ports:
      - "9200:9200"

  fluentd:
    image: fluent/fluentd:v1.16
    volumes:
      - ./fluentd.conf:/etc/fluent/fluentd.conf
    ports:
      - "24224:24224"

  kibana:
    image: kibana:8.11.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
```

## Prometheus Rules

### Recording Rules

```yaml
groups:
  - name: trading_recording_rules
    interval: 30s
    rules:
      - record: portfolio:returns:24h
        expr: rate(total_pnl[24h]) / portfolio_value * 100

      - record: portfolio:volatility:1h
        expr: stddev(rate(total_pnl[5m])) by (symbol)

      - record: execution:fill_rate:5m
        expr: rate(orders_filled_total[5m]) / rate(orders_placed_total[5m])
```

### Alerting Rules

```yaml
groups:
  - name: trading_alerts
    interval: 30s
    rules:
      - alert: HighRiskScore
        expr: risk_score > 75
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Risk score is elevated"

      - alert: UnsafeLeverage
        expr: portfolio_leverage > 60
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Leverage exceeds safe threshold"

      - alert: SystemComponentDown
        expr: component_status == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "System component is down"

      - alert: HighSlippage
        expr: avg(avg_slippage) > 50
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Average slippage exceeds 50 bps"
```

## Metrics Retention

| Metric Type | Retention | Resolution |
|-------------|-----------|------------|
| High-resolution | 2 days | 1 second |
| Standard | 30 days | 1 minute |
| Long-term | 1 year | 1 hour |

## Troubleshooting

### Metrics Not Showing

1. Check Prometheus target status
2. Verify `/metrics` endpoint accessible
3. Check for scrape errors in Prometheus UI

### Dashboard Not Loading

1. Verify Prometheus data source configured
2. Check query syntax in panel editor
3. Look for PromQL errors in panel

### Alert Not Firing

1. Check alert rule syntax
2. Verify alert manager configuration
3. Check notification channel settings

## Best Practices

### Dashboard Design

- Use appropriate time ranges (1h for real-time, 30d for trends)
- Color-code thresholds for quick visual assessment
- Include both current values and trends
- Set reasonable refresh intervals

### Alert Tuning

- Start with conservative thresholds
- Adjust based on actual trading patterns
- Avoid alert fatigue with meaningful thresholds
- Test alerts periodically

### Metrics Naming

- Use consistent prefixes (`portfolio_`, `execution_`, `risk_`)
- Include units in names where appropriate
- Use `_total` suffix for counters

## Additional Resources

- [Prometheus Query Language](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Grafana Dashboards](https://grafana.com/docs/grafana/latest/dashboards/)
- [Alertmanager Configuration](https://prometheus.io/docs/alerting/latest/configuration/)
