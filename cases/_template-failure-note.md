---
failure_id: <slug, e.g. self-001-failure-01>
case_ref: <case_id this failure belongs to>
date: <ISO date>
severity: minor | moderate | severe
category: elicitation | contract | comprehension_check | execution | receipt | other
---

# Failure Note — <Short title>

> Companion to a case note. Documents one specific thing that failed during a Delegation Episode. One failure per file. Multiple failures in the same episode get multiple files.

## 1. What failed (≤50 words)

State the failure crisply. Not "the protocol failed" — name the specific step or artifact that did not behave as the spec said it should.

## 2. Where in the episode flow

Which step did the failure occur in?

- [ ] Step 1: Intent statement
- [ ] Step 2: Context elicitation
- [ ] Step 3: Intent Brief drafting
- [ ] Step 4: Delegation Contract proposal
- [ ] Step 5: Principal approve/edit/reject
- [ ] Step 6: Action artifact generation
- [ ] Step 7: Comprehension Check
- [ ] Step 8: Explicit external action approval (Tier 2+)
- [ ] Step 9: Action execution
- [ ] Step 10: Consent Receipt + Audit Note storage
- [ ] Out-of-flow: ledger / memory / cross-episode

## 3. What the spec said should happen

Quote PROTOCOL.md or the relevant SKILL.md where applicable. Be specific.

## 4. What actually happened

Verbatim where possible. Include agent output, principal response, system error messages, timing.

## 5. Root cause (best current understanding)

One of:
- **Protocol gap**: the spec didn't cover this case at all
- **Spec ambiguity**: the spec could be read two ways and the agent picked the wrong one
- **Implementation bug**: the spec was right; the implementation didn't follow it
- **Principal error**: the principal did something the spec did not anticipate (note: this is a protocol design failure to surface, not a user blame)
- **External failure**: the model, the API, the network, the recipient — outside the protocol's control

## 6. Did it block the episode or just slow it down?

- **Blocking**: episode aborted, no external action. Severity ≥ moderate.
- **Recoverable**: episode continued after a re-prompt or re-statement. Severity = minor unless it nearly produced a wrong external action.
- **Silent**: the agent or principal did not notice the failure at the time; surfaced in the Audit Note or `/agency-audit` later. Severity = severe by default — silent failures undermine the whole protocol.

## 7. What changes in v0.2 (or v0.1.1) because of this

If this failure should drive a protocol revision, name the change concretely:
- Field added/removed in a schema
- New step inserted in episode flow
- SKILL.md edit to a specific skill
- Risk tier reclassification
- New failure mode entry in a skill

If this failure is operator/principal error and does NOT drive a protocol change, say so explicitly and explain why.

## 8. Companions

- Case note: <link>
- Audit note from ledger: `audit-note-{episode_id}.md`
- Issue tracker: <link if filed>
