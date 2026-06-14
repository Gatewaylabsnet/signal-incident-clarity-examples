# Scenario: Elastic/OpenSearch Pressure

## Situation

Search and checkout pages become slow during a traffic burst. Application errors mention timeouts, but the operator needs to know whether the first source should be app logs, search cluster health, or recent infra changes.

## Signal workflow

### 1. Source

Start with Elastic/OpenSearch metrics and slow query logs because latency rises before application retries begin.

### 2. Query

```text
index:checkout-* AND took_ms:>1000 AND operation:search
```

### 3. Recent change

A Kubernetes rollout raised checkout worker concurrency from `20` to `60`. Search shard pressure increased 5 minutes later.

### 4. Handoff

- Search latency crossed `p95 > 1200ms`.
- Retry storms began after worker concurrency increased.
- No auth or gateway policy change is visible in the same window.
- Suggested next action: reduce worker concurrency or add a temporary query throttle.
