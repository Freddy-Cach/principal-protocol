---
name: consent-receipt
version: 0.1.0
description: |
  Close a Delegation Episode. Compare the Delegation Contract (what was
  authorized) against what the agent actually did. Generate a Consent Receipt
  in plain language. Store next to the contract in the principal's ledger.
  Run the Comprehension Check before any Tier 2+ external action.
triggers:
  - "close this episode"
  - "generate consent receipt"
  - "what just happened"
  - "finish this delegation"
priority: 60
depends_on:
  - ask-user
  - delegation-contract
---

# /consent-receipt — Close a Delegation Episode

## Contract

- Read the active Delegation Contract for this episode.
- Compare **planned authorized actions** vs **actual actions taken**.
- If the agent took any action NOT authorized by the contract → flag it on the receipt (`unauthorized_actions_attempted`). This should be empty in normal operation.
- Run the **Comprehension Check** before any Tier 2+ external action: the principal restates in their own words what they are about to authorize. If the restatement does not match the proposed action, **the agent does not proceed**.
- The receipt is plain language. A non-technical principal can read it later and reconstruct what happened.
- Store the receipt in the principal's ledger, linked to the contract.

## What This Is

The closing artifact of every Delegation Episode. Mirrors the Delegation Contract: the contract says what *will* happen, the receipt says what *did* happen.

This is also where the Comprehension Check fires (for Tier 2+). The check is the central anti-rubber-stamp defense in the protocol.

## When To Use

- The Delegation Contract is approved (step 5 done).
- The agent has prepared the action artifact (step 6 done).
- Before step 8 (explicit approval of external action) for Tier 2+ episodes — fire the Comprehension Check.
- After step 9 (action executed) — generate the Consent Receipt.

## The Comprehension Check (step 7 of episode flow)

Before any Tier 2+ external action, present a one-line summary of what the principal is about to authorize. The principal restates it in their own words. Use **free-text input**, not buttons — buttons enable rubber-stamping.

### Example

> **Agent**: Before I send this message to Mariana, can you tell me in your own words what I'm about to do?
>
> **Principal**: You're sending Mariana the email I drafted, asking for a fifteen-minute meeting next week.
>
> **Agent — comparison**: ✅ Matches the proposed action. Proceeding.

### Mismatch example

> **Agent**: Before I send this message to Mariana, can you tell me in your own words what I'm about to do?
>
> **Principal**: You're sending Mariana the deck we made yesterday.
>
> **Agent — comparison**: ⚠️ Mismatch. The drafted message asks for a meeting; it does not attach the deck. Pause. Which action do you want — meeting request, deck share, or both? *(Use /ask-user gate.)*

### Free-text not buttons

The Comprehension Check explicitly does **not** use multiple-choice buttons. The whole point is to force the principal to produce the description, not pick from pre-formed labels. Buttons enable click-without-reading; free text does not.

## The Consent Receipt schema

```yaml
consent_receipt:
  episode_id: <uuid>
  contract_ref: <link to delegation_contract>
  principal_confirmation: <verbatim comprehension-check string>
  date: <ISO timestamp>
  goal: <one-line restatement>
  authorized_actions_taken: [<list>]
  unauthorized_actions_attempted: [<list — should be empty in normal operation>]
  external_recipients: [<list>]
  artifacts_produced: [<list with refs>]
  memory_retained: [<list>]
  reversibility_window: <until when this can be undone>
```

## The Audit Note (sibling artifact)

Alongside the receipt, produce an Audit Note with edit/veto/reversibility data:

```yaml
audit_note:
  episode_id: <uuid>
  contract_edits_during_negotiation: <count + summary>
  principal_vetoes: <count + summary>
  tier_escalations_mid_episode: <count + summary>
  comprehension_check_first_pass: true | false
  comprehension_check_mismatches: <count>
  reversed_actions: [<list, if any>]
  notes: <free text>
```

The Audit Note feeds `/agency-audit`. A pattern of zero edits + zero vetoes + first-pass comprehension every time = compliance, not agency. The audit skill will surface this.

## When NOT To Use

- Episode is not complete (the agent has not yet acted). Use `/delegation-contract` first; this skill closes, doesn't open.
- The action was a Tier 0 private ideation with no artifact / no external touch → consent receipt is optional, just log the contract as completed.
- The principal vetoed at step 5 and the episode was canceled before any action → no receipt needed; the contract record alone is sufficient.

## Integration with gstack and gbrain

- **Storage**: receipt + audit note as markdown with YAML frontmatter, slugs `receipt-{episode_id}` and `audit-note-{episode_id}`.
- **Hot-memory facts** (gbrain ≥0.31.0) auto-extract `principal`, `external_recipients`, `risk_tier`, `comprehension_check_first_pass` for downstream queries.
- **Cross-reference** to the contract via `contract_ref` slug.
- **`gbrain recall`** can then search the principal's ledger for receipts matching a query — e.g. *"show me all Tier 2 episodes from last month where the comprehension check failed."*

## Failure modes to handle

- Principal restates and it matches the action, but the principal is wrong about what they think they want → that's a contract problem (step 4), not a receipt problem. Refer back to `/delegation-contract` next episode.
- Action executed before the receipt was generated (race condition) → log the receipt anyway, flag the timing in the Audit Note.
- Principal refuses to do the Comprehension Check → block the Tier 2+ action. No comprehension = no consent = no send.
- Mismatch on Comprehension Check is repeated 3+ times in one episode → close episode without action, flag flow brokenness in Audit Note, suggest the principal narrow scope via `/noncoder-office-hours`.

## What this skill does NOT do

- Does not open new episodes (`/delegation-contract` does that).
- Does not execute actions (runtime concern, steps 6-9).
- Does not audit patterns across episodes (`/agency-audit` does that).
- Does not undo actions already executed — flags reversibility window, but reversal is the principal's choice and the runtime's responsibility.
