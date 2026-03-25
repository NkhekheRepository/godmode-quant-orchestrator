# Security Documentation

This document details the security architecture, features, and best practices for the God Mode Quant Trading Orchestrator.

## Security Architecture Overview

The orchestrator implements a defense-in-depth security model with multiple layers:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Security Layers                                 │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            │
│   │   Network   │    │   Transport  │    │   Application│            │
│   │   Layer     │    │   Layer      │    │   Layer      │            │
│   │             │    │              │    │              │            │
│   │ - Firewall  │    │ - TLS 1.3    │    │ - AuthN/Z    │            │
│   │ - Network   │    │ - mTLS       │    │ - Input      │            │
│   │   Policies  │    │ - Cert Pin   │    │   Validation │            │
│   │ - VPN       │    │              │    │ - Rate Limit │            │
│   └──────────────┘    └──────────────┘    └──────────────┘            │
│                                                                        │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐            │
│   │    Data      │    │  Monitoring  │    │   Secrets   │            │
│   │   Layer      │    │   Layer      │    │   Layer     │            │
│   │              │    │              │    │              │            │
│   │ - Encryption │    │ - Audit Log │    │ - Secret     │            │
│   │   at Rest    │    │ - Anomaly   │    │   Manager    │            │
│   │ - Tokenization│   │   Detection │    │ - KMS        │            │
│   │ - Access     │    │ - Alerts    │    │ - Rotation   │            │
│   │   Control    │    │              │    │              │            │
│   └──────────────┘    └──────────────┘    └──────────────┘            │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

## Security Components

### 1. SecretManager

Manages secrets using environment variables with fallback to file-based secrets.

```python
from shared.security import SecretManager, get_secret_manager

# Get secret from environment
sm = get_secret_manager()
api_key = sm.get_secret('API_KEY_BINANCE')
password = sm.get_secret('DB_PASSWORD', 'default_value')
```

**Features**:
- Environment variable integration
- Caching for performance
- Default value support
- Audit logging

**Configuration**:
| Environment Variable | Description |
|---------------------|-------------|
| `DB_PASSWORD` | Database password |
| `API_KEY_BINANCE` | Binance API key |
| `API_SECRET_BINANCE` | Binance API secret |
| `JWT_SECRET_KEY` | JWT signing key |
| `ENCRYPTION_KEY` | Data encryption key |
| `REDIS_PASSWORD` | Redis password |

### 2. EncryptionManager

Fernet symmetric encryption for sensitive data at rest.

```python
from shared.security import EncryptionManager, get_encryption_manager

em = get_encryption_manager()

# Encrypt sensitive data
encrypted = em.encrypt("sensitive_data_string")

# Decrypt
decrypted = em.decrypt(encrypted)

# Encrypt dictionary
encrypted_dict = em.encrypt_dict({"api_key": "secret", "balance": 1000})
decrypted_dict = em.decrypt_dict(encrypted_dict)
```

**Features**:
- AES-128 symmetric encryption
- Base64 encoding for storage
- JSON dictionary support
- Automatic key generation fallback

**Key Generation**:
```bash
# Generate a secure encryption key
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

### 3. JWTManager

JWT token generation and validation for authentication.

```python
from shared.security import JWTManager, get_jwt_manager

jwt_mgr = get_jwt_manager()

# Create token
payload = {"sub": "user123", "role": "trader"}
token = jwt_mgr.generate_token(payload)

# Validate token
is_valid, payload = jwt_mgr.validate_token(token)
```

**Features**:
- HS256 algorithm
- Configurable expiry
- Standard claims (iat, exp)
- Service-to-service authentication

**Token Structure**:
```json
{
  "sub": "user123",
  "role": "trader",
  "iat": 1705764000,
  "exp": 1705850400
}
```

### 4. APIKeyAuth

HMAC-SHA256 signature validation for API key authentication.

```python
from shared.security import APIKeyAuth, get_api_key_auth

auth = get_api_key_auth()

# Generate signature
message = "GET|/api/portfolio|1705764000"
signature = auth.generate_signature("secret_key", message)

# Validate signature
is_valid = auth.validate_signature("secret_key", message, signature)
```

**Features**:
- HMAC-SHA256 signatures
- Constant-time comparison (prevents timing attacks)
- Easy integration with exchange APIs

### 5. SessionManager

Secure session handling with TTL.

```python
from shared.session_manager import SessionManager, create_session_manager

session_mgr = create_session_manager()

