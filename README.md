# Signal Incident Clarity Examples

Synthetic examples for showing how GatewayLabs Signal helps DevOps, SRE, and platform teams explain production incidents faster.

Signal is focused on the first 15 minutes of incident triage:

- Which source should we inspect first?
- Which query should we start with?
- What changed recently?
- What evidence can we safely hand off?

These examples are intentionally small and safe to share. They do not contain customer data, product secrets, real logs, credentials, or private infrastructure details.

## What is included

- `scenarios/`: guided incident walkthroughs.
- `data/logs/`: synthetic log snippets.
- `data/changes/`: synthetic deploy, Terraform, and Kubernetes change events.
- `data/config/`: synthetic config drift examples.
- `data/evidence-pack/`: example handoff summaries.

## Example paths

1. API gateway 503 after release
2. Elastic/OpenSearch pressure during checkout traffic
3. Azure DevOps deployment regression

Each scenario follows the same operator-friendly pattern:

1. Source
2. Query
3. Recent change
4. Handoff

## GatewayLabs links

- Website: https://gatewaylabs.net
- Signal: https://gatewaylabs.net/signal
- Guided demo: https://gatewaylabs.net/demo
- LinkedIn: https://www.linkedin.com/company/gatewaylabsnet/

## Safety note

Use this repository as a public demo companion only. Keep real production logs, credentials, customer names, internal URLs, and raw incident exports inside your private workspace.
