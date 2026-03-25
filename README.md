# God Mode Autonomous Quant Trading Orchestrator

> Enterprise-grade, self-learning, high-frequency crypto quant trading ecosystem with modularity, maintainability, self-healing, observability, kill-switch, and dynamic risk control.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green.svg)](https://fastapi.tiangolo.com/)
[![Test Status](https://img.shields.io/badge/Tests-24%2F24%20PASS-green)](https://github.com/godmode-quant/tests)

## Why This Exists

Crypto markets operate 24/7 with extreme volatility, requiring autonomous decision-making at millisecond speeds. Traditional trading systems lack the adaptability to evolving market regimes and fail to balance aggressive profit-seeking with rigorous risk management. This orchestrator combines genetic strategy evolution, reinforcement learning, and real-time risk assessment to create a self-improving trading ecosystem that operates continuously with minimal human intervention.

## Quick Start

### Prerequisites

- Python 3.9+
- Docker and Docker Compose
- PostgreSQL 16+ (or use included docker-compose)
- Redis 7+

### Run with Docker Compose

```bash
# Clone and start all services
docker-compose up -d

# Check logs
docker-compose logs -f trading-orchestrator
```

### Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Run the API server
python -m scripts.start_orchestrator
```

The API server will be available at `http://localhost:8000`

## Key Features

### Core Engines

| Engine | Purpose |
|--------|---------|
| **ADE (Autonomous Discovery Engine)** | Genetic strategy generation with evolutionary optimization |
| **RL Engine** | Multi-agent PPO reinforcement learning with coordinated decision making |
| **SMS (Synthetic Market Simulator)** | Tail-risk, liquidation cascade, flash crash simulations |
| **Execution Engine** | TWAP/VWAP/ICEAGE algorithms, stealth stop-loss, smart routing |
| **Portfolio Engine** | Dynamic leverage 10-75x, Kelly criterion, risk parity |
| **Monitoring/Risk Engine** | SAFE_MODE, kill-switch, emergency stop mechanisms |
| **Edge Scoring Engine** | Signal evaluation and filtering |
| **HMM Regime Engine** | Market regime detection (bull/bear/sideways/high-vol/low-vol) |

### Risk Management

- **Dynamic Leverage**: 10x-75x based on confidence, Sharpe ratio, volatility, and HMM regime
- **SAFE_MODE**: Automatic leverage reduction when risk thresholds breached
- **Kill-Switch**: Emergency position closure for catastrophic events
- **Real-time VaR/CVaR**: Continuous risk metric calculation
- **Market Regime Detection**: HMM-based classification to inform strategy selection

### Security Layer

- SecretManager with environment-based secret storage
- EncryptionManager with Fernet symmetric encryption
- JWTManager for token generation/validation
- APIKeyAuth with HMAC-SHA256 signatures
- SessionManager for secure web dashboard sessions
- Rate limiting and input sanitization

### Observability

- **Prometheus Metrics**: Trading, risk, execution, and system metrics
- **Grafana Dashboards**: Pre-configured visualization panels
- **Telegram Alerts**: Real-time notifications (critical/high/info)
- **Web Dashboard**: Interactive charts with live data via WebSocket

## Architecture

```
godmode-quant-orchestrator/
├── api/                    # FastAPI application
│   ├── main.py            # Application entry point
│   └── routes.py          # API route handlers
├── ade/                   # Autonomous Discovery Engine (genetic strategies)
├── rl_engine/             # Reinforcement Learning (PPO agents)
├── sms/                   # Synthetic Market Simulator
├── execution_engine/      # Trade Execution (TWAP/VWAP/ICEAGE)
├── portfolio_engine/       # Portfolio Management
├── monitoring_risk/       # Risk Monitoring & Kill-switch
├── logging_reporting/      # Logging & Alerts
├── edge_scoring/           # Signal Scoring
├── hmm_regime/             # Market Regime Detection
├── persistence/            # Database Adapters
│   ├── postgres/          # PostgreSQL adapter
│   ├── redis/             # Redis adapter
│   └── clickhouse/        # ClickHouse adapter
├── streaming/              # Kafka Integration
├── monitoring/             # Prometheus Metrics
├── shared/                 # Shared utilities, config, security
├── tests/                  # Test suite
├── deployments/           # Kubernetes manifests
├── scripts/               # Start scripts
└── requirements.txt       # Python dependencies
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `TRADING_ENV` | `development` | Environment (development/staging/production) |
| `TRADING_MAX_LEVERAGE` | `75` | Maximum leverage allowed |
| `TRADING_MIN_LEVERAGE` | `10` | Minimum leverage allowed |
| `TRADING_TARGET_SHARPE` | `2.0` | Target Sharpe ratio |
| `TRADING_MAX_DRAWDOWN` | `0.10` | Maximum drawdown threshold |
| `TELEGRAM_ENABLED` | `false` | Enable Telegram alerts |
| `API_ENABLED` | `false` | Enable API server |
| `API_PORT` | `8000` | API server port |

### Persistence Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `TRADING_PERSISTENCE_POSTGRES_ENABLED` | `true` | Enable PostgreSQL |
| `TRADING_PERSISTENCE_REDIS_ENABLED` | `true` | Enable Redis |
| `TRADING_PERSISTENCE_CLICKHOUSE_ENABLED` | `false` | Enable ClickHouse |

## API Endpoints

### Authentication

- `POST /api/auth/login` - Login and get JWT token
- `POST /api/auth/logout` - Logout and invalidate session

### Portfolio

- `GET /api/portfolio` - Get current portfolio state
- `GET /api/portfolio/metrics` - Get performance metrics

### Strategies

- `GET /api/strategies` - List all active strategies
- `GET /api/strategies/{strategy_id}` - Get strategy details

### Trading

- `POST /api/signals` - Generate a trading signal
- `POST /api/orders` - Submit a trading order

### Monitoring

- `GET /api/monitoring/status` - Get risk and safety status
- `POST /api/monitoring/safe-mode` - Toggle safe mode
- `POST /api/monitoring/kill-switch` - Trigger/release kill switch

### Logging

- `GET /api/alerts` - Get recent alerts
- `GET /api/dashboard` - Get dashboard data

### WebSocket

- `WS /ws` - Real-time updates via WebSocket

See [API.md](API.md) for complete endpoint documentation.

## Deployment

### Docker Compose (Development)

```bash
docker-compose up -d
```

### Kubernetes (Production)

```bash
kubectl apply -f deployments/kubernetes/
```

See [DEPLOYMENT.md](DEPLOYMENT.md) for detailed deployment instructions.

## Monitoring

### Prometheus Metrics

The orchestrator exposes metrics at `/metrics` endpoint:

- `portfolio_value` - Current portfolio value
- `total_pnl` - Total profit/loss
- `sharpe_ratio` - Current Sharpe ratio
- `leverage_used` - Current leverage
- `safety_level` - Current safety level
- `orders_placed_total` - Total orders placed

### Grafana Dashboard

Import `deployments/monitoring/grafana-dashboard.json` for pre-configured visualizations.

See [MONITORING.md](MONITORING.md) for detailed monitoring setup.

## Security

The system implements multiple security layers:

- **Encryption**: Fernet symmetric encryption for sensitive data
- **Authentication**: JWT tokens with configurable expiry
- **API Security**: HMAC-SHA256 signature validation
- **Session Management**: Secure session handling with TTL
- **Rate Limiting**: Per-endpoint rate limiting
- **Input Sanitization**: All inputs validated and sanitized

See [SECURITY.md](SECURITY.md) for detailed security documentation.

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test suite
pytest tests/security/
pytest tests/integration/
```

Current test status: **24/24 PASS**

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidelines.

## License

MIT © God Mode Autonomous Quant Trading Orchestrator

## Related Documentation

- [Architecture](ARCHITECTURE.md) - Detailed system architecture
- [API Reference](API.md) - Complete API documentation
- [Deployment](DEPLOYMENT.md) - Kubernetes and Docker deployment
- [Security](SECURITY.md) - Security features and best practices
- [Monitoring](MONITORING.md) - Prometheus and Grafana setup
