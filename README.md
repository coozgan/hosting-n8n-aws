# 🚀 Self-Hosted n8n with Queue Workers

> **Production-grade n8n automation platform with distributed workers, Redis queuing, and reverse proxy**

Deploy a complete, scalable workflow automation system with n8n, Redis queue management, PostgreSQL persistence, and Caddy reverse proxy. This setup handles complex workflows through background workers while keeping your UI responsive and secure behind SSL/TLS encryption.

<div align="center">

[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://docker.com) [![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-DC382D?logo=n8n)](https://n8n.io) [![Redis](https://img.shields.io/badge/Redis-Job_Queue-FF6D5A?logo=redis)](https://redis.io) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)](https://postgresql.org) [![Caddy](https://img.shields.io/badge/Caddy-Reverse_Proxy-1f88d6)](https://caddyserver.com)

</div>

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                       INTERNET / USERS                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                    ┌──────▼──────┐
                    │ CADDY       │
                    │ Reverse     │
                    │ Proxy +     │
                    │ SSL/TLS     │
                    │ localhost:  │
                    │ 80, 443     │
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │                         │
        ┌─────▼──────┐          ┌──────▼─────┐
        │ N8N Main   │          │ N8N Worker │
        │ Instance   │          │ Process    │
        │ :5678      │          │            │
        │            │          │ (scales    │
        │ • UI       │          │  to multi) │
        │ • API      │          │            │
        │ • Triggers │          │ Executes   │
        │            │          │ jobs from  │
        └──────┬─────┘          └──────┬─────┘
               │                       │
        ┌──────▼───────────────────────▼──────┐
        │         REDIS QUEUE                 │
        │  • Job Distribution                 │
        │  • Retry Handling                   │
        │  • Execution Tracking               │
        └──────┬──────────────────────────────┘
               │
        ┌──────▼──────────────────┐
        │   POSTGRESQL DATABASE   │
        │  • Workflow Storage     │
        │  • Execution History    │
        │  • Credentials & Data   │
        └───────────────────────┘
```

## ✨ Key Features

### **Distributed Execution Architecture**
- **Main n8n Instance** - Manages UI, API, and workflow triggers; remains responsive under load
- **Worker Processes** - Execute workflows in background; scale horizontally as needed
- **Redis Queue** - Distributes jobs reliably with automatic retry logic
- **PostgreSQL Database** - Persistent storage for workflows, credentials, and execution data

### **Production-Grade Security & Networking**
- **Caddy Reverse Proxy** - Automatic SSL/TLS with Let's Encrypt support
- **WebSocket Support** - Full compatibility with n8n's real-time features
- **Security Headers** - HSTS, XSS protection, and clickjacking prevention built-in
- **Service Health Checks** - All containers monitored with auto-recovery

### **Quick Deployment**
- **Single Docker Compose** - Entire stack spins up with one command
- **Pre-Configured** - All services connected and ready to use
- **Persistent Storage** - Workflows and data survive container restarts

## 🚀 Quick Start

### **Clone and Configure**
```bash
# Get the repository
git clone https://github.com/brunosergi/self-hosted-n8n-template.git
cd self-hosted-n8n-template

# Create your environment configuration
cp .env.example .env

# Edit .env with your settings
nano .env  # or use your preferred editor
```

### **Launch the Complete Stack**
```bash
# Start all services (n8n, workers, Redis, PostgreSQL, and Caddy)
docker compose up -d

# Verify everything is running
docker compose ps

# Watch the logs (optional)
docker compose logs -f
```

### **Access Your Platform**
- **n8n Interface**: Open your configured domain (https://yourdomain.com) or http://localhost if using local deployment
- **Direct Access**: http://localhost:5678 (without Caddy proxy)
- **Redis CLI**: `docker exec -it redis redis-cli`

## ⚙️ Configuration Guide

### **Required Settings** (in `.env`)
```bash
# SECURITY - Do not use defaults in production!
N8N_ENCRYPTION_KEY=your-very-long-random-encryption-key-here
POSTGRES_PASSWORD=your-very-long-random-postgres-password

# DOMAIN CONFIGURATION
DOMAIN=yourdomain.com              # Your domain name (leave as 'localhost' for local testing)
CADDY_EMAIL=your-email@domain.com  # Email for Let's Encrypt notifications

# OPTIONAL
N8N_PORT=5678                      # n8n UI port (internal)
GENERIC_TIMEZONE=Asia/Singapore    # Your timezone for correct timestamps
```

### **Understanding the Environment Variables**

| Variable | Purpose | Example |
|----------|---------|---------|
| `N8N_ENCRYPTION_KEY` | Encrypts sensitive workflow data and credentials | Generate with: `openssl rand -base64 32` |
| `POSTGRES_PASSWORD` | Database authentication | Strong random password recommended |
| `DOMAIN` | Your public domain for Caddy reverse proxy | `n8n.example.com` or `localhost` |
| `CADDY_EMAIL` | Let's Encrypt certificate notifications | `admin@example.com` |
| `GENERIC_TIMEZONE` | Timezone for workflow schedules | `Europe/Berlin`, `Asia/Singapore`, etc. |

## 🔌 Docker Setup Details

This configuration includes several enhancements for production deployment:

### **Reverse Proxy Layer (Caddy)**
- Automatically obtains and renews SSL/TLS certificates via Let's Encrypt
- Proxies requests to n8n with proper header handling
- Supports WebSocket connections for real-time n8n features
- Enforces security headers: HSTS, X-Frame-Options, X-Content-Type-Options
- Compresses responses with gzip/zstd for faster delivery
- Listens on: 80 (HTTP), 443 (HTTPS), 443/UDP (HTTP/3)

### **n8n Main Instance Configuration**
- `N8N_RUNNERS_ENABLED=true` - Enables runner execution mode for better performance
- `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS=true` - Sends manual runs to worker queue
- `WEBHOOK_URL=https://${DOMAIN}/` - External webhook integration support
- `EXECUTIONS_MODE=queue` - All executions routed through Redis queue
- Auto-prunes execution data older than 7 days (max 10,000 retained)

### **Redis Queue Management**
- Persistence enabled (`--appendonly yes`) to survive container restarts
- Memory limited to 512MB with LRU eviction for stability
- Health checks monitor queue connectivity
- Automatic retry mechanism for failed jobs
- Queue tracking: `QUEUE_BULL_REDIS_DB=2`

### **Worker Processes**
- Identical configuration to main instance for consistency
- Connects to same PostgreSQL and Redis
- Scales horizontally - add more workers as demand increases
- Automatic health monitoring and recovery
- Inherits all database and queue settings from environment

## 📈 Scaling Your Deployment

### **Horizontal Worker Scaling**
As your workflow load increases, add more worker instances by extending `docker-compose.yml`:

```yaml
# Add to the 'services:' section in docker-compose.yml
n8n-worker-2:
  container_name: n8n-worker-2
  image: n8nio/n8n:latest
  user: "1000:1000"
  restart: unless-stopped
  command: worker
  environment:
    - GENERIC_TIMEZONE=${GENERIC_TIMEZONE:-Europe/Berlin}
    - N8N_ENCRYPTION_KEY=${N8N_ENCRYPTION_KEY}
    - N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=false
    - DB_TYPE=postgresdb
    - DB_POSTGRESDB_HOST=postgres
    - DB_POSTGRESDB_PORT=5432
    - DB_POSTGRESDB_USER=postgres
    - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
    - DB_POSTGRESDB_DATABASE=postgres
    - DB_POSTGRESDB_SCHEMA=n8n_data
    - DATABASE_URL=postgresql://postgres:${POSTGRES_PASSWORD}@postgres:5432/postgres?schema=n8n_data
    - EXECUTIONS_MODE=queue
    - QUEUE_BULL_REDIS_HOST=redis
    - QUEUE_BULL_REDIS_PORT=6379
    - QUEUE_BULL_REDIS_DB=2
    - QUEUE_HEALTH_CHECK_ACTIVE=true
  volumes:
    - n8n-data:/home/node/.n8n
  networks: [app-network]
  depends_on:
    postgres: { condition: service_healthy }
    redis: { condition: service_healthy }
    n8n: { condition: service_healthy }
  healthcheck:
    test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:5678/healthz"]
    interval: 30s
    timeout: 10s
    start_period: 30s
    retries: 3
```

**Apply the changes:**
```bash
docker compose up -d
```

All worker instances automatically pull from the same Redis queue - no additional configuration needed!

### **Monitoring Queue Status**
```bash
# Check pending job count
docker exec -it redis redis-cli LLEN bull:queue:default

# Monitor all services
docker compose ps

# View worker logs
docker logs n8n-worker
docker logs n8n-worker-2  # if you added more workers

# Stream live logs from all services
docker compose logs -f --tail=50
```

## 🔍 How the Queue System Works

1. **Trigger Reception** - Main n8n instance receives webhook, scheduled, or manual triggers
2. **Job Creation** - Workflow execution is packaged as a job and queued in Redis
3. **Worker Distribution** - Available workers pull jobs from the queue
4. **Parallel Execution** - Multiple workers process jobs simultaneously
5. **Result Storage** - Execution results stored in PostgreSQL
6. **Automatic Retry** - Failed jobs retry automatically with exponential backoff

This architecture keeps your UI responsive even during heavy processing loads.

## 🛠️ Common Management Tasks

### **Restart Services**
```bash
# Restart everything
docker compose restart

# Restart specific service
docker compose restart n8n
docker compose restart redis
docker compose restart postgres
```

### **View Logs**
```bash
# Follow all logs
docker compose logs -f

# Specific service logs
docker compose logs -f n8n
docker compose logs -f n8n-worker
docker compose logs -f redis
docker compose logs -f postgres
docker compose logs -f caddy
```

### **Stop and Clean Up**
```bash
# Stop all services (keeps data)
docker compose down

# Stop and remove all data (clean slate)
docker compose down -v --remove-orphans
```

### **Backup and Restore**

**Backup PostgreSQL:**
```bash
docker exec postgres pg_dump -U postgres postgres > backup.sql
```

**Backup n8n data volume:**
```bash
docker run --rm -v n8n-data:/data -v "$(pwd)":/backup \
  alpine tar czf /backup/n8n-data.tar.gz -C /data .
```

**Restore PostgreSQL:**
```bash
docker exec -i postgres psql -U postgres < backup.sql
```

## 🐛 Troubleshooting

### **Workers Not Processing Jobs**
- Check logs: `docker logs n8n-worker`
- Verify encryption keys match between main and workers (in `.env`)
- Ensure worker can reach Redis: `docker exec -it redis redis-cli ping`

### **Queue Backing Up**
- Add more worker instances (see Scaling section)
- Check worker logs for failed executions
- Monitor Redis memory: `docker exec -it redis redis-cli INFO memory`

### **Caddy Certificate Issues**
- Verify domain is publicly accessible
- Check Caddy logs: `docker logs caddy`
- For local testing, DOMAIN=localhost uses HTTP only

### **Database Connection Errors**
- Verify POSTGRES_PASSWORD is set correctly in `.env`
- Check PostgreSQL is healthy: `docker compose ps postgres`
- Review logs: `docker logs postgres`

### **n8n UI Not Loading**
- Clear browser cache and reload
- Check n8n health: `curl http://localhost:5678/healthz`
- Review n8n logs: `docker logs n8n`

## 📝 Environment Variable Reference

```bash
# ===== SECURITY =====
N8N_ENCRYPTION_KEY          # Encryption for sensitive data (required)
POSTGRES_PASSWORD           # Database password (required)

# ===== DOMAIN & SSL =====
DOMAIN                      # Domain name for Caddy (localhost for local)
CADDY_EMAIL                 # Email for Let's Encrypt cert notifications

# ===== TIMEZONE & PORTS =====
GENERIC_TIMEZONE            # Timezone for workflow schedules
N8N_PORT                    # n8n UI port (default: 5678)

# ===== DATABASE =====
POSTGRES_DB                 # Database name (default: postgres)
```

## 🎯 Key Performance Tips

1. **Right-size Workers** - Monitor CPU/memory to determine optimal worker count
2. **Queue Monitoring** - Regularly check Redis queue depth and worker utilization
3. **Data Retention** - Adjust auto-pruning settings based on audit requirements
4. **Resource Limits** - Set memory limits in docker-compose for stability
5. **Logging** - Keep detailed logs but implement log rotation to prevent disk issues

---

<div align="center">

**Ready to automate at scale?** 🚀

*Deploy complex workflows with confidence using distributed execution* ⚡

</div># hosting-n8n-aws
