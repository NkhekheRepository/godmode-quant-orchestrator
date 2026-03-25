# System Architecture

This document provides a detailed overview of the God Mode Autonomous Quant Trading Orchestrator's architecture, component interactions, and design decisions.

## High-Level Architecture

The orchestrator follows a microservices-inspired design with the following core principles:

1. **Modularity**: Each engine operates independently with well-defined interfaces
2. **Observability**: Comprehensive logging, metrics, and alerting at every layer
3. **Self-Healing**: Automatic recovery mechanisms and graceful degradation
4. **Security**: Defense-in-depth with multiple security layers

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         External Systems                                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │  Exchanges  │  │  Telegram   │  │   Grafana   │  │   Kafka     │   │
│  │  (Binance,  │  │    Bot      │  │  Dashboard  │  │  Cluster    │   │
│  │  Coinbase) │  │             │  │             │  │             │   │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘   │
└─────────┼────────────────┼────────────────┼────────────────┼──────────┘
          │                │                │                │
┌─────────▼────────────────▼────────────────▼────────────────▼──────────┐
│                         API Layer                                       │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    FastAPI Server                                │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌───────────┐ │   │
│  │  │   REST     │  │  WebSocket │  │  Security  │  │  Health   │ │   │
│  │  │  Endpoints │  │   Stream   │  │ Middleware │  │  Checks   │ │   │
│  │  └────────────┘  └────────────┘  └────────────┘  └───────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Orchestration Layer                                │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    Main Orchestrator                             │   │
│  │  Coordinates all engines, manages lifecycle, handles errors     │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         Core Engines                                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │     ADE     │  │     RL      │  │    SMS     │  │  Execution  │   │
│  │  (Genetic   │  │   Engine    │  │  (Market   │  │   Engine    │   │
│  │ Strategies) │  │   (PPO)     │  │ Simulation) │  │   (TWAP,    │   │
│  │             │  │             │  │             │  │   VWAP)     │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │  Portfolio  │  │ Monitoring  │  │    Edge    │  │    HMM      │   │
│  │  Engine     │  │ & Risk      │  │  Scoring   │  │   Regime    │   │
│  │  (Kelly,    │  │ (Kill-     │  │  (Signal   │  │  Detection  │   │
│  │  RiskParity)│  │  Switch)    │  │  Filter)   │  │             │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      Shared Infrastructure                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │  PostgreSQL │  │    Redis    │  │  ClickHouse │  │    Kafka    │   │
│  │  (Primary   │  │  (Cache,    │  │ (Analytics, │  │  (Event     │   │
│  │   Storage)  │  │   Sessions) │  │ Time-series)│  │   Stream)   │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Autonomous Discovery Engine (ADE)

**Purpose**: Genetic algorithm-based strategy generation and evolution

**Key Responsibilities**:
- Generate initial population of trading strategies
- Apply genetic operators (crossover, mutation, selection)
- Evaluate strategy fitness using Sharpe ratio
- Maintain strategy diversity to avoid local optima

**Design Decisions**:
- Population size: 50 strategies (configurable)
- Tournament selection for parent selection
- Multi-point crossover for strategy combination
- Adaptive mutation rate based on fitness convergence

**Interfaces**:
```python
class ADEEngine:
    def generate_initial_population(self) -> List[Strategy]
    def evolve_generation(self, population: List[Strategy]) -> List[Strategy]
    def evaluate_fitness(self, strategy: Strategy) -> float
    def get_all_strategies(self) -> List[Strategy]
    def get_strategy(self, strategy_id: str) -> Optional[Strategy]
```

### 2. Reinforcement Learning Engine (RL)

**Purpose**: Multi-agent PPO-based trading decision making

**Key Responsibilities**:
- Train PPO agents on historical market data
- Coordinate multiple agents for ensemble decision-making
- Handle exploration vs exploitation trade-off
- Share experience buffers between agents

