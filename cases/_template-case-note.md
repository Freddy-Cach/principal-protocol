---
case_id: <slug, e.g. self-001 | father-001 | external-001>
date: <ISO date>
principal: <name or stable identifier>
risk_tier: 0 | 1 | 2 | 3
status: completed | aborted | parked
external_action_taken: true | false
veto_or_edit_observed: true | false
---

# Case Note — <Title>

> Companion to `PROTOCOL.md`. Documents one Delegation Episode end-to-end with the protocol applied.

## 1. The intent (≤100 words)

What did the principal want to do? Use the principal's own words where possible.

## 2. The Delegation Contract (verbatim or link)

Paste the contract YAML produced by `/delegation-contract` in step 4 of the episode flow, or link to it in the principal's ledger. Include risk tier, authority, forbidden, approval rule, reversibility, memory policy.

```yaml
delegation_contract:
  # ...
```

## 3. What got edited or vetoed during step 5

If the principal accepted the contract verbatim → say so explicitly.
If they edited → name what changed and why.
If they vetoed → name what was rejected and why.

**This is the anti-rubber-stamp data point.** Be honest. If the principal accepted with zero edits, document it. Do not invent edits.

## 4. The action artifact (the actual output)

The message that got drafted, the document that got written, the booking that got prepared. Include the actual text where applicable, redacted as needed.

## 5. The Comprehension Check exchange (verbatim)

The forced-restatement from step 7:

> **Agent**: <one-line summary>
> **Principal**: <verbatim restatement>
> **Comparison**: ✅ matched / ⚠️ mismatch

If mismatch, document what happened next.

## 6. The Consent Receipt (verbatim or link)

```yaml
consent_receipt:
  # ...
```

## 7. The external action (what landed in the world)

What was actually sent, scheduled, shared, published. With timestamp where applicable. The point of this case is that something concrete left the room.

If `external_action_taken: false`, explain why the episode ended without external action (vetoed, parked, escalated to Tier 4, professional handoff, etc.). That is also a valid case note.

## 8. Friction and surprises

What surprised the principal during the episode? What surprised the operator? What was harder than the protocol assumed? What was easier?

This is the section that drives protocol revisions toward v0.2.

## 9. Honest verdict

Did the protocol produce agency or compliance for this episode? Answer the question directly. If compliance, document it as compliance and explain what should change.

## 10. Companions

- Failure note (if any): link to `_template-failure-note.md`-derived file
- Source ledger entries: `delegation-{episode_id}.md`, `receipt-{episode_id}.md`, `audit-note-{episode_id}.md`
- Protocol version this case ran under: v0.1 (or whatever was current)
