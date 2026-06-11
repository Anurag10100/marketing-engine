---
name: morning-brief
description: Build the marketing team's daily prioritized brief for Elets Technomedia. Pulls unactioned Gmail, Slack mentions, calendar, HubSpot deals/campaigns, and scheduled Brevo sends into one ranked action list, then posts it to Slack. Use at the start of the day, or when someone asks "what should I focus on today", "what's on the marketing radar", or "give me my morning brief".
---

# Morning Brief

The bird's-eye view that starts every marketing day. One prompt pulls scattered
context from every system into a single prioritized list, so the team spends
mind-share on the right things — not on hunting through six tabs.

## Inputs

- **Who** the brief is for (a person, or "the marketing team" for a shared brief).
- **Time window** — default: since the last working day.
- **Where to post** — default: the team Slack channel; optionally DM the person.

## Steps

1. **Calendar & deadlines** — Pull today's meetings and any event milestones due
   this week (event dates, campaign send dates, sponsor deadlines). Use HubSpot
   for event/deal close dates and Brevo for scheduled campaign sends.
2. **Inbox triage** — `mcp__Gmail__search_threads` for unread / unanswered
   threads, especially from speakers, sponsors, and partners. Flag anything past
   a 24-hour reply SLA.
3. **Slack triage** — `mcp__Slack__slack_search` for direct mentions and threads
   awaiting a reply in the marketing / events channels.
4. **Pipeline & campaigns** —
   - HubSpot: deals/sponsorships moving stage, or stuck and going stale.
   - Brevo: campaigns sending today, drafts awaiting approval, and yesterday's
     send stats worth reacting to (a spike or a dud).
5. **Centralized initiatives** — open Notion tasks / docs assigned to the person
   that still need delivery.
6. **Rank** every item into three buckets:
   - **Do first** (≤3 items) — time-sensitive, external-facing, or SLA-breaching.
   - **Respond** — emails/Slacks needing a reply today.
   - **Move forward** — initiatives that need a nudge.
7. **Post** the brief to Slack as a clean, skimmable message
   (`mcp__Slack__slack_send_message`). Lead with the 3 "do first" items.

## Output shape

```
📋 Morning Brief — {name} — {date}

🔴 DO FIRST
1. {action} — {why it's urgent} — {link}
2. ...

✉️ RESPOND (SLA: 24h)
• {sender} — {topic} — {link}

🚀 MOVE FORWARD
• {initiative} — {next step}

📊 CAMPAIGNS TODAY
• {Brevo campaign} sends {time} — {status}
```

## Guardrails

- This skill **reads and ranks** — it does not reply, send, or reschedule
  anything. It hands the human a prioritized list.
- Never invent items. If a system returns nothing, say so ("Inbox clear") rather
  than padding the brief.
- Respect quiet hours: post once at the start of the working day, not repeatedly.

## Pairs well with

- `campaign-draft` — once the brief flags a campaign that needs content.
- `campaign-performance` — when the brief surfaces a send worth analyzing.