**Design Decisions**:
- PPO algorithm for stable policy updates
- Confidence-weighted voting for ensemble decisions
- Experience replay with prioritized sampling
- Separate actors for different market regimes

**Interfaces**:
```python
class RLEngine:
    def train(self, data: MarketData) -> None
    def predict(self, state: MarketState) -> Action
    def update_policy(self, experiences: List[Experience]) -> None
    def get_agent_status(self) -> Dict[str, AgentStatus]
```

### 3. Synthetic Market Simulator (SMS)

**Purpose**: Realistic market simulation including edge cases

**Key Responsibilities**:
- Simulate normal market conditions
- Generate tail-risk scenarios (flash crashes, liquidations)
- Model market regime transitions
- Provide sandbox testing environment

**Design Decisions**:
- Historical data replay with injected anomalies
- Regime-aware simulation parameters
- Configurable volatility clustering
- Liquidation cascade modeling

**Interfaces**:
```python
class SMSEngine:
    def simulate_normal_day(self, regime: MarketRegime) -> MarketData
    def simulate_tail_risk(self, scenario: TailRiskScenario) -> MarketData
    def get_regime_distribution(self) -> Dict[MarketRegime, float]
```

### 4. Execution Engine

**Purpose**: Order execution with smart routing and algorithms

**Key Responsibilities**:
- Implement execution algorithms (TWAP, VWAP, ICEAGE)
- Manage order lifecycle (pending, filled, cancelled)
- Optimize for slippage and market impact
- Handle exchange connectivity and failover

**Design Decisions**:
- Async order placement for low latency
- Multi-exchange routing for best execution
- Stealth stop-loss implementation
- Configurable order timeout and retry logic

**Interfaces**:
```python
class ExecutionEngine:
    async def execute_order(self, order: Order) -> OrderResult
    async def execute_algorithm(self, algo: ExecutionAlgorithm) -> List[OrderResult]
    def cancel_order(self, order_id: str) -> bool
    def get_order_status(self, order_id: str) -> OrderStatus
```

### 5. Portfolio Engine

**Purpose**: Position management and capital allocation

**Key Responsibilities**:
- Track open positions and portfolio value
- Calculate dynamic leverage using Kelly criterion
- Implement risk parity allocation
- Calculate performance metrics

**Design Decisions**:
- Kelly criterion with fractional betting
- Risk parity for multi-asset allocation
- Real-time PnL calculation
- Drawdown tracking and alerts

**Interfaces**:
```python
class PortfolioEngine:
    def get_portfolio(self) -> Portfolio
    def calculate_leverage(self, confidence: float, sharpe: float, regime: MarketRegime) -> float
    def get_performance_metrics(self) -> PerformanceMetrics
    def allocate_capital(self, strategies: List[Strategy]) -> Allocation
```

### 6. Monitoring & Risk Engine

**Purpose**: Real-time risk assessment and safety controls

**Key Responsibilities**:
- Calculate risk metrics (VaR, CVaR, drawdown)
- Manage safety levels (Normal, Caution, Safe Mode, Emergency)
- Trigger kill-switch when necessary
- Persist risk data for analysis

**Safety Levels**:
| Level | Condition | Action |
|-------|-----------|--------|
| NORMAL | All metrics within thresholds | Full operation |
| CAUTION | Moderate drawdown or high-vol regime | Reduced leverage |
| SAFE_MODE | Threshold breach or dangerous regime | Minimal exposure |
| EMERGENCY | Catastrophic risk detected | Kill-switch activated |

**Interfaces**:
```python
class MonitoringRiskEngine:
    def assess_risk(self, portfolio: Portfolio, metrics: RiskMetrics, regime: MarketRegime) -> SafetyLevel
    def activate_safe_mode(self) -> None
    def trigger_kill_switch(self, reason: str) -> None
    def get_dynamic_leverage_limits(self, base: float) -> Dict[str, float]
```

### 7. Edge Scoring Engine

**Purpose**: Signal evaluation and filtering