# Create session
session = session_mgr.create_session(
    user_id="user123",
    ttl=86400,  # 24 hours
    metadata={"ip": "192.168.1.1"}
)

# Validate session
is_valid = session_mgr.validate_session(session.session_id)

# Invalidate session
session_mgr.invalidate_session(session.session_id)
```

**Features**:
- Secure session ID generation
- Configurable TTL
- Metadata storage
- Session invalidation

## Security Middleware

### Rate Limiting

The API implements per-endpoint rate limiting:

```python
# Rate limit configuration
RATE_LIMITS = {
    "/api/auth/login": "10/minute",
    "/api/orders": "60/minute",
    "/api/signals": "120/minute",
    "/api/": "300/minute"  # Default
}
```

**Headers**:
| Header | Description |
|--------|-------------|
| `X-RateLimit-Limit` | Maximum requests allowed |
| `X-RateLimit-Remaining` | Requests remaining |
| `X-RateLimit-Reset` | Unix timestamp when limit resets |

### Input Sanitization

All inputs are validated using Pydantic models:

```python
from pydantic import BaseModel, validator

class OrderRequest(BaseModel):
    symbol: str
    side: str
    amount: float
    leverage: int = 10
    
    @validator('symbol')
    def validate_symbol(cls, v):
        # Only allow valid trading pairs
        if not v.endswith(('USDT', 'BUSD', 'USD')):
            raise ValueError('Invalid symbol')
        return v.upper()
    
    @validator('amount')
    def validate_amount(cls, v):
        if v <= 0:
            raise ValueError('Amount must be positive')
        return v
```

### CORS Configuration

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-dashboard.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

## Authentication Flow

```
Client Request
     │
     ▼
┌─────────────┐
│   Rate      │───► 429 Too Many Requests
│   Limiter   │
└─────────────┘
     │
     ▼
┌─────────────┐
│   Input     │───► 400 Bad Request
│   Sanitize  │
└─────────────┘
     │
     ▼
┌─────────────┐
│   Auth      │───► 401 Unauthorized
│   (JWT/API) │
└─────────────┘
     │
     ▼
┌─────────────┐
│   Session   │───► 403 Forbidden
│   Validate │
└─────────────┘
     │
     ▼
 Route Handler
```

## API Security

### JWT Authentication

```python
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

security = HTTPBearer()

async def verify_token(credentials: HTTPAuthorizationCredentials = Depends(security)):
    jwt_mgr = get_jwt_manager()
    token = credentials.credentials
    
    is_valid, payload = jwt_mgr.validate_token(token)
    if not is_valid:
        raise HTTPException(status_code=401, detail="Invalid token")
    
    return payload
```

### Protected Endpoint Example

```python
@app.get("/api/portfolio")
async def get_portfolio(payload: dict = Depends(verify_token)):
    user_id = payload.get("sub")
    # Fetch portfolio for user
    return {"user_id": user_id, "portfolio": {...}}
```

### HMAC Signature Verification

```python
@app.api_route("/api/webhook", methods=["GET", "POST"])
async def webhook(request: Request):
    # Get signature from header
    signature = request.headers.get("X-Signature")
    
    # Get request body
    body = await request.body()
    
    # Validate signature
    auth = get_api_key_auth()
    expected_signature = auth.generate_signature(
        os.getenv("WEBHOOK_SECRET"),
        body.decode()
    )
    
    if not hmac.compare_digest(signature, expected_signature):
        raise HTTPException(status_code=401, detail="Invalid signature")
    
    return {"status": "ok"}
```

## Secrets Management

### Environment-Based Secrets

All secrets should be set via environment variables:

```bash
# .env file (add to .gitignore)
JWT_SECRET_KEY=your_secure_jwt_key_min_32_chars
ENCRYPTION_KEY=your_fernet_key
DB_PASSWORD=secure_database_password
REDIS_PASSWORD=secure_redis_password
API_KEY_BINANCE=your_binance_api_key
API_SECRET_BINANCE=your_binance_secret
```

### Kubernetes Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: trading-secrets
type: Opaque
stringData:
  jwt-secret-key: your_jwt_key
  encryption-key: your_encryption_key
  postgres-password: your_db_password
  redis-password: your_redis_password
```

### Docker Secrets

```yaml
# docker-compose.yml
secrets:
  postgres_password:
    file: ./secrets/postgres_password.txt
  redis_password:
    file: ./secrets/redis_password.txt

services:
  orchestrator:
    secrets:
      - postgres_password
      - redis_password
```

