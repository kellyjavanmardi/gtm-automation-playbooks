# 02 — Lead Routing

## The problem

Without structured routing logic, inbound leads get assigned manually (slow), by whoever is online (unfair), or round-robin regardless of fit (wasteful). High-value leads end up with the wrong rep, or wait hours for assignment.

## The solution

An n8n workflow that evaluates every new ICP-scored contact in HubSpot and routes them to the right rep based on territory and company segment — then notifies the rep via Slack and creates a prioritized task.

## Routing logic

```
New HubSpot contact (ICP score set)
  → Segment check (company size)
      → Enterprise (500+ employees) → AE: Enterprise team
      → Mid-Market (50–499)         → AE: Mid-Market team
      → SMB (<50)                   → SDR queue
  → Territory check (HQ location)
      → US West  → Rep A
      → US East  → Rep B
      → EMEA     → Rep C
      → APAC     → Rep D
  → HubSpot owner assignment
  → Slack DM to assigned rep
  → HubSpot task created with priority
```

## Rep assignment rules

| Segment | Headcount | Owner Field |
|---------|-----------|-------------|
| Enterprise | 500+ | `enterprise_ae_owner` |
| Mid-Market | 50–499 | `mm_ae_owner` |
| SMB | <50 | `sdr_queue_owner` |

Territory is evaluated second — within each segment, leads are routed by geography using the `enriched_hq_country` field written by the enrichment workflow.

## Setup

1. Import `workflow.json` into n8n
2. Configure HubSpot and Slack credentials
3. Update the rep assignment map in the **Route by Territory** Code node with your team's HubSpot user IDs
4. Confirm custom properties `icp_score` and `enriched_headcount` exist (created in playbook 01)
5. Activate workflow — runs on the same contact creation trigger as playbook 01
