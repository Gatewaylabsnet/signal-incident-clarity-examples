# Scenario: API Gateway 503 After Release

## Situation

Checkout traffic starts returning intermittent `503` responses shortly after a release. The team needs to decide whether to inspect the gateway, the application, or recent deployment changes first.

## Signal workflow

### 1. Source

Start with API gateway logs because user-facing failures are visible there and the spike is correlated with upstream timeout messages.

### 2. Query

```text
status:503 AND service:payments-api AND route:/checkout/*
```

### 3. Recent change

Azure DevOps release `payments-api #1842` completed 9 minutes before the 503 spike. The release changed the upstream timeout from `30s` to `10s` and deployed a new health probe path.

### 4. Handoff

Signal should hand off a short evidence pack:

- 503 spike started at `09:12 UTC`.
- `payments-api #1842` completed at `09:03 UTC`.
- Gateway logs show upstream timeout rather than auth failure.
- ConfigDiff should compare current timeout/probe values with the known-good baseline.

## Example files

- `data/logs/api-gateway-503.jsonl`
- `data/changes/azure-devops-release.json`
- `data/config/payment-api-drift.yaml`
- `data/evidence-pack/payment-api-503-summary.md`
