# Production Deployment Guide

This guide covers deploying SpiderFoot in a **production environment**. It consolidates security hardening, scaling, backup, monitoring, and operational best practices into a single reference.

> **Prerequisites**: Familiarity with the [Docker Deployment Guide](docker_deployment.md) and [Architecture](ARCHITECTURE.md).

---

## Table of Contents

- [Planning](#planning)
- [Hardware Requirements](#hardware-requirements)
- [Option 1 — Docker Compose](#option-1--docker-compose)
- [Option 2 — Kubernetes (Helm)](#option-2--kubernetes-helm)
- [Environment Configuration](#environment-configuration)
- [Security Hardening](#security-hardening)
- [TLS / HTTPS](#tls--https)
- [Backups](#backups)
- [Monitoring & Observability](#monitoring--observability)
- [Scaling](#scaling)
- [Maintenance & Updates](#maintenance--updates)
- [Production Checklist](#production-checklist)

---

## Planning

Before deploying, decide which **profiles** your production instance needs:

| Profile | When to Enable |
|---------|---------------|
| *(core)* | Always — PostgreSQL, Redis, API, Celery worker, Frontend |
| `proxy` | **Recommended** — Traefik reverse proxy with TLS termination |
| `storage` | If you need object storage (MinIO), vector search (Qdrant), or document parsing (Tika) |
| `monitor` | **Recommended** — Observability stack (Grafana, Prometheus, Loki, Jaeger) |
| `scan` | If you use active scanning tools (nmap, nuclei, httpx, …) |
| `ai` | If you use AI agents and LLM analysis |
| `scheduler` | If you need periodic tasks (Celery Beat) or Celery monitoring (Flower) |
| `sso` | If you need OIDC / SAML single sign-on (Keycloak) |

A typical production deployment enables **core + proxy + storage + monitor + scheduler** at minimum.

---

## Hardware Requirements

### Docker Compose (Single Host)

| Deployment | CPU | RAM | Disk |
|------------|-----|-----|------|
| Core only (5 services) | 4 cores | 8 GB | 40 GB SSD |
| Full stack (23 services) | 8+ cores | 16+ GB | 100+ GB SSD |

### Kubernetes

Refer to `helm/spiderfoot/values-production.yaml` for per-pod resource requests and limits. A production cluster should have at least 3 nodes with the following total capacity:

| Component | Replicas | CPU Request | Memory Request |
|-----------|----------|-------------|----------------|
| WebUI | 2 | 200m each | 512Mi each |
| API | 3 | 500m each | 512Mi each |
| Scanner | 3 | 500m each | 1Gi each |
| Celery workers | 4 | 500m each | 1Gi each |
| PostgreSQL | 1 | 500m | 1Gi |
| Redis | 1 | 250m | 512Mi |

---

## Option 1 — Docker Compose

### 1. Clone and Configure

```bash
git clone https://github.com/poppopjmp/spiderfoot.git
cd spiderfoot
cp .env.example .env
```

Edit `.env` and **change every value marked with `⚠️ Change this!`** — see [Environment Configuration](#environment-configuration) below.

### 2. Start Services

```bash
# Recommended production profiles
docker compose -f docker-compose.yml \
  --profile proxy \
  --profile storage \
  --profile monitor \
  --profile scheduler \
  up -d --build

# Or start everything (except SSO)
docker compose -f docker-compose.yml --profile full up -d --build
```

### 3. Verify Health

```bash
# All services should show "healthy"
docker compose -f docker-compose.yml ps

# API health endpoint
curl -k https://localhost/api/health
```

### 4. Access Points (with `proxy` profile)

| URL | Service |
|-----|---------|
| `https://<YOUR_DOMAIN>` | React SPA |
| `https://<YOUR_DOMAIN>/api/docs` | Swagger / OpenAPI |
| `https://<YOUR_DOMAIN>/api/graphql` | GraphiQL IDE |
| `https://<YOUR_DOMAIN>/grafana/` | Grafana Dashboards |
| `https://<YOUR_DOMAIN>/flower/` | Celery Flower Monitoring |
| `https://<YOUR_DOMAIN>/minio/` | MinIO Console |

---

## Option 2 — Kubernetes (Helm)

### 1. Install with Production Values

```bash
helm install spiderfoot ./helm/spiderfoot \
  -f helm/spiderfoot/values-production.yaml \
  --set postgresql.auth.password=<SECURE_DB_PASSWORD> \
  --set redis.auth.password=<SECURE_REDIS_PASSWORD> \
  --set config.jwtSecret=<JWT_SECRET> \
  -n spiderfoot --create-namespace
```

### 2. Configure Ingress

Edit `values-production.yaml` to set your domain and TLS:

```yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: spiderfoot.example.com
      paths:
        - path: /
          pathType: Prefix
          service: webui
        - path: /api
          pathType: Prefix
          service: api
  tls:
    - secretName: spiderfoot-tls
      hosts:
        - spiderfoot.example.com
```

### 3. Key Production Features

The `values-production.yaml` overlay enables:

- **Multi-replica deployments** for API, WebUI, Scanner, and Celery workers
- **Horizontal Pod Autoscaling** (HPA) at 70% CPU / 80% memory
- **Persistent storage** (50Gi PostgreSQL, 10Gi Redis)
- **Pod Disruption Budgets** (`minAvailable: 1`)
- **Pod anti-affinity** to spread replicas across nodes
- **Network Policies** for traffic isolation
- **PrometheusServiceMonitor** for metrics scraping
- **Automated backups** on a daily schedule (14-day retention)

---

## Environment Configuration

Copy `.env.example` to `.env` and update the following **critical** settings:

### Secrets (Must Change)

| Variable | Description |
|----------|-------------|
| `POSTGRES_PASSWORD` | PostgreSQL database password |
| `SF_JWT_SECRET` | JWT signing secret — use a long random string (`openssl rand -hex 32`) |
| `SF_ADMIN_PASSWORD` | Admin account password |
| `MINIO_ROOT_PASSWORD` | MinIO root password (if using `storage` profile) |
| `LITELLM_MASTER_KEY` | LiteLLM API key (if using `ai` profile) |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana admin password (if using `monitor` profile) |
| `FLOWER_BASIC_AUTH` | Flower authentication (if using `scheduler` profile) |
| `KC_ADMIN_PASSWORD` | Keycloak admin password (if using `sso` profile) |

### Generate Strong Secrets

```bash
# Generate a random 32-byte hex secret
openssl rand -hex 32

# Generate a random password
openssl rand -base64 24
```

### Recommended Production Values

```bash
# Authentication
SF_AUTH_REQUIRED=true
SF_RBAC_ENFORCE=true
SF_MAX_LOGIN_ATTEMPTS=5
SF_JWT_EXPIRY_HOURS=8          # Shorter than default for production

# Logging
SF_LOG_LEVEL=WARNING           # Reduce log noise in production

# External URL (must match your public domain)
SF_EXTERNAL_URL=https://spiderfoot.example.com

# Uncomment profile-specific variables for each profile you enable
```

---

## Security Hardening

### Container Security

The Docker Compose stack already includes these security measures:

- **Read-only filesystems** — containers use `read_only: true` with `tmpfs` mounts
- **Dropped capabilities** — `cap_drop: [ALL]`
- **No new privileges** — `security_opt: [no-new-privileges:true]`
- **Non-root users** where possible
- **Network isolation** — two networks (`sf-frontend`, `sf-backend`)
- **Docker socket proxy** — Traefik accesses Docker API via a restricted proxy

### Application Security

Configure these features in your `.env` or `spiderfoot.conf`:

```python
security_config = {
    'security.csrf.enabled': True,
    'security.csrf.secret_key': '<STRONG_SECRET>',
    'security.rate_limiting.enabled': True,
    'security.rate_limiting.api_requests_per_minute': 60,
    'security.input_validation.enabled': True,
    'security.session_security.enabled': True,
    'security.api_security.enabled': True,
    'security.logging.enabled': True,
}
```

### Firewall Rules

Restrict external access to only the necessary ports:

| Port | Service | Access |
|------|---------|--------|
| 443 | Traefik (HTTPS) | Public |
| 80 | Traefik (HTTP → redirect) | Public |
| 5432 | PostgreSQL | **Block** from external access |
| 6379 | Redis | **Block** from external access |
| 9000 | MinIO | **Block** from external access |
| 6333 | Qdrant | **Block** from external access |

### Security Validation

Run the built-in security validator after deployment:

```bash
docker exec sf-api python security_validator.py /app
```

For detailed information, see the [Security Guide](security.md).

---

## TLS / HTTPS

### Docker Compose (Traefik)

TLS is handled by Traefik when the `proxy` profile is enabled:

```bash
# Generate a self-signed certificate for testing
./generate-certificate

# For production, place your certificate files or configure
# Traefik's ACME (Let's Encrypt) resolver in docker/compose/proxy.yml
docker compose -f docker-compose.yml --profile proxy up -d
```

For a real domain, update `SF_EXTERNAL_URL` in `.env` to match your public URL.

### Kubernetes

TLS is managed via Ingress with `cert-manager`:

```yaml
# In values-production.yaml
ingress:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  tls:
    - secretName: spiderfoot-tls
      hosts:
        - spiderfoot.example.com
```

---

## Backups

### PostgreSQL Backups (Docker Compose)

The `sf-pg-backup` sidecar (part of the `storage` profile) runs `pg_dump` on a cron schedule and uploads to the `sf-pg-backups` MinIO bucket:

```bash
# List existing backups
curl https://localhost/api/storage/buckets/sf-pg-backups

# Trigger a manual backup
docker exec sf-pg-backup /scripts/pg_backup_minio.sh
```

### PostgreSQL Backups (Kubernetes)

The Helm chart includes a backup CronJob when `backup.enabled: true`:

```yaml
backup:
  enabled: true
  schedule: "0 2 * * *"    # Daily at 2 AM
  retainCount: 14           # Keep 14 days
  storageSize: 100Gi
```

### Volume Backups

For full disaster recovery, also back up Docker volumes:

```bash
# Backup PostgreSQL data volume
docker run --rm \
  -v spiderfoot_postgres-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/postgres-data-$(date +%Y%m%d).tar.gz -C /data .

# Backup MinIO data volume
docker run --rm \
  -v spiderfoot_minio-data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/minio-data-$(date +%Y%m%d).tar.gz -C /data .
```

---

## Monitoring & Observability

Enable the `monitor` profile to deploy the full observability stack:

```bash
docker compose -f docker-compose.yml --profile monitor up -d
```

### Stack Components

| Service | URL | Purpose |
|---------|-----|---------|
| **Grafana** | `https://<DOMAIN>/grafana/` | Dashboards and alerting |
| **Prometheus** | Internal (port 9090) | Metrics collection |
| **Loki** | Internal (port 3100) | Log aggregation |
| **Jaeger** | Internal (port 16686) | Distributed tracing |
| **Vector.dev** | Internal (port 8686) | Telemetry pipeline |

### Key Metrics to Monitor

- API response times and error rates (Prometheus → Grafana)
- Celery task queue depth and worker utilization (Flower)
- PostgreSQL connection count and query performance
- Redis memory usage and eviction rates
- Container resource usage (CPU, memory, disk)
- Scan completion rates and duration

### Alerting

Configure Grafana alerts for:

- API error rate > 5%
- Celery queue depth growing for > 5 minutes
- PostgreSQL connection pool exhaustion
- Disk usage > 80%
- Container restarts

---

## Scaling

### Docker Compose

Scale stateless services horizontally:

```bash
# Scale API servers
docker compose -f docker-compose.yml up -d --scale sf-api=3

# Scale Celery workers
docker compose -f docker-compose.yml up -d --scale sf-celery-worker=4

# Scale active scan workers (requires scan profile)
docker compose -f docker-compose.yml --profile scan up -d --scale celery-worker-active=3
```

### Kubernetes

The `values-production.yaml` enables **Horizontal Pod Autoscaling**:

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80
```

Manually scale if needed:

```bash
kubectl scale deployment spiderfoot-api --replicas=5 -n spiderfoot
```

### Performance Tuning

| Setting | Default | Production Recommendation |
|---------|---------|---------------------------|
| `SF_API_WORKERS` | 4 | Match CPU core count |
| `CELERY_WORKER_CONCURRENCY` | 4 | 2× CPU cores for I/O-bound tasks |
| `SF_SCANNER_MAX_SCANS` | 3 | Adjust based on available resources |
| `SF_WORKER_MAX` | 8 | Increase for faster individual scans |

---

## Maintenance & Updates

### Updating SpiderFoot

```bash
# Docker Compose
cd spiderfoot
git pull origin main
docker compose -f docker-compose.yml --profile full down
docker compose -f docker-compose.yml --profile full up --build -d

# Kubernetes
helm upgrade spiderfoot ./helm/spiderfoot \
  -f helm/spiderfoot/values-production.yaml \
  -n spiderfoot
```

### Database Migrations

Database migrations run automatically on API startup. After an update, verify:

```bash
docker logs sf-api | grep -i migration
```

### Log Rotation

Container logs are managed by Docker's logging driver. Configure log rotation in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "5"
  }
}
```

---

## Production Checklist

Use this checklist before going live:

### Secrets & Authentication

- [ ] Changed all default passwords in `.env` (`POSTGRES_PASSWORD`, `SF_ADMIN_PASSWORD`, etc.)
- [ ] Generated strong `SF_JWT_SECRET` (at least 32 bytes, e.g. `openssl rand -hex 32`)
- [ ] Enabled `SF_AUTH_REQUIRED=true` and `SF_RBAC_ENFORCE=true`
- [ ] Set `SF_MAX_LOGIN_ATTEMPTS` to prevent brute-force attacks
- [ ] Configured API key (`SF_API_KEY`) if exposing the API externally

### Network & TLS

- [ ] Enabled the `proxy` profile with Traefik for TLS termination
- [ ] Installed a valid TLS certificate (not self-signed)
- [ ] Set `SF_EXTERNAL_URL` to your public domain
- [ ] Blocked external access to internal ports (5432, 6379, 9000, 6333)
- [ ] Configured firewall rules

### Security

- [ ] Enabled CSRF protection with a strong secret key
- [ ] Enabled rate limiting
- [ ] Enabled security logging
- [ ] Ran `security_validator.py` and resolved all findings
- [ ] Verified container security (read-only FS, no-new-privileges, dropped caps)

### Data & Backups

- [ ] Configured PostgreSQL backup schedule (via `sf-pg-backup` or Helm backup CronJob)
- [ ] Tested backup restoration procedure
- [ ] Verified persistent volumes are on reliable storage (SSD recommended)

### Monitoring

- [ ] Enabled the `monitor` profile or external monitoring
- [ ] Configured Grafana dashboards and alerts
- [ ] Set `SF_LOG_LEVEL=WARNING` to reduce log noise
- [ ] Configured Docker log rotation

### Scaling & Performance

- [ ] Set `SF_API_WORKERS` to match available CPU cores
- [ ] Tuned `CELERY_WORKER_CONCURRENCY` for your workload
- [ ] Configured resource limits in `.env` or `values-production.yaml`
- [ ] Tested horizontal scaling of API and worker services

---

## Further Reading

- [Docker Deployment Guide](docker_deployment.md) — Profile-based Docker Compose setup
- [Architecture](ARCHITECTURE.md) — 23-container microservices topology
- [Security Guide](security.md) — Full security architecture reference
- [Configuration](configuration.md) — API keys and environment variables
- [Troubleshooting](troubleshooting.md) — Common issues and solutions
- [Helm Chart](../helm/spiderfoot/README.md) — Kubernetes deployment reference
