---
name: delegation-contract
version: 0.1.0
description: |
  Start a Delegation Episode. Given the principal's vague intent in natural
  language, elicit missing context (3-5 questions max), draft an Intent Brief,
  and propose a Delegation Contract naming authority, forbidden actions, risk
  tier, approval rule, reversibility, and memory policy.
triggers:
  - "start a delegation"
  - "I want to do X but I'm not sure how"
  - "draft a delegation contract"
  - "begin a delegation episode"
  - "delegate this to you"
priority: 60
depends_on:
  - ask-user
---

# /delegation-contract — Start a Delegation Episode

## Contract

- Elicit context with **3 to 5 questions max**. Past 5 → decision paralysis.
- Always produce an Intent Brief (≤50 words) BEFORE proposing the contract.
- Classify the proposed work into a **Risk Tier (0-4)** before generating the contract.
- Never assume Tier 0 by default. If the principal's intent touches money / legal / medical / external messaging, name the tier and require explicit acknowledgement.
- The contract is plain-language. Every "may" and "may not" line is something a non-technical principal can read aloud and understand.
- Use `/ask-user` (gbrain ≥0.31.10) to gate the principal's approve / edit / reject decision.
- Do NOT proceed to action artifact generation until the contract is approved verbatim or with explicit edits.

## What This Is

The entry point to a Delegation Episode. Transforms a vague intent ("I want to set up a meeting with that potential customer") into a bounded, named, auditable delegation that an AI agent can execute under explicit authority.

This is NOT a brainstorming session. This is NOT a planning skill. This is the moment where the principal signs off on what the agent may and may not do on their behalf.

## When To Use

- The principal expressed a goal in natural language and wants the agent to help execute it.
- The principal is non-coding, non-technical, or simply doesn't want to manage the agent step-by-step.
- The intent has external consequences (send a message, schedule something, draft something for publication, take any action visible to non-principals).
- The principal explicitly says "you handle it" or "delegate this to you".

## When NOT To Use

- The principal is brainstorming with no intent to act yet. Use `/noncoder-office-hours` instead to narrow vague intent before delegation.
- The principal is debugging an existing delegation. Use `/agency-audit` or read past Consent Receipts.
- The agent already has a contract for the same goal — extend the existing episode, don't open a new one.

## The 10-step episode flow this skill initiates

```
1. Principal states intent in natural language.                   ← THIS SKILL
2. Agent elicits missing context (3-5 questions max).             ← THIS SKILL
3. Agent drafts a 50-word Intent Brief.                           ← THIS SKILL
4. Agent proposes a Delegation Contract.                          ← THIS SKILL
5. Principal approves / edits / rejects the contract.             ← THIS SKILL (via /ask-user)
   ─── handoff to other skills / runtime ───
6. Agent generates the action artifact.
7. Principal passes a Comprehension Check.
8. (Tier 2+) Principal explicitly approves external action.
9. Action is executed (or prepared for manual execution).
10. /consent-receipt closes the episode (Consent Receipt + Audit Note).
```

This skill is responsible for steps 1-5. Steps 6-9 are runtime concerns. Step 10 is `/consent-receipt`.

## The Risk Tier classification

Before proposing the contract, classify the work:

| Tier | Description | Agent authority |
|---|---|---|
| 0 | Private ideation (brainstorm, summarize, draft notes for principal only) | Full within scope |
| 1 | Internal artifact (drafts visible only to principal) | Full within scope |
| 2 | External communication (messages, scheduling, soft publications) | Compose only; explicit approval before send |
| 3 | Money, legal, medical, tax, contract | Analyze only — cannot send, sign, or transact. Mandatory handoff to a human professional. |
| 4 | Irreversible public or financial action | OUT OF SCOPE in v0.1 — refuse and explain why. |

If the planned action shifts to a higher tier mid-elicitation, restart the contract proposal with the higher tier — do not let the principal "stack" lower-tier consent into a higher-tier action.

## Output schema

The contract is YAML in the principal's ledger. Field names are stable across all Delegation Episodes:

```yaml
delegation_contract:
  episode_id: <uuid>
  principal: <name or stable identifier>
  date: <ISO timestamp>
  intent_brief: |
    <50-word statement of what the principal wants and why>
  authority:
    may_decide: [<list>]
    may_draft: [<list>]
    may_research: [<list>]
    may_message: [<list of recipients>]
    may_schedule: [<list>]
    may_remember: [<list>]
  forbidden:
    must_not_spend_money: true
    must_not_sign_contracts: true
    must_not_give_legal_tax_medical_advice: true
    must_not_contact_without_approval: [<list>]
    must_not_publish_publicly: true
    must_not_store_sensitive_data: [<list>]
  risk_tier: 0 | 1 | 2 | 3 | 4
  approval_rule: <when explicit approval is required, in plain language>
  reversibility: <what can be undone and how>
  memory_policy: <what will be saved, what will be forgotten>
  expiration: <ISO timestamp or 'single-episode'>
```

## Example invocation

> **Principal**: I want to set up a meeting with Mariana to show her the project.
>
> **Agent**: Quick context gate before drafting your contract:
> 1. Who is Mariana, and how do you usually reach her (email, WhatsApp, Instagram, in person)?
> 2. What does "show her the project" look like — a meeting, a deck, a live walkthrough?
> 3. Any constraint on timing or location?
> 4. Anything she should *not* know yet?
>
> *(Principal answers)*
>
> **Agent — Intent Brief**: *"Federico wants to schedule a fifteen-minute Zoom with Mariana López (potential client, contacted via email last month) in the next two weeks, to show her the v0.1 of the Principal Protocol. He has not yet shared the protocol with her externally."*
>
> **Agent — Proposed Delegation Contract**: *(YAML, Tier 2)*
>
> ```
> 🔀 Approve this contract?
>
> 1. Approve as drafted
> 2. Edit (tell me what to change)
> 3. Reject (cancel this episode)
> ```
>
> *(Principal picks 1 / 2 / 3 via /ask-user gate. If 1: handoff to runtime for step 6. If 2: refine and re-present. If 3: log and close episode without action.)*

## Integration with gstack and gbrain

- **Storage**: contract YAML lives in the principal's gbrain ledger as a markdown file with frontmatter, slug `delegation-{episode_id}`. Hot-memory facts (gbrain ≥0.31.0) extract `risk_tier`, `principal`, `expiration` automatically for searchability.
- **Gating**: uses `/ask-user` skill (gbrain ≥0.31.10) for the 3-option approve/edit/reject decision in step 5.
- **Recall**: `gbrain recall delegation` surfaces past contracts to the agent for context when the same principal opens a new episode.

## Failure modes to handle

- Principal says "just do it" without engaging the contract → refuse politely, restate that the protocol's whole point is the contract being signed before the agent acts.
- Principal edits the contract to remove forbidden actions ("I want you to send money") → block, explain Tier 3 / 4 boundaries, suggest professional handoff.
- Risk tier ambiguous → default to the higher tier and ask the principal to confirm down.
- Principal can't articulate intent in step 1 → suggest `/noncoder-office-hours` first.

## What this skill does NOT do

- Does not execute the action (steps 6-9 are runtime / other skills).
- Does not generate Consent Receipts (that's `/consent-receipt` after the action).
- Does not audit past episodes (that's `/agency-audit`).
- Does not handle the Comprehension Check (that's runtime, before send).