**Key Responsibilities**:
- Score incoming signals based on historical performance
- Filter low-confidence signals
- Combine signals from multiple sources
- Maintain signal reputation system

**Interfaces**:
```python
class EdgeScoringEngine:
    def score_signal(self, signal: Signal) -> float
    def filter_signals(self, signals: List[Signal]) -> List[Signal]
    def update_signal_reputation(self, signal_id: str, outcome: float) -> None
```

### 8. HMM Regime Engine

**Purpose**: Market regime detection using Hidden Markov Models

**Key Responsibilities**:
- Classify market state (bull/bear/sideways)
- Detect volatility regime (high/low)
- Predict regime transitions
- Inform other engines of current regime

**Regime States**:
- BULL_LOW_VOL, BULL_HIGH_VOL
- BEAR_LOW_VOL, BEAR_HIGH_VOL
- SIDEWAYS_LOW_VOL, SIDEWAYS_HIGH_VOL
- CRASH

**Interfaces**:
```python
class HMMRegimeEngine:
    def detect_regime(self, price_data: PriceData) -> MarketRegime
    def predict_next_regime(self) -> MarketRegime
    def get_regime_probabilities(self) -> Dict[MarketRegime, float]
```

## Data Flow

### Trading Decision Flow

```
Market Data Feed
       │
       ▼
┌─────────────────┐
│  HMM Regime     │───► Current regime detected
│  Detection      │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  ADE Strategy   │───► Generate candidate strategies
│  Generation     │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  RL Multi-Agent │───► Ensemble decision
│  Decision       │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Edge Scoring   │───► Filter/prioritize signals
│  Engine         │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Risk           │───► Check leverage, VaR limits
│  Assessment     │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Execution      │───► Place orders on exchange
│  Engine         │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Portfolio      │───► Update positions, calculate PnL
│  Update         │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│  Risk Metrics   │───► Update VaR, drawdown, safety level
│  Calculation    │
└─────────────────┘
```

### Event Streaming (Kafka)

| Topic | Description | Producers | Consumers |
|-------|-------------|-----------|-----------|
| `trading-signals` | Generated trading signals | ADE, RL Engine | Edge Scoring |
| `orders` | Order submissions | Execution Engine | Portfolio Engine |
| `fills` | Order executions | Execution Engine | Portfolio Engine, Risk |
| `portfolio-updates` | Position changes | Portfolio Engine | Dashboard, Analytics |
| `risk-metrics` | Risk calculations | Risk Engine | Dashboard, Alerting |
| `alerts` | System alerts | All Engines | Telegram Bot |

## Persistence Architecture

### PostgreSQL (Primary Storage)

**Purpose**: ACID-compliant storage for critical data

**Tables**:
- `strategies` - Strategy configurations and state
- `trades` - Executed trade records
- `portfolio_snapshots` - Historical portfolio states
- `risk_metrics` - Time-series risk data

### Redis (Cache & Sessions)

**Purpose**: Low-latency access for real-time data

**Keys**:
- `portfolio:{user_id}` - Current portfolio state
- `session:{session_id}` - User session data
- `orders:{order_id}` - Active order status
- `signals:recent` - Recent trading signals
- `regime:current` - Current market regime

### ClickHouse (Analytics)

**Purpose**: High-performance analytics for time-series data

**Tables**:
- `trade_history` - All executed trades with full details
- `price_history` - OHLCV data for all symbols
- `risk_events` - Risk threshold breaches
- `signal_performance` - Signal accuracy tracking

