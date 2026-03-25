# API Reference

The God Mode Quant Trading Orchestrator provides a RESTful API with WebSocket support for real-time updates. All endpoints are prefixed with `/api` unless otherwise noted.

## Base URL

```
http://localhost:8000
```

## Authentication

### Login

Authenticate and receive a JWT token for subsequent requests.

**Endpoint**: `POST /api/auth/login`

**Request Body**:
```json
{
  "username": "trader",
  "password": "securepassword"
}
```

**Response**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "session_id": "sess_abc123def456"
}
```

**Errors**:
| Status | Description |
|--------|-------------|
| 401 | Invalid credentials |

### Logout

Invalidate the current session.

**Endpoint**: `POST /api/auth/logout`

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| session_id | string | Yes | Session ID to invalidate |

**Response**:
```json
{
  "message": "Logged out successfully"
}
```

## Portfolio Endpoints

### Get Portfolio

Retrieve the current portfolio state including positions and cash.

**Endpoint**: `GET /api/portfolio`

**Response**:
```json
{
  "total_value": 125000.50,
  "positions": [
    {
      "symbol": "BTCUSDT",
      "side": "LONG",
      "amount": 0.5,
      "entry_price": 45000.00,
      "current_price": 47000.00,
      "leverage": 10,
      "pnl": 1000.00,
      "pnl_percent": 2.22
    }
  ],
  "cash": 75000.00,
  "leverage": 10
}
```

### Get Portfolio Metrics

Retrieve performance metrics for the portfolio.

**Endpoint**: `GET /api/portfolio/metrics`

**Response**:
```json
{
  "sharpe_ratio": 2.35,
  "max_drawdown": 0.08,
  "total_pnl": 15420.75,
  "win_rate": 0.68,
  "active_positions": 5
}
```

## Strategy Endpoints

### List Strategies

Get all active trading strategies.

**Endpoint**: `GET /api/strategies`

**Response**:
```json
{
  "strategies": [
    {
      "id": "strat_001",
      "name": "Momentum Breakout",
      "type": "TREND_FOLLOWING",
      "confidence": 0.85,
      "sharpe_ratio": 2.1,
      "status": "ACTIVE",
      "created_at": "2024-01-15T10:30:00Z"
    },
    {
      "id": "strat_002",
      "name": "Mean Reversion",
      "type": "MEAN_REVERSION",
      "confidence": 0.72,
      "sharpe_ratio": 1.8,
      "status": "ACTIVE",
      "created_at": "2024-01-16T14:20:00Z"
    }
  ]
}
```

### Get Strategy Details

Get detailed information about a specific strategy.

**Endpoint**: `GET /api/strategies/{strategy_id}`

**Path Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| strategy_id | string | Unique strategy identifier |

**Response**:
```json
{
  "id": "strat_001",
  "name": "Momentum Breakout",
  "type": "TREND_FOLLOWING",
  "description": "Captures momentum breakouts using RSI and MACD",
  "confidence": 0.85,
  "sharpe_ratio": 2.1,
  "max_drawdown": 0.12,
  "win_rate": 0.65,
  "status": "ACTIVE",
  "parameters": {
    "rsi_period": 14,
    "macd_fast": 12,
    "macd_slow": 26,
    "atr_multiplier": 2.0
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-20T16:45:00Z"
}
```

**Errors**:
| Status | Description |
|--------|-------------|
| 404 | Strategy not found |

## Trading Endpoints

### Create Signal

Generate a trading signal for evaluation.

**Endpoint**: `POST /api/signals`

**Request Body**:
```json
{
  "symbol": "BTCUSDT",
  "timeframe": "1h",
  "confidence": 0.75
}
```

**Response**:
```json
{
  "signal": {
    "id": "sig_abc123",
    "symbol": "BTCUSDT",
    "action": "BUY",
    "confidence": 0.75,
    "timestamp": "2024-01-20T12:00:00Z",
    "entry_price": 42500.00,
    "stop_loss": 41500.00,
    "take_profit": 44500.00
  }
}
```

**Signal Fields**:
| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Trading symbol |
| action | string | BUY or SELL |
| confidence | float | Signal confidence (0-1) |
| entry_price | float | Suggested entry price |
| stop_loss | float | Stop loss level |
| take_profit | float | Take profit level |

### Create Order

Submit a trading order for execution.

**Endpoint**: `POST /api/orders`

**Request Body**:
```json
{
  "symbol": "BTCUSDT",
  "side": "BUY",
  "amount": 0.1,
  "price": null,
  "leverage": 10
}
```

**Request Fields**:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| symbol | string | Yes | Trading symbol |
| side | string | Yes | BUY or SELL |
| amount | float | Yes | Order amount |
| price | float | No | Limit price (null for market) |
| leverage | int | No | Leverage (default: 10) |

**Response**:
```json
{
  "order": {
    "id": "ord_xyz789",
    "symbol": "BTCUSDT",
    "side": "BUY",
    "amount": 0.1,
    "price": null,
    "leverage": 10,
    "status": "PENDING",
    "created_at": "2024-01-20T12:00:00Z",
    "filled_at": null
  }
}
```

**Order Status Values**:
| Status | Description |
|--------|-------------|
| PENDING | Order submitted, awaiting fill |
| FILLED | Order completely filled |
| PARTIALLY_FILLED | Order partially filled |
| CANCELLED | Order cancelled |
| REJECTED | Order rejected by exchange |

## Monitoring Endpoints

### Get Monitoring Status

Get current monitoring and risk status.

**Endpoint**: `GET /api/monitoring/status`

**Response**:
```json
{
  "status": "healthy",
  "safety_level": "normal",
  "portfolio_risk": {
    "var_95": 0.025,
    "var_99": 0.045,
    "cvar_99": 0.065,
    "max_drawdown": 0.08,
    "volatility": 0.15,
    "leverage": 10.0
  },
  "kill_switch_active": false
}
```

### Toggle Safe Mode

Manually activate or deactivate safe mode.

**Endpoint**: `POST /api/monitoring/safe-mode`

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| enabled | boolean | Yes | true to activate, false to deactivate |

**Response**:
```json
{
  "safe_mode": true
}
```

**Note**: In safe mode, the system reduces leverage and position sizes to minimize risk exposure.

### Toggle Kill Switch

Manually trigger or release the emergency kill switch.

**Endpoint**: `POST /api/monitoring/kill-switch`

**Query Parameters**:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| enabled | boolean | Yes | true to activate, false to release |

**Response**:
```json
{
  "kill_switch": true
}
```

**Warning**: Activating the kill switch will immediately close all open positions and halt all trading activity.

## Alert Endpoints

### Get Alerts

Retrieve recent system alerts.

**Endpoint**: `GET /api/alerts`

**Query Parameters**:
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| limit | int | 100 | Maximum number of alerts to return |

**Response**:
```json
{
  "alerts": [
    {
      "id": "alert_001",
      "level": "WARNING",
      "message": "Drawdown exceeded 5% threshold",
      "timestamp": "2024-01-20T11:30:00Z",
      "component": "monitoring_risk"
    },
    {
      "id": "alert_002",
      "level": "INFO",
      "message": "Strategy 'Momentum Breakout' Sharpe ratio improved to 2.1",
      "timestamp": "2024-01-20T10:15:00Z",
      "component": "ade"
    }
  ]
}
```

**Alert Levels**:
| Level | Description |
|-------|-------------|
| DEBUG | Debug information |
| INFO | General information |
| WARNING | Warning condition |
| CRITICAL | Critical condition requiring attention |
| EMERGENCY | Emergency condition, kill-switch may activate |

## Dashboard Endpoints

### Get Dashboard Data

Retrieve comprehensive dashboard data for visualization.

**Endpoint**: `GET /api/dashboard`

**Response**:
```json
{
  "portfolio": {
    "total_value": 125000.50,
    "daily_pnl": 1250.00,
    "daily_pnl_percent": 1.01,
    "leverage": 10.0
  },
  "performance": {
    "sharpe_ratio": 2.35,
    "max_drawdown": 0.08,
    "win_rate": 0.68,
    "total_trades": 156,
    "profitable_trades": 106
  },
  "risk": {
    "safety_level": "normal",
    "var_95": 0.025,
    "var_99": 0.045,
    "leverage": 10.0
  },
  "regime": {
    "current": "BULL_LOW_VOL",
    "probabilities": {
      "BULL_LOW_VOL": 0.65,
      "BULL_HIGH_VOL": 0.15,
      "SIDEWAYS_LOW_VOL": 0.10,
      "SIDEWAYS_HIGH_VOL": 0.05,
      "BEAR_LOW_VOL": 0.03,
      "BEAR_HIGH_VOL": 0.02
    }
  },
  "strategies": {
    "active": 3,
    "total": 5,
    "best_performer": "strat_001"
  },
  "agents": {
    "active": 5,
    "total": 8,
    "avg_confidence": 0.78
  }
}
```

## Health Check

### Health Status

Check the health status of the API and all components.

**Endpoint**: `GET /health`

**Response**:
```json
{
  "status": "healthy",
  "timestamp": "2024-01-20T12:00:00Z",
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

## WebSocket API

### Real-time Updates

Connect to WebSocket for real-time updates.

**Endpoint**: `WS /ws`

**Connection**:
```javascript
const ws = new WebSocket('ws://localhost:8000/ws');

ws.onopen = () => {
  console.log('Connected to WebSocket');
  // Send initial ping
  ws.send(JSON.stringify({ type: 'ping' }));
};

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};
```

### Message Types

**Incoming Messages**:

| Type | Description | Payload |
|------|-------------|---------|
| ping | Keep connection alive | `{}` |
| subscribe | Subscribe to data streams | `{ "streams": ["portfolio", "signals"] }` |

**Outgoing Messages**:

| Type | Description |
|------|-------------|
| connected | Connection established |
| update | Periodic portfolio/monitoring update |
| pong | Pong response to ping |

### Update Message Format

```json
{
  "type": "update",
  "timestamp": "2024-01-20T12:00:00Z",
  "portfolio": {
    "total_value": 125000.50,
    "leverage": 10.0
  },
  "monitoring": {
    "safety_level": "normal",
    "kill_switch": false
  }
}
```

## Error Responses

All endpoints may return error responses in the following format:

```json
{
  "error": "Error description",
  "detail": "Detailed error information"
}
```

**Common HTTP Status Codes**:

| Status | Description |
|--------|-------------|
| 400 | Bad Request - Invalid parameters |
| 401 | Unauthorized - Invalid or missing authentication |
| 403 | Forbidden - Insufficient permissions |
| 404 | Not Found - Resource not found |
| 429 | Too Many Requests - Rate limit exceeded |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

## Rate Limiting

API endpoints are subject to rate limiting:

| Endpoint | Limit |
|----------|-------|
| `/api/auth/*` | 10 requests/minute |
| `/api/orders` | 60 requests/minute |
| `/api/signals` | 120 requests/minute |
| Other endpoints | 300 requests/minute |

Rate limit headers are included in responses:
- `X-RateLimit-Limit`: Maximum requests allowed
- `X-RateLimit-Remaining`: Requests remaining
- `X-RateLimit-Reset`: Unix timestamp when limit resets
