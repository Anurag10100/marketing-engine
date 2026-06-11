---
name: coaching
description: Surface the week's most relevant coaching moments for the Elets marketing team, drawn dynamically from recent Outputs, their ratings, logged Learnings, and campaign performance. The Elets equivalent of the talk's "Coaching" skill — not a static methodology but a moving set of focus areas that evolves with what the business needs this week. Use for "weekly coaching", "where should the team level up", "what content mistakes are we repeating".
---

# Coaching

Preserves a culture of coaching while the team and the AI ecosystem move fast.
Surfaces **six** dynamic coaching moments each week — what matters *this* week,
not a fixed playbook — so mind-share goes to the highest-leverage habits.

## Inputs

- **Audience** — the whole team, or a named writer.
- **Period** — default: trailing 7 days.

## Steps

1. **Gather signal**
   - **Brand Engine Outputs** — recent generations, their star ratings and rating
     notes, by vertical and task type. Low-rated or heavily-edited outputs are
     coaching gold.
   - **Learnings** — newly logged `WHAT_FAILED` / `TONE_CORRECTION` items (often
     from `campaign-performance`).
   - **Performance** — Brevo/HubSpot results where content choices clearly drove
     the outcome.
   - **Brand drift** — outputs that broke a Brain rule (hyperbole, wrong
     first-mention, US spelling, missing CTA/takeaway).

2. **Select six moments** — pick the six with the most leverage *right now*. Make
   them dynamic: a vertical with a big upcoming summit, a task type that keeps
   underperforming, a new brand rule the team isn't internalizing. Drop last
   week's items once addressed.

3. **Frame each moment** constructively — one specific, growth-oriented note:
   - **Observation** — what happened, with a concrete example (link the Output).
   - **Why it matters** — tied to audience or performance.
   - **The better move** — a crisp, repeatable habit.

4. **Deliver** — post to Slack (team channel, or DM for an individual). Keep it
   encouraging and forward-looking — a growth-mindset nudge, never a gotcha.

## Output shape

```
🎯 Coaching — week of {date}

1. {habit} — {observation w/ example} → {better move}
2. ...
(6 total)

This week's theme: {the through-line, e.g. "tighter subject lines for sponsor emails"}
```

## Guardrails

- Exactly six, and only if there's real signal — fewer is fine if the week was
  clean. Don't invent weaknesses.
- Coach the habit, not the person. Anonymize when posting to a shared channel
  unless the writer asked for direct feedback.
- These are nudges, not edits — this skill does not rewrite anyone's content.

## Pairs well with

- `campaign-performance` — the upstream source of most coaching signal.
- `campaign-draft` — where the coached habits get applied next.
