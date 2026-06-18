# 04 — Intent Signal → Sequence Trigger

## The problem

Reps can't monitor every lead for buying signals manually. By the time a high-intent action (pricing page visit, G2 review, job posting for a relevant role) is flagged, the moment has passed. Signal-based outreach only works if it's fast and automatic.

## The solution

An n8n workflow that listens for buying signals from multiple sources, evaluates signal strength, and either triggers a HubSpot sequence or fires a Slack alert to the rep — within minutes of the signal firing.

## Signal sources

| Signal | Source | Weight |
|--------|--------|--------|
| Pricing page visit (3+ times in 7 days) | PostHog / Segment webhook | High |
| G2 profile visit | G2 Buyer Intent | High |
| LinkedIn ad click → landing page | LinkedIn via webhook | Medium |
| Job posting: VP Sales / RevOps / GTM | Clay / LinkedIn Jobs API | Medium |
| Funding announcement (new round) | Clay / Crunchbase | Medium |
| Competitor page visit | PostHog / Segment | Low |

## Workflow overview

```
Signal webhook fires (PostHog / G2 / LinkedIn / Clay)
  → Identify contact in HubSpot by email or domain
  → Log signal to HubSpot custom activity
  → Evaluate signal tier (High / Medium / Low)
      → High signal
          → Check if contact already in active sequence
          → If not → enroll in "High Intent" HubSpot sequence
          → Slack DM to rep with signal context
      → Medium signal
          → Add to HubSpot list "Medium Intent — Monitor"
          → Slack channel post (not DM)
      → Low signal
          → Log only, no action
```

## Signal response playbook

### High intent response (rep action within 2 hours)
- Review contact's HubSpot timeline for prior touches
- Personalize first sequence step with the specific signal
- Example: *"Noticed you've been exploring our pricing a few times this week — happy to walk you through what's included at each tier."*

### Medium intent response (rep action within 24 hours)
- Monitor for signal escalation
- Add a manual note to HubSpot
- Consider sending a relevant piece of content rather than a direct sales touch

## Setup

1. Import `workflow.json` into n8n
2. Configure webhooks for each signal source:
   - PostHog: set up destination webhook in PostHog → n8n webhook URL
   - G2: configure Buyer Intent webhook in G2 admin
   - Clay: set up table webhook on company monitoring table
3. Add your HubSpot sequence IDs in the **Enroll in Sequence** node
4. Set Slack channel IDs for high vs. medium intent alerts
5. Create HubSpot custom activity type: `Intent Signal Logged`

## Notes

- De-duplicate signals: a contact should not be enrolled in a sequence more than once per 30-day window. The workflow checks for active sequence enrollment before triggering.
- All signal events are logged to the HubSpot contact timeline for rep context.
- Adjust signal weights and thresholds based on what your team finds actionable — start conservative and expand.
