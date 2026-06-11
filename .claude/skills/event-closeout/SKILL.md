---
name: event-closeout
description: Run the post-event governance checklist for an Elets Technomedia summit so nothing falls through the cracks. The Elets equivalent of the talk's "Closed-won" skill — generates the post-event content pack via the Brand Engine, syncs attendee/speaker/sponsor contacts into Brevo & HubSpot, stages thank-you and follow-up sequences, and captures EVENT_INSIGHT Learnings. Use after an event wraps, or for "close out the X summit", "post-event follow-up", "wrap up the event".
---

# Event Close-out

The reliable, governed checklist that runs after every summit. Like the talk's
"closed-won", the value is in getting all the small admin pieces right — a missed
follow-up or an unsynced delegate list quietly creates a bad experience.

## Inputs

- **Event** — name, date, vertical.
- **Sources** — attendance numbers, highlights, speaker list, photos/recording
  links (from Notion / Google Drive / the events team).

## Checklist

1. **Post-event content pack** — generate via the Brand Engine using the
   `post_event_pack` task type (drive `/generate`, or rebuild the prompt per
   `lib/anthropic.ts:buildSystemPrompt`). Produces the summary, highlights,
   notable speakers, audience size, key takeaways, social posts, and impact
   metrics — all on-brand. Stage in Notion for the team and as a Slack draft.

2. **Contact sync & hygiene**
   - Pull the attendee/speaker/sponsor list (registration export / HubSpot).
   - Enrich gaps with **Clay / Lusha** (title, org) where records are thin.
   - Upsert into **HubSpot** (associate to the event/campaign) and into the right
     **Brevo** list/segment (`lists_*`, `contacts_*`) so follow-ups target cleanly.
   - De-dupe and respect unsub/consent status before adding anyone.

3. **Thank-you + follow-up sequence** — stage (do not send) in Brevo / Gmail:
   - Delegate thank-you with the recap + recording link.
   - Speaker thank-you (personalized; pull a quote from their **Fireflies**
     session if available).
   - Sponsor wrap-up with delivered reach/impact metrics (ROI-style).
   Each as a **Brevo draft campaign** or **Gmail draft** awaiting approval.

4. **Knowledge capture** — log Learnings via `/feed` (or `POST /api/learnings`):
   - `EVENT_INSIGHT` — what the audience responded to, format observations.
   - `AUDIENCE_FEEDBACK` — direct delegate/sponsor feedback.
   - `WHAT_WORKED` / `WHAT_FAILED` — content and format patterns to reuse/avoid.
   These feed the Brain for the next event in that vertical.

5. **Govern & confirm** — verify every box before declaring the event closed:
   - [ ] Post-event pack generated and staged
   - [ ] Contacts synced to HubSpot + Brevo (de-duped, consent-checked)
   - [ ] Delegate / speaker / sponsor follow-ups drafted
   - [ ] Learnings logged
   Post the checklist status to Slack with links.

## Guardrails

- **Drafts only.** Thank-yous and follow-ups stay unsent until a human approves —
  a wrong send to a delegate or sponsor list is hard to undo.
- Respect consent — never add a contact to a Brevo marketing list against their
  subscription status.
- Use real numbers in sponsor wrap-ups; if a metric isn't confirmed, flag it as
  pending rather than estimating.

## Pairs well with

- `campaign-performance` — quantify the event's campaign results.
- `coaching` — feed format lessons into next week's coaching.
