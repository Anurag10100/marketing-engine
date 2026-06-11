---
name: campaign-performance
description: Review how Elets marketing campaigns and events actually performed, then feed the findings back into the Brand Engine as Learnings so future content improves. The Elets equivalent of the talk's "Forecasting" skill — pulls Brevo email/WhatsApp stats and HubSpot campaign/registration metrics, summarizes what worked and what failed per vertical, and writes typed Learnings. Use for "how did the X campaign do", "weekly marketing performance review", "what's working in BFSI lately".
---

# Campaign Performance

Closes the learning loop. The Brand Engine only gets smarter if real-world
results flow back into it — this skill turns analytics into typed Learnings that
the next `campaign-draft` run will automatically apply.

## Inputs

- **Scope** — a single campaign, a vertical, or "everything this week".
- **Period** — default: trailing 7 days.

## Steps

1. **Pull delivery metrics**
   - **Brevo** — per campaign: open rate, click rate, bounce/unsub, best subject
     lines (`campaign_analytics_*`, `email_campaign_management_get_email_campaigns`).
     Include WhatsApp/SMS sends where used.
   - **HubSpot** — campaign-level metrics, registrations/conversions attributed to
     each push (`get_campaign_analytics`, `get_campaign_asset_metrics`).

2. **Tie back to the content** — for each campaign, look up the originating
   **Output** in the Brand Engine (vertical, task type, the actual copy, any star
   rating) so you can attribute performance to a content choice, not just a number.

3. **Diagnose** per vertical:
   - What outperformed and *why* (subject line style, data points, CTA, send time,
     speaker name in subject…).
   - What underperformed and *why* (generic titles, jargon, weak CTA…).
   - Cross-vertical patterns worth generalizing.

4. **Write Learnings back** — this is the point of the skill. For each durable
   finding, create a Learning via the `/feed` page (or `POST /api/learnings`) with
   the right type and the right vertical (use the exact vertical string, or note
   it applies across verticals):
   - `PERFORMANCE` — quantified pattern ("LinkedIn posts with a data point in the
     first line get ~3x engagement in BFSI").
   - `WHAT_WORKED` — reinforce ("Subject lines with a number + sector name lifted
     open rate ~40%").
   - `WHAT_FAILED` — avoid ("Generic titles like 'Digital Transformation Summit'
     underperform").
   - `TONE_CORRECTION` — voice fix if audience reacted to tone.
   - `AUDIENCE_FEEDBACK` / `EVENT_INSIGHT` — when the signal is about the audience.
   Keep each Learning ≤500 chars, specific, and falsifiable.

5. **Report** — post a Slack summary: top 3 wins, top 3 misses, and the Learnings
   logged (so the team sees the loop closing).

## Guardrails

- Only log a Learning when there's a real signal — don't manufacture insights from
  noise or a single small send. Note sample size when it's thin.
- Be honest about misses. The talk's "forecast halls are for discussion, not
  gotchas" applies here: this is for improvement, not blame.
- Don't duplicate existing Learnings — scan recent ones first and refine rather
  than pile on near-duplicates (the engine only reads the most recent ~40).

## Pairs well with

- `coaching` — turns these performance patterns into team coaching moments.
- `campaign-draft` — consumes the Learnings you log here on the next generation.
