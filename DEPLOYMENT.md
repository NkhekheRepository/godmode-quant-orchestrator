# Deployment Guide

This guide covers deploying the God Mode Quant Trading Orchestrator in various environments, from local development to production Kubernetes clusters.

## Prerequisites

### System Requirements

| Component | Development | Production |
|-----------|-------------|------------|
| CPU | 2 cores | 4+ cores |
| Memory | 4 GB | 8+ GB |
| Storage | 20 GB | 100+ GB SSD |
| GPU | Optional | Recommended for RL |
| OS | Linux/macOS/Windows | Linux (Ubuntu 20.04+) |

### Required Software

- Docker 20.10+
- Docker Compose 2.0+
- Python 3.9+ (for local development)
- kubectl (for Kubernetes)
- Helm 3.0+ (optional, for Helm deployments)

## Environment Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd godmode-quant-orchestrator
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```bash
# Core settings
TRADING_ENV=production
TRADING_LOG_LEVEL=INFO
TRADING_DEBUG=false

# Risk management
TRADING_MAX_LEVERAGE=75
TRADING_MIN_LEVERAGE=10
TRADING_TARGET_SHARPE=2.0
TRADING_MAX_DRAWDOWN=0.10

# Persistence
TRADING_PERSISTENCE_POSTGRES_ENABLED=true
TRADING_PERSISTENCE_POSTGRES_CONNECTION_STRING=postgresql://trader:securepassword@postgres:5432/trading_orchestrator
TRADING_PERSISTENCE_REDIS_ENABLED=true
TRADING_PERSISTENCE_REDIS_HOST=redis
TRADING_PERSISTENCE_REDIS_PORT=6379

# API Server
API_ENABLED=true
API_HOST=0.0.0.0
API_PORT=8000

# Telegram Alerts
TELEGRAM_ENABLED=true
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id

# Security
JWT_SECRET_KEY=your_secure_jwt_secret_min_32_chars
ENCRYPTION_KEY=your_fernet_encryption_key
```

### 3. Generate Secure Keys

```bash
# Generate JWT secret (minimum 32 characters)
openssl rand -base64 32

# Generate Fernet encryption key
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

## Docker Compose (Development)

The quickest way to get started locally.

### Start All Services

```bash
docker-compose up -d
```

### Verify Services

```bash
# Check container status
docker-compose ps

# Check logs
docker-compose logs -f trading-orchestrator
```

### Access Services

| Service | URL |
|---------|-----|
| API Server | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |
| Health Check | http://localhost:8000/health |
| Redis | localhost:6379 |
| PostgreSQL | localhost:5432 |

### Stop Services

```bash
docker-compose down
# Remove volumes as well
docker-compose down -v
```

## Docker (Standalone)

### Build the Image

```bash
docker build -t godmode-quant-orchestrator:latest .
```

### Run the Container

```bash
docker run -d \
  --name godmode-orchestrator \
  -p 8000:8000 \
  -e TRADING_ENV=production \
  -e TRADING_PERSISTENCE_POSTGRES_CONNECTION_STRING=postgresql://user:pass@host:5432/db \
  -e TRADING_PERSISTENCE_REDIS_HOST=redis-host \
  godmode-quant-orchestrator:latest
```

### Production Docker Best Practices

```bash
# Run with resource limits
docker run -d \
  --name godmode-orchestrator \
  --restart=unless-stopped \
  --memory=4g \
  --cpus=2 \
  -p 8000:8000 \
  -e TRADING_ENV=production \
  godmode-quant-orchestrator:latest

# Use Docker secrets (Docker Swarm)
echo "your_secret" | docker secret create postgres_password -
```

## Kubernetes (Production)

### Prerequisites

- Running Kubernetes cluster (EKS, GKE, AKS, or self-hosted)
- kubectl configured with cluster access
- Ingress controller (optional, for external access)

### Create Secrets

```bash
# Create namespace
kubectl create namespace trading-orchestrator

# Create secrets
kubectl create secret generic trading-secrets \
  --namespace trading-orchestrator \
  --from-literal=postgres-password='your_secure_password' \
  --from-literal=redis-password='your_redis_password' \
  --from-literal=jwt-secret-key='your_jwt_secret' \
  --from-literal=encryption-key='your_encryption_key' \
  --from-literal=telegram-bot-token='your_token'
```

### Deploy with Manifests

```bash
# Apply all Kubernetes resources
kubectl apply -f deployments/kubernetes/

# Verify deployment
kubectl get pods -n trading-orchestrator
kubectl get services -n trading-orchestrator
```

### Manual Deployment Steps

#### 1. Deploy PostgreSQL

```bash
kubectl apply -f deployments/kubernetes/postgres.yaml
```

#### 2. Deploy Redis

```bash
kubectl apply -f deployments/kubernetes/redis.yaml
```

#### 3. Deploy Kafka (Optional)

```bash
kubectl apply -f deployments/kubernetes/kafka.yaml
```

#### 4. Deploy Orchestrator

```bash
kubectl apply -f deployments/kubernetes/deployment.yaml
```

### Kubernetes Resources

#### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: godmode-orchestrator
spec:
  replicas: 2
  selector:
    matchLabels:
      app: godmode-orchestrator
  template:
    spec:
      containers:
      - name: orchestrator
        image: godmode-quant-orchestrator:latest
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"
```

#### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: godmode-orchestrator
spec:
  selector:
    app: godmode-orchestrator
  ports:
  - name: api
    port: 8000
    targetPort: 8000
  type: LoadBalancer
```

### Helm Chart (Alternative)

#### Install Helm Chart

```bash
# Add repository
helm repo add godmode https://charts.godmode.trading
helm repo update

# Install chart
helm install godmode-orchestrator godmode/godmode-orchestrator \
  --namespace trading-orchestrator \
  --set image.tag=latest \
  --set replicaCount=2
```

#### Upgrade

```bash
helm upgrade godmode-orchestrator godmode/godmode-orchestrator \
  --namespace trading-orchestrator \
  --set image.tag=v1.2.0
```

## Configuration Management

### Development

```bash
# Use docker-compose override
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up
```

### Staging

```bash
# Deploy to staging
kubectl apply -f deployments/kubernetes/ -n staging
# Use staging-specific values
```

### Production

1. Use separate PostgreSQL/Redis clusters
2. Enable TLS/SSL for all connections
3. Configure backup strategies
4. Set up monitoring and alerting

## High Availability

### Multi-Replica Deployment

```yaml
# deployment.yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
```

### Pod Disruption Budget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: godmode-orchestrator-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: godmode-orchestrator
```

### Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: godmode-orchestrator-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: godmode-orchestrator
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

## Database Setup

### PostgreSQL

```bash
# Initialize database
kubectl exec -it postgres-0 -n trading-orchestrator -- psql -U trader -d trading_orchestrator

# Run migrations
kubectl exec -it godmode-orchestrator-0 -n trading-orchestrator -- python -m persistence.migrate
```

### Redis

```bash
# Verify Redis connection
kubectl exec -it redis-0 -n trading-orchestrator -- redis-cli ping
```

## Monitoring Setup

### Deploy Prometheus Operator

```bash
# Install Prometheus Operator
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml

# Create ServiceMonitor
kubectl apply -f deployments/monitoring/servicemonitor.yaml
```

### Deploy Grafana

```bash
# Install Grafana
kubectl apply -f https://raw.githubusercontent.com/grafana-operator/grafana-operator/main/deploy/manifests/latest/grafana.yaml

# Import dashboard
kubectl apply -f deployments/monitoring/grafana-dashboard.json
```

See [MONITORING.md](MONITORING.md) for detailed monitoring setup.

## Backup and Recovery

### Backup PostgreSQL

```bash
# Create backup
kubectl exec -it postgres-0 -n trading-orchestrator -- pg_dump -U trader trading_orchestrator > backup.sql

# Restore from backup
kubectl exec -i postgres-0 -n trading-orchestrator -- psql -U trader trading_orchestrator < backup.sql
```

### Backup Redis

```bash
# Create backup
kubectl exec -it redis-0 -n trading-orchestrator -- redis-cli SAVE

# Copy backup file
kubectl cp trading-orchestrator/redis-0:/data/dump.rdb ./redis-backup.rdb
```

## Troubleshooting

### Check Logs

```bash
# Kubernetes
kubectl logs -f deployment/godmode-orchestrator -n trading-orchestrator

# Docker
docker logs -f godmode-orchestrator
```

### Check Component Health

```bash
# Health endpoint
curl http://localhost:8000/health | jq

# Database connection
kubectl exec -it godmode-orchestrator-0 -n trading-orchestrator -- python -c "from persistence.postgres import adapter; print('OK')"
```

### Common Issues

| Issue | Solution |
|-------|----------|
| Pod not starting | Check logs for errors, verify secrets |
| Database connection failed | Verify connection string, check network policies |
| High memory usage | Reduce strategy population size in config |
| Slow API responses | Check Redis cache, increase replicas |

### Rollback

```bash
# Kubernetes
kubectl rollout undo deployment/godmode-orchestrator -n trading-orchestrator

# Docker
docker stop $(docker ps -aq --filter ancestor=godmode-quant-orchestrator:latest)
docker run -d $(docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -e IMAGE=godmode-quant-orchestrator:latest wagoodman/dive:latest) --rm
```

## Security Hardening

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: orchestrator-network-policy
spec:
  podSelector:
    matchLabels:
      app: godmode-orchestrator
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8000
```

### Pod Security

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000
  capabilities:
    drop:
    - ALL
```

### Resource Quotas

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: orchestrator-quota
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build image
        run: docker build -t godmode-quant-orchestrator:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          docker push registry.example.com/godmode-quant-orchestrator:${{ github.sha }}
      
      - name: Deploy to Kubernetes
        run: |
          kubectl set image deployment/godmode-orchestrator \
            orchestrator=registry.example.com/godmode-quant-orchestrator:${{ github.sha }}
```

## Maintenance

### Update Procedure

1. Create backup
2. Deploy new version to staging
3. Run integration tests
4. Deploy to production with rolling update
5. Monitor for errors
6. Verify dashboard shows healthy status

### Scaling

```bash
# Scale up
kubectl scale deployment godmode-orchestrator --replicas=5 -n trading-orchestrator

# Scale down
kubectl scale deployment godmode-orchestrator --replicas=2 -n trading-orchestrator
```

## Support

For deployment issues, check:
- [API.md](API.md) - API documentation
- [MONITORING.md](MONITORING.md) - Monitoring setup
- [SECURITY.md](SECURITY.md) - Security configuration