## Audit Logging

### Security Audit Log

All security events are logged with correlation IDs:

```python
import logging

security_logger = logging.getLogger("security.audit")

# Log authentication attempt
security_logger.info(
    "AUTH_ATTEMPT",
    extra={
        "user_id": "user123",
        "ip_address": "192.168.1.1",
        "success": True,
        "method": "jwt"
    }
)

# Log authorization failure
security_logger.warning(
    "AUTHZ_FAILURE",
    extra={
        "user_id": "user123",
        "resource": "/api/admin",
        "reason": "insufficient_permissions"
    }
)
```

### Logged Events

| Event | Level | Description |
|-------|-------|-------------|
| AUTH_SUCCESS | INFO | Successful authentication |
| AUTH_FAILURE | WARNING | Failed authentication |
| AUTHZ_FAILURE | WARNING | Authorization failure |
| RATE_LIMIT_EXCEEDED | WARNING | Rate limit hit |
| SUSPICIOUS_REQUEST | WARNING | Potential attack detected |
| SECRET_ACCESSED | INFO | Secret accessed |
| SESSION_CREATED | INFO | New session created |
| SESSION_INVALIDATED | INFO | Session invalidated |

## Test Coverage

The security module includes comprehensive tests:

```bash
# Run security tests
pytest tests/security/ -v

# Run with coverage
pytest tests/security/ --cov=shared.security --cov-report=html
```

**Current Test Status**: 22/22 PASS

### Test Categories

1. **SecretManager Tests**
   - Secret retrieval from environment
   - Default value handling
   - Cache behavior

2. **EncryptionManager Tests**
   - Encryption/decryption roundtrip
   - Invalid key handling
   - Dictionary encryption

3. **JWTManager Tests**
   - Token generation
   - Token validation (valid/expired/invalid)
   - Expiry handling

4. **APIKeyAuth Tests**
   - Signature generation
   - Signature validation
   - Invalid signature rejection

5. **SessionManager Tests**
   - Session creation
   - Session validation
   - Session invalidation

## Best Practices

### 1. Secret Rotation

```bash
# Rotate JWT secret
export JWT_SECRET_KEY=$(openssl rand -base64 32)

# Rotate encryption key (re-encrypt data first)
export ENCRYPTION_KEY=$(python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())")
```

### 2. TLS Configuration

```python
# Production TLS configuration
uvicorn.run(
    "main:app",
    host="0.0.0.0",
    port=8000,
    ssl_keyfile="/path/to/key.pem",
    ssl_certfile="/path/to/cert.pem",
    ssl_version="TLSv1.3",
    ssl_cert_reqs="required",
)
```

### 3. Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: orchestrator-egress
spec:
  podSelector:
    matchLabels:
      app: godmode-orchestrator
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: database
    ports:
    - protocol: TCP
      port: 5432
  - to:
    - namespaceSelector:
        matchLabels:
          name: cache
    ports:
    - protocol: TCP
      port: 6379
```

### 4. Regular Security Audits

```bash
# Scan for vulnerabilities
pip audit

# Check for known CVEs
safety check

# Run static analysis
bandit -r shared/
```

### 5. Incident Response

1. **Detect**: Monitor security alerts and logs
2. **Contain**: Activate kill-switch, revoke tokens
3. **Eradicate**: Rotate all secrets, patch vulnerabilities
4. **Recover**: Restore from backup, verify integrity
5. **Post-Incident**: Review logs, update security measures

## Compliance

### Data Protection

- All sensitive data encrypted at rest
- TLS for data in transit
- Audit logs retained for 90+ days
- PII handling per GDPR guidelines

### Access Control

- Principle of least privilege
- Role-based access control (RBAC)
- Multi-factor authentication recommended
- Session timeout enforcement

## Vulnerability Reporting

If you discover a security vulnerability:

1. **Do not** create a public GitHub issue
2. Email security@godmode.trading
3. Include detailed reproduction steps
4. Expect acknowledgment within 24 hours

## Security Checklist

Before production deployment:

- [ ] All secrets configured via environment
- [ ] JWT secret is minimum 32 characters
- [ ] Encryption key generated securely
- [ ] TLS enabled for all external connections
- [ ] Rate limiting configured
- [ ] CORS restricted to known origins
- [ ] Network policies applied
- [ ] Audit logging enabled
- [ ] Security tests passing (22/22)
- [ ] Secrets rotated from defaults
- [ ] Session timeout configured
- [ ] Access logs monitored
