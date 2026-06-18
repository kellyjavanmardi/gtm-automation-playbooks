# 03 — ICP Scoring Model

## The problem

Without a defined ICP scoring model, "good lead" is a subjective call made differently by every rep. This creates inconsistent prioritization, unfair comparisons across reps' pipelines, and no feedback loop to refine who actually converts.

## The solution

A documented, point-based scoring model applied automatically to every contact via the enrichment workflow (playbook 01). Scores are written to HubSpot and used for routing, sequencing, and pipeline reporting.

## Scoring criteria

Scores are 0–100. Leads scoring 70+ are considered in-ICP and receive immediate routing and rep notification.

| Dimension | Criteria | Points |
|-----------|----------|--------|
| **Company size** | 50–200 employees | +25 |
| | 201–500 employees | +20 |
| | <50 or >500 | +0 |
| **Industry** | SaaS, FinTech, Security, Dev Tools | +25 |
| | Adjacent (MarTech, HR Tech, LegalTech) | +10 |
| | Other | +0 |
| **Funding stage** | Series A | +20 |
| | Series B | +20 |
| | Series C | +15 |
| | Seed or unfunded | +5 |
| **Geography** | US or Canada | +15 |
| | UK, DACH, ANZ | +10 |
| | Other | +0 |
| **Tech stack** | Uses Salesforce, HubSpot, Segment, or Snowflake | +15 |
| | No overlap | +0 |

## Score tiers

| Score | Tier | Action |
|-------|------|--------|
| 70–100 | High ICP | Route to rep, create task, Slack alert |
| 40–69 | Medium ICP | Enroll in nurture sequence, monitor |
| 0–39 | Low ICP | Tag as low-priority, no outreach |

## Maintaining the model

The scoring weights should be reviewed quarterly against conversion data:

1. Pull contacts created in the last 90 days from HubSpot
2. Compare `icp_score` distribution against Opportunity Created rate by tier
3. Adjust weights where high-scoring leads are not converting or low-scoring leads are winning
4. Update weights in the **Calculate ICP Score** node in playbook 01

## HubSpot properties required

| Property Name | Type | Description |
|---------------|------|-------------|
| `icp_score` | Number | Composite score 0–100 |
| `icp_tier` | Single-line text | High / Medium / Low |
| `enriched_headcount` | Number | Company headcount from Clay |
| `enriched_industry` | Single-line text | Industry from Clay |
| `enriched_funding_stage` | Single-line text | Funding stage from Clay |
| `enriched_hq_country` | Single-line text | HQ country code from Clay |
| `enrichment_source` | Single-line text | Data source (e.g. Clay) |
