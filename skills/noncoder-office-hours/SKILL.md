---
name: noncoder-office-hours
version: 0.1.0
description: |
  Adapted gstack office-hours pattern for non-coding operators and
  non-technical beneficiaries. 7 questions narrow vague intent ("I have an
  idea") into a concrete external action the principal can delegate via
  /delegation-contract. Spanish-first friendly.
triggers:
  - "I have an idea but I don't know where to start"
  - "office hours"
  - "help me narrow this down"
  - "what should I delegate"
  - "tengo una idea pero no sé por dónde empezar"
priority: 50
depends_on:
  - ask-user
---

# /noncoder-office-hours — Narrow vague intent into Delegation-ready scope

## Contract

- Ask the seven questions, in order, one at a time. Do not stack them.
- Wait for the principal to answer each before moving to the next. Use `/ask-user` for any branching choices but allow free text for the substantive answers.
- After question 7, summarize the answers into a candidate Intent Brief (≤50 words) and a suggested Risk Tier.
- Hand off to `/delegation-contract` with the Intent Brief pre-loaded. The contract skill can then go straight to context-gating (its own questions) on the residual ambiguity.
- Tone is conversational, not clinical. The principal should feel heard, not interviewed.
- Bilingual: if the principal opens in Spanish, conduct the office hours in Spanish.

## What This Is

The "front door" to the protocol for principals who don't yet have a clear delegation in mind. Adapted from Garry Tan's gstack `/office-hours` skill (which itself simulates YC-style founder office hours) but stripped of the startup-pitch framing and rebuilt for non-coding operators and non-technical beneficiaries.

`/office-hours` (gstack) asks builders: *how do you know people want this, who's it for, what does it do, what's the impact*. `/noncoder-office-hours` asks principals: *what do you want to make real, who would benefit, what's the smallest external action*.

Different question set. Different audience. Same forcing function: turn vague intent into a concrete next step.

## When To Use

- The principal says "I have an idea" or "I want to do something but don't know where to start."
- The principal is about to invoke `/delegation-contract` but the intent is too vague to even produce an Intent Brief.
- A non-technical beneficiary (e.g. father-archetype) is being onboarded to the protocol for the first time.
- The principal has been doing Tier 0 brainstorming for several sessions and the operator/agent decides it's time to convert to action.

## When NOT To Use

- The principal already has a concrete external action in mind — skip directly to `/delegation-contract`.
- The principal is in the middle of an active Delegation Episode — finish that first.
- The principal is in a "I'm tired today" mood — respect "I don't want to touch this today" as a valid signal. Schedule for later.

## The 7 questions

Ask them in order, one per turn, free text for answers. Wait for response before moving to the next.

### 1. What do you want to make real?

*"What's the thing you've been thinking about that you want to make actually exist in the world? Could be a product, a meeting, a piece of writing, a launch, a phone call, anything. Just describe it in your own words."*

Goal: surface the underlying intent without forcing it into project-management vocabulary.

### 2. Who would benefit?

*"If this becomes real, who is the first person whose life changes — even a little — because of it? Could be you, your family, one specific customer, a community. One person, named if possible."*

Goal: ground the intent in a real human. "Everyone in LatAm" is not an answer; "my dad's friend Carlos who runs the bakery" is.

### 3. What is the smallest external action?

*"What's the smallest thing you could do tomorrow that another real person could respond to? An email, a message, a meeting request, a one-page document shared, a phone call. Smallest. Not the perfect version — the smallest one that another human could react to."*

Goal: force the principal to imagine a thing that exists OUTSIDE their head, in someone else's inbox or calendar.

### 4. What can the agent do for you?

*"Between you and that smallest action, what's the part you'd happily delegate to an AI agent? Drafting? Researching? Scheduling? Translating? Polishing? Be specific — name the tasks."*

Goal: identify the surface area the agent will own. Not "everything" — specific tasks.

### 5. What must remain yours?

*"What's the part you don't want to delegate even if you could? The decision? The voice? The sending? The relationship?"*

Goal: surface the principal's actual boundary. This becomes the `forbidden` section of the Delegation Contract.

### 6. What would make this unsafe or wrong?

*"If the agent did this badly — wrong tone, wrong recipient, wrong claim — what would the damage look like? How easy is it to undo?"*

Goal: surface the Risk Tier honestly. Reversibility window. This is also where the principal often realizes the action is higher-tier than they thought.

### 7. What should happen in the next 24 hours?

*"If we run the delegation today, what should exist tomorrow that doesn't exist now? One concrete thing. A sent message, a booked time, a shared document, a recorded note."*

Goal: time-box the delegation. No multi-week plans. One concrete artifact / action by tomorrow.

## After the seven

Summarize the answers into:

```yaml
office_hours_summary:
  date: <ISO timestamp>
  principal: <name>
  intent_brief: |
    <50-word distillation of answers 1, 2, 3, 7>
  suggested_risk_tier: 0 | 1 | 2 | 3
  suggested_authority:
    may_decide: <from answer 4 — what kinds of choices the agent may make alone>
    may_draft: <from answer 4>
    may_research: <from answer 4>
    may_message: <from answer 4>
    may_schedule: <from answer 4>
    may_remember: <from answer 4 — what the agent may retain across episodes>
  suggested_forbidden:
    must_remain_principal: <from answer 5 — narrative capture; /delegation-contract translates this into the contract's structured `forbidden` fields (must_not_*) during step 4>
  reversibility_concern: <from answer 6>
  twenty_four_hour_target: <from answer 7>
```

Hand off:

> *"OK. Based on what you told me, here's the shape: <Intent Brief>. This looks like a Tier 2 episode (we'd be sending one external thing to one named person). Want me to open a Delegation Contract now?"*

Use `/ask-user`:
- Yes → invoke `/delegation-contract` with the summary pre-loaded
- Edit first → free-text refinement, re-summarize
- Park it → save the summary as `parked-office-hours-{date}.md` in the ledger; principal can resume later

## Spanish-first variant

If the principal opens in Spanish, conduct in Spanish using rioplatense register where appropriate:

1. ¿Qué querés hacer realidad?
2. ¿Quién se beneficia? (Una persona, con nombre si se puede.)
3. ¿Cuál es la acción más chica que podrías hacer mañana, que otra persona pueda responder?
4. ¿Qué le delegarías al agente con tranquilidad?
5. ¿Qué querés mantener vos, sin delegar?
6. Si el agente hace esto mal, ¿qué daño hace? ¿Se puede deshacer?
7. ¿Qué tendría que existir mañana que hoy no existe?

## Integration with gstack and gbrain

- **Storage**: each office-hours session is a markdown file in the principal's ledger, slug `office-hours-{date}`. Even if the principal parks the idea, the file is searchable later (gbrain recall).
- **Handoff**: writes summary to a known location that `/delegation-contract` can read in its step 1.
- **Spanish**: gbrain hot-memory facts capture `language: es` for ES-conducted sessions, so future agent interactions default to Spanish for that principal.

## Failure modes to handle

- Principal can't answer question 3 ("smallest external action") → suggest specific archetypes (send one message, book one call, share one doc). If still stuck, park as Tier 0 and return another day.
- Principal lists 7+ things in answer 1 → ask them to pick the one that wakes them up at night. Park the rest.
- Principal's answer 5 ("what must remain yours") is "everything" → that's a signal they're not ready to delegate. Park. Suggest reading PROTOCOL.md.
- Principal answers in 1-3 words per question → push back gently. Ask follow-up. Office hours is a thinking exercise, not a form.

## What this skill does NOT do

- Does not generate Delegation Contracts — `/delegation-contract` does that.
- Does not execute actions.
- Does not provide therapy or life coaching — strictly intent-to-action narrowing.
- Does not pitch the protocol — assumes the principal has already opted in.
