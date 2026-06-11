# Elets Marketing Engine — Connective-Tissue Skills

This is the Elets equivalent of the "Claude as connective tissue" idea from the
Anthropic sales-org talk: instead of bolting Claude on as a seventh tool, these
skills make the tools you **already** use talk to one another, with the **Brand
Engine** (the Brain + Learnings + Outputs) as the narrative thread.

## The stack these skills thread together

| Layer | Tools | Role |
| --- | --- | --- |
| System of record | **HubSpot** (CRM, campaigns), **Brand Engine** (Brain, Learnings, Outputs) | Source of truth for events, contacts, brand voice |
| Reach & delivery | **Brevo** (email / SMS / WhatsApp campaigns, contact lists) | How content actually ships to delegates & sponsors |
| Enrichment | **Clay**, **Lusha** | Speaker / sponsor / delegate enrichment |
| Conversations | **Gmail**, **Slack**, **Fireflies** (call transcripts) | Where context lives between tools |
| Knowledge | **Notion**, **Google Drive** | Briefs, decks, policies, post-event packs |

The Brand Engine is the connective thread: every drafting skill runs content
through `/api/generate` (or the `/generate` page) so the **Brain**, the
**vertical context**, and the most recent **Learnings** are always applied — and
every review skill writes findings back as **Learnings** so the system gets
better each cycle.

## The five skills (mapped to the talk)

| Talk concept | This skill | What it does |
| --- | --- | --- |
| Morning Brief | `morning-brief` | Pulls Gmail + Slack + calendar + HubSpot + Brevo into one prioritized brief, posted to Slack |
| Proposals | `campaign-draft` | Gathers event context, generates on-brand multi-channel content via the Brand Engine, stages it in Brevo / Notion |
| Forecasting | `campaign-performance` | Pulls Brevo + HubSpot analytics, summarizes what worked/failed, writes Learnings back |
| Coaching | `coaching` | Surfaces 6 dynamic coaching moments from Outputs + Learnings + performance |
| Closed-won | `event-closeout` | Post-event governance: post-event pack, contact sync, thank-you + follow-up, EVENT_INSIGHT capture |

## Conventions used by every skill

- **Brand voice** lives in the Brand Engine Brain (`lib/brain-defaults.ts` is the
  seed; the live copy is editable at `/brain`). Never invent brand rules — read
  them.
- **Verticals** are fixed: BFSI, Healthcare, Smart Cities, Education,
  eGov / Digital India, Security & Defence, AI & Emerging Tech.
- **Human in the loop is mandatory.** Skills *stage* drafts (Brevo draft
  campaigns, Gmail drafts, Slack message drafts, Notion pages) — they do not
  send/publish to external audiences without explicit human approval.
- **Close the loop.** Anything learned in a review cycle is logged as a typed
  Learning so the next generation improves.

## Calling the Brand Engine from a skill

The app's API requires a logged-in NextAuth session, so from an automated skill
run prefer one of:

1. **`/generate` page** — drive it as the human operator (paste context, pick
   vertical + task type, copy the output). Best when a person is in the loop.
2. **Direct DB read** (Postgres via `DATABASE_URL`) for read-only context — the
   Brain (`BrandBrain.corePrompt`), vertical context (`VerticalContext`), recent
   `Learning` rows, and `Output` ratings.
3. **Mirror the prompt assembly** — when generating outside the app, rebuild the
   system prompt exactly as `lib/anthropic.ts:buildSystemPrompt` does (core
   prompt + vertical context + recent learnings) so output matches the app.

Each skill notes which path it expects.
