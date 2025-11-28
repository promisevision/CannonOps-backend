# Redis Persistence & Recovery Guide

This document describes how the backend handles Redis persistence, failure scenarios, and recovery procedures.

## Overview

The backend uses a two-tier storage strategy:
1. **In-memory Map** - Primary storage for fast access
2. **Redis** - Optional persistent backup that survives restarts

## Persistence Behavior

### Write Operations

When a transaction is staged via `POST /:chainId/:safeAddress`:
1. Transaction is validated and stored in memory
2. **Synchronous write** to Redis (`await rdb.set()`)
3. HTTP response is sent only after Redis confirms the write
4. If Redis write fails, returns `503` with retry message

### Read Operations

When transactions are requested via `GET /:chainId/:safeAddress`:
1. Check in-memory cache first
2. If not in memory and Redis is available, load from Redis
3. Cache loaded data in memory for subsequent requests

### Graceful Shutdown

On `SIGTERM` or `SIGINT`:
1. Stop accepting new HTTP connections
2. Flush all in-memory data to Redis
3. Close Redis connection cleanly
4. Exit process

## Failure Scenarios & Recovery

### Scenario 1: Server Crash (Unexpected Termination)

**What happens:**
- In-memory data is lost
- Redis contains the last successfully persisted state

**Recovery:**
1. Restart the server with `REDIS_URL` configured
2. Data automatically loads from Redis on first access per Safe

**Data at risk:**
- Only transactions where Redis write hadn't completed before crash
- With synchronous writes, this window is minimal (milliseconds)

### Scenario 2: Redis Connection Lost

**What happens:**
- Server logs: `persistence backend connection was closed, will attempt reconnect...`
- Automatic reconnection attempts (up to 10 times, exponential backoff)
- New POST requests return `503` until Redis recovers

**Recovery:**
1. Fix Redis connectivity issue
2. Server automatically reconnects
3. No manual intervention needed

**Monitoring:**
```bash
# Check Redis connection
curl http://localhost:8080/health
# Returns {"status":"error"} if Redis is down
```

### Scenario 3: Redis Data Corruption/Loss

**What happens:**
- Server starts with empty or corrupted Redis data
- In-memory cache will be empty

**Recovery:**
1. Restore Redis from backup (if available):
   ```bash
   redis-cli --rdb /path/to/backup.rdb
   ```
2. Or users must re-submit their staged transactions

**Prevention:**
- Enable Redis persistence (AOF or RDB snapshots)
- Regular Redis backups

### Scenario 4: Server Restart (Planned)

**What happens:**
- Graceful shutdown flushes memory to Redis
- New server instance loads data from Redis

**Recovery:**
- Automatic, no intervention needed

**Best practice:**
```bash
# Always use SIGTERM for planned restarts
kill -SIGTERM <pid>
# Or with Docker/K8s, use graceful termination
docker stop <container>  # Sends SIGTERM
```

## Redis Configuration Recommendations

### Persistence Settings

Add to your `redis.conf`:
```conf
# Enable AOF persistence
appendonly yes
appendfsync everysec

# Enable RDB snapshots
save 900 1
save 300 10
save 60 10000
```

### Memory Policy

```conf
# Eviction policy (don't evict our data)
maxmemory-policy noeviction
```

### Backup Strategy

```bash
# Manual backup
redis-cli BGSAVE

# Automated backup (cron example)
0 * * * * redis-cli BGSAVE && cp /var/lib/redis/dump.rdb /backup/redis-$(date +\%Y\%m\%d-\%H).rdb
```

## Monitoring & Alerts

### Health Check Endpoint

```bash
curl http://localhost:8080/health
```

**Responses:**
- `{"status":"ok","version":"X.X.X"}` - All systems operational
- `{"status":"error"}` - Redis connection issue

### Log Messages to Monitor

| Log Message | Meaning | Action |
|-------------|---------|--------|
| `connected to persistence backend` | Redis connected | None |
| `persistence backend connection was closed` | Redis disconnected | Check Redis status |
| `Redis reconnecting in Xms...` | Attempting reconnect | Monitor for success |
| `Redis retry limit exceeded` | Reconnection failed | Manual intervention needed |
| `problem when persisting safe txdb` | Write failed | Check Redis, review error |
| `Graceful shutdown completed` | Clean shutdown | None |

## Emergency Procedures

### Force Restart Without Data Loss

```bash
# 1. Check current data in Redis
redis-cli KEYS "safe-app-backend:*"

# 2. Stop server gracefully
kill -SIGTERM $(pgrep -f "node.*index.ts")

# 3. Verify data persisted
redis-cli GET "safe-app-backend:1-0xYourSafeAddress"

# 4. Restart server
REDIS_URL=redis://localhost:6379 npm start
```

### Export All Staged Transactions

```bash
# Export all keys to JSON
redis-cli KEYS "safe-app-backend:*" | while read key; do
  echo "=== $key ==="
  redis-cli GET "$key"
done > staged_transactions_backup.json
```

### Manual Data Restoration

```bash
# Restore a specific Safe's transactions
redis-cli SET "safe-app-backend:1-0xsafeaddress" '[["digest1",{"txn":{...},"sigs":[...]}]]'
```

## Architecture Diagram

```
┌─────────────────┐     POST /1/0xSafe     ┌─────────────────┐
│                 │ ──────────────────────▶│                 │
│     Client      │                        │  Backend API    │
│                 │ ◀────────────────────  │                 │
└─────────────────┘     200 OK (after      └────────┬────────┘
                        Redis confirms)             │
                                                    │ await set()
                                                    ▼
                                           ┌─────────────────┐
                                           │                 │
                                           │     Redis       │
                                           │   (Persistent)  │
                                           │                 │
                                           └─────────────────┘

On Shutdown:
┌─────────────────┐     SIGTERM      ┌─────────────────┐
│   Orchestrator  │ ────────────────▶│  Backend API    │
│  (K8s/Docker)   │                  │                 │
└─────────────────┘                  └────────┬────────┘
                                              │ Flush all
                                              │ in-memory data
                                              ▼
                                     ┌─────────────────┐
                                     │     Redis       │
                                     └─────────────────┘
```

## FAQ

**Q: What if I don't use Redis?**
A: The server works without Redis but all data is lost on restart. Only suitable for development.

**Q: How much data can be stored?**
A: Each Safe can have up to 100 staged transactions. Redis memory depends on your configuration.

**Q: Is data encrypted?**
A: Use `rediss://` (TLS) for encrypted connections. Data at rest encryption depends on your Redis setup.

**Q: How do I migrate to a new Redis instance?**
A: Use `redis-cli --rdb` to export/import, or replicate using Redis Cluster/Sentinel.
