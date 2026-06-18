# GTM Automation Playbooks

A collection of automation workflows and frameworks I've built and refined across GTM roles at high-growth SaaS companies.

These aren't theoretical — they're the actual systems I've used to operationalize lead enrichment, routing, scoring, and signal-based outreach. Each playbook includes the business problem, the workflow logic, and an importable n8n JSON where applicable.

**Core stack:** HubSpot · Clay · n8n · Slack

---

## Playbooks

| # | Playbook | Business Problem |
|---|----------|-----------------|
| 01 | [Inbound Lead Enrichment](./01-inbound-lead-enrichment/) | Leads arrive incomplete — enrich, score, and update HubSpot automatically |
| 02 | [Lead Routing](./02-lead-routing/) | Route inbound leads to the right rep based on territory and segment |
| 03 | [ICP Scoring Model](./03-icp-scoring/) | Score every contact against ICP criteria without manual review |
| 04 | [Intent Signal → Sequence Trigger](./04-intent-signal-sequencing/) | Trigger rep alerts and sequences when buying signals fire |

---

## How to use these workflows

Each folder contains a `workflow.json` that can be imported directly into n8n:

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Select the `workflow.json`
4. Add your credentials (HubSpot, Clay, Slack) in the node settings
5. Activate the workflow

All workflows use environment variables for API keys — never hardcode credentials.

---

## Stack

- **Orchestration** — [n8n](https://n8n.io) (self-hosted or cloud)
- **CRM** — HubSpot
- **Enrichment** — Clay
- **Notifications** — Slack