## Security Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Request Flow                                │
│                                                                  │
│  Client Request                                                 │
│       │                                                         │
│       ▼                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │   Rate      │───►│   Input     │───►│  JWT/API    │        │
│  │   Limiter   │    │  Sanitization│    │   Key Auth  │        │
│  └─────────────┘    └─────────────┘    └──────┬──────┘        │
│                                                │                │
│                                                ▼                │
│                                         ┌─────────────┐         │
│                                         │   Session   │         │
│                                         │  Validation │         │
│                                         └──────┬──────┘         │
│                                                │                │
│                                                ▼                │
│                                         ┌─────────────┐         │
│                                         │   Route     │         │
│                                         │  Handler    │         │
│                                         └─────────────┘         │
└─────────────────────────────────────────────────────────────────┘
```

### Security Components

1. **SecretManager**: Environment-based secrets with caching
2. **EncryptionManager**: Fernet symmetric encryption for data at rest
3. **JWTManager**: Token generation/validation with expiry
4. **APIKeyAuth**: HMAC-SHA256 signature verification
5. **SessionManager**: Secure session handling with TTL

## Deployment Architecture

### Development Environment

```
┌─────────────────────────────────────────┐
│         docker-compose.yml              │
│  ┌─────────────────────────────────┐    │
│  │   Trading Orchestrator App      │    │
│  └─────────────────────────────────┘    │
│  ┌───────────┐ ┌───────────┐             │
│  │ PostgreSQL│ │   Redis   │             │
│  └───────────┘ └───────────┘             │
└─────────────────────────────────────────┘
```

### Production Environment (Kubernetes)

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                       │
│  ┌─────────────────────────────────────────────────────┐    │
│  │               Service (LoadBalancer)                │    │
│  └─────────────────────────────────────────────────────┘    │
│                          │                                    │
│  ┌───────────────────────┴───────────────────────────┐       │
│  │              Deployment (2 replicas)              │       │
│  │  ┌─────────────────────────────────────────────┐   │       │
│  │  │  Orchestrator Pod (with GPU for RL)         │   │       │
│  │  └─────────────────────────────────────────────┘   │       │
│  └───────────────────────────────────────────────────────┘       │
│                          │                                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ PostgreSQL  │  │   Redis     │  │   Kafka     │              │
│  │  StatefulSet│  │  StatefulSet│  │   StatefulSet│              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

## Configuration Management

### Hierarchical Configuration

```
Environment Variables (highest priority)
       │
       ▼
Runtime Overrides
       │
       ▼
Config Files (.env)
       │
       ▼
Base Configuration (shared/config.py)
```

### Key Configuration Parameters

| Parameter | Default | Range | Description |
|-----------|---------|-------|-------------|
| `max_leverage` | 75 | 10-100 | Maximum leverage |
| `min_leverage` | 10 | 1-20 | Minimum leverage |
| `target_sharpe` | 2.0 | 0.5-5.0 | Target Sharpe ratio |
| `max_drawdown` | 0.10 | 0.01-0.50 | Max drawdown threshold |
| `max_slippage` | 0.001 | 0.0001-0.01 | Slippage tolerance |

## Error Handling & Resilience

### Circuit Breaker Pattern

Each engine implements circuit breaker logic:
- **Closed**: Normal operation, requests go through
- **Open**: Failure threshold reached, requests fail fast
- **Half-Open**: Testing if service recovered

### Retry Strategy

- Exponential backoff with jitter
- Maximum 3 retries per operation
- Circuit breaker integration

### Graceful Degradation

If an engine fails:
1. Log error with full context
2. Use last known good state if available
3. Continue with reduced functionality
4. Alert operators via Telegram

## Performance Considerations

### Latency Targets

| Operation | Target | 99th Percentile |
|-----------|--------|-----------------|
| Signal Generation | 10ms | 50ms |
| Order Execution | 5ms | 25ms |
| Risk Assessment | 1ms | 10ms |
| Portfolio Update | 1ms | 5ms |

### Optimization Strategies

- Async/await for I/O-bound operations
- Connection pooling for databases
- Redis caching for hot data
- Batch processing for analytics

## Scaling Strategy

### Horizontal Scaling

- Multiple orchestrator replicas for redundancy
- Kafka consumers distributed across replicas
- Redis cluster for horizontal cache scaling

### Vertical Scaling

- GPU acceleration for RL training
- Larger memory allocations for strategy population
- SSD storage for time-series data
