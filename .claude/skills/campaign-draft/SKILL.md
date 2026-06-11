---
name: campaign-draft
description: Generate on-brand, multi-channel marketing content for an Elets Technomedia event or announcement, then stage it in the right tools. The Elets equivalent of the talk's "Proposals" skill — gathers event context from HubSpot/Notion/Fireflies, runs it through the Brand Engine (Brain + vertical context + Learnings), and stages drafts in Brevo (email), Gmail, Slack, or Notion. Use for "draft the campaign for X summit", "write the sponsor email", "create the speaker announcement", "build the launch content pack".
---

# Campaign Draft

Threads the Brand Engine through your delivery stack so a single brief becomes a
coherent, on-brand content set — without an AE-equivalent opening nine tabs of
guidance and call transcripts to reconstruct context.

## Inputs

- **Event / announcement** — name, date, location, theme.
- **Vertical** — one of: BFSI, Healthcare, Smart Cities, Education,
  eGov / Digital India, Security & Defence, AI & Emerging Tech.
- **Channels / task types** — any of `linkedin_post`, `email_announcement`,
  `speaker_announcement`, `sponsor_email`, `event_landing`, `press_release`,
  `whatsapp_broadcast`, `newsletter_section`, `custom`.

## Steps

1. **Assemble context** — pull everything that should shape the content:
   - **HubSpot** — the event record, registered/target audience, sponsor list.
   - **Notion / Google Drive** — the event brief, agenda, past decks.
   - **Fireflies** — relevant speaker/sponsor call transcripts for quotes,
     angles, and commitments.
   - **Clay / Lusha** — enrich a named speaker or sponsor (title, org, credentials)
     when the brief is thin.
   Condense this into a tight context paragraph per task type.

2. **Generate through the Brand Engine** — do NOT free-hand brand copy. Route each
   task type through the engine so the Brain + vertical context + recent Learnings
   are applied:
   - **Preferred (human in loop):** drive the `/generate` page — pick the vertical
     and task type, paste the context paragraph, generate, review.
   - **Headless:** rebuild the system prompt exactly as
     `lib/anthropic.ts:buildSystemPrompt` (core prompt → vertical context →
     recent learnings grouped by type) using `USER_MESSAGE_TEMPLATES[taskType]`
     from `lib/constants.ts`, reading the live Brain/vertical/learnings from the
     Postgres DB. This keeps headless output identical to the app.

3. **Brand-check** against the Brain rules before staging — e.g. "Elets
   Technomedia" on first mention then "Elets", Indian English spelling, no
   hyperbole ("revolutionary"/"unprecedented"), every piece carries an actionable
   takeaway and a fitting CTA, and event mentions include attendee count + speaker
   calibre + outcomes.

4. **Stage** in the right tool — as drafts, never sends:
   - `email_announcement` / `sponsor_email` → create a **Brevo** draft campaign or
     template (`email_campaign_management_create_email_campaign` /
     `templates_create_smtp_template`) targeted at the right list; or a **Gmail**
     draft for 1:1 sponsor outreach.
   - `whatsapp_broadcast` → stage a **Brevo** WhatsApp campaign draft.
   - `linkedin_post` / `press_release` / `newsletter_section` → drop into **Notion**
     for review, and post a **Slack** draft for sign-off.
   - `event_landing` → Notion page (or HTML asset) for the web team.

5. **Hand off** — post a Slack summary linking each staged draft and noting the
   target Brevo list / audience, so a human can approve and send.

## Guardrails

- **Nothing ships to an external audience automatically.** Every artifact is a
  draft awaiting human approval. Brevo campaigns stay in draft; Gmail stays in
  drafts; WhatsApp stays unsent.
- Always apply the live Brain — if you generated outside `/generate`, confirm the
  Brain version you used matches what's at `/brain`.
- Match the vertical's terminology and key relationships from the vertical context
  (e.g. RBI/NPCI for BFSI, ABDM/NHA for Healthcare).

## Pairs well with

- `campaign-performance` — after the campaign sends, to learn from results.
- `event-closeout` — for the post-event content pack.
