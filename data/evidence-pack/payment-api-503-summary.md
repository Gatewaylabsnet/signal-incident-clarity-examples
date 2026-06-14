# Evidence Pack: Payments API 503 Spike

## Summary

Checkout requests started returning intermittent `503` responses at `2026-06-15T09:12Z`.

## Suggested source

API gateway logs first, then Azure DevOps release metadata.

## Suggested query

```text
status:503 AND service:payments-api AND route:/checkout/*
```

## Recent change

Azure DevOps deployment `ado-2026.06.15.1842` completed at `2026-06-15T09:03:11Z`.

Relevant differences:

- `PAYMENTS_UPSTREAM_TIMEOUT_SECONDS`: `30` -> `10`
- `readinessPath`: `/health/ready` -> `/readyz`

## Handoff

The failure pattern looks like an upstream timeout after a release, not an authentication or customer-specific failure. Compare production config against the known-good baseline and consider reverting the timeout/probe change first.
