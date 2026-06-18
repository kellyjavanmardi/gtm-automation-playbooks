# 01 — Inbound Lead Enrichment

## The problem

Inbound leads from demo requests and content downloads arrive in HubSpot with minimal data — usually just a name, email, and company name. Reps waste time manually researching each lead before they can prioritize or personalize outreach. By the time they do, response time has suffered.

## The solution

A webhook-triggered n8n workflow that fires the moment a new contact is created in HubSpot, enriches it via Clay, scores it against ICP criteria, writes the enriched data back to HubSpot custom properties, and notifies the right rep in Slack — all within 30 seconds of form submission.

## Workflow overview

```
HubSpot (new contact) 
  → Clay enrichment API
  → ICP score calculation
  → HubSpot contact update (firmographics + score)
  → IF score ≥ threshold
      → Slack alert to rep
      → HubSpot task created
  → ELSE
      → HubSpot lifecycle stage set to "Nurture"
```

## What gets enriched

| Field | Source |
|-------|--------|
| Company size (headcount) | Clay / LinkedIn |
| Industry | Clay / Clearbit |
| Funding stage | Clay / Crunchbase |
| Tech stack | Clay / BuiltWith |
| LinkedIn URL | Clay |
| HQ location | Clay |

## ICP scoring logic

Scores are written to a custom HubSpot property `icp_score` (0–100).

| Criteria | Points |
|----------|--------|
| Headcount 50–500 | +25 |
| Target industry match | +25 |
| Series A–C funded | +20 |
| US / Canada HQ | +15 |
| Tech stack match (target tools) | +15 |

Leads scoring 70+ trigger the Slack alert and task creation. Leads below 70 are moved to a nurture sequence.

## Setup

1. Import `workflow.json` into n8n
2. Configure credentials: HubSpot API, Clay API, Slack Bot Token
3. Create the following custom properties in HubSpot:
   - `icp_score` (number)
   - `enriched_headcount` (number)
   - `enriched_industry` (single-line text)
   - `enriched_funding_stage` (single-line text)
   - `enrichment_source` (single-line text)
4. Set your ICP score threshold in the IF node (default: 70)
5. Update the Slack channel ID in the Slack node
