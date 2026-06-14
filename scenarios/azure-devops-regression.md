# Scenario: Azure DevOps Deployment Regression

## Situation

An endpoint works in staging but fails in production after an Azure DevOps deployment. The operator needs a compact view of release metadata, config changes, and related logs.

## Signal workflow

### 1. Source

Start with Azure DevOps deployment events and production application logs.

### 2. Query

```text
service:orders-api AND level:error AND deployment_id:ado-2026.06.15.1842
```

### 3. Recent change

The deployment introduced a feature flag default and an environment variable difference between staging and production.

### 4. Handoff

- Deployment `ado-2026.06.15.1842` changed feature flag `ORDER_SPLIT_ROUTING`.
- Production value differs from staging.
- Related errors began 4 minutes after deployment.
- Suggested next action: compare environment config with ConfigDiff and roll back the flag if needed.
