---
name: agency-audit
version: 0.1.0
description: |
  Audit past Delegation Episodes to detect rubber-stamping. If the principal
  approves every contract verbatim, never edits, never vetoes, and passes
  every Comprehension Check first try — the protocol is producing compliance,
  not agency. This skill surfaces those patterns and proposes fixes.
triggers:
  - "audit my delegations"
  - "check for rubber-stamping"
  - "agency audit"
  - "have I been vetoing enough"
  - "are my Delegation Episodes healthy"
priority: 30
depends_on:
  - consent-receipt
---

# /agency-audit — Detect rubber-stamping across past episodes

## Contract

- Read the last N episodes (default N=10) from the principal's ledger.
- Compute counts: edits, vetoes, tier escalations, Comprehension Check mismatches, reversed actions.
- Compute rates: edit rate, veto rate, Comprehension first-pass rate, escalation rate.
- Flag patterns: zero edits across N → warn "compliance pattern detected"; zero vetoes across N → warn; 100% first-pass Comprehension Check → mild warn (could be genuinely clean, could be rubber-stamp).
- Produce a short report (≤200 words) with concrete recommendations.
- This is an **internal operator skill** — the principal runs it to check themselves. It is not user-facing in the same sense as `/delegation-contract`.

## What This Is

The protocol's self-monitoring skill. Translates the **anti-rubber-stamp metric** from the protocol document into an actual runnable check.

From `PROTOCOL.md` section 3:

> *"Across the three cases, at least one principal must produce a real veto or edit of the Delegation Contract. If no one edits, the system is producing compliance, not agency. The elicitation flow is broken and gets rewritten before any further deployment."*

This skill is how that metric is measured operationally.

## When To Use

- Periodically (e.g. weekly, or every N episodes — N=10 is a reasonable default).
- Before publishing a case note: did this case study actually produce agency, or am I about to publish a rubber-stamp pattern?
- Before scaling to a new beneficiary: is the elicitation flow producing agency for the current principal? If not, fix before adding more users.
- When the operator suspects the protocol is decorative.

## When NOT To Use

- Fewer than 3 episodes in the ledger — not enough signal.
- The principal is in the middle of an active episode — wait for the episode to close.
- The audit was already run within the last N/2 episodes — diminishing returns.

## Inputs

```yaml
agency_audit:
  scope:
    principal: <name or 'all'>
    last_n_episodes: <int, default 10>
    since_date: <ISO date, optional>
  thresholds:
    min_edit_rate: 0.10        # at least 10% of episodes have contract edits
    min_veto_rate: 0.05        # at least 5% of contracts get vetoed
    max_first_pass_check: 0.85 # at most 85% of comprehension checks pass first try
```

## Output schema

```yaml
agency_audit_report:
  scope:
    principal: <name>
    episodes_audited: <int>
    period: <date range>
  rates:
    edit_rate: <float 0-1>
    veto_rate: <float 0-1>
    comprehension_first_pass_rate: <float 0-1>
    tier_escalation_rate: <float 0-1>
    reversibility_used_rate: <float 0-1>
  flags:
    compliance_pattern: <bool — true if edit_rate < threshold AND veto_rate < threshold>
    rubber_stamp_warning: <bool — true if first_pass_check > threshold AND edit_rate < threshold>
    healthy_agency: <bool — true if neither flag is true>
  recommendations:
    - <free text, e.g. "Run /noncoder-office-hours before next Tier 2+ episode — the principal is not narrowing intent enough before contract proposal.">
```

## Example report

```
Agency Audit — Federico (operator) — 2026-05-13
Scope: last 10 episodes, May 1–13, 2026

Rates:
  Edit rate:                 30% (3/10)    ✓
  Veto rate:                 10% (1/10)    ✓
  Comprehension first-pass:  80% (8/10)    ✓
  Tier escalation rate:      20% (2/10)    ✓
  Reversibility used:         0% (0/10)    ✓

Flags:
  Compliance pattern:        NO
  Rubber-stamp warning:      NO
  Healthy agency:            YES

Recommendations:
  - None. Continue with current elicitation flow.
  - Consider running one Tier 3 dry-run (analyze-only) to test the professional-handoff path.
```

## What "rubber-stamp pattern" looks like in the data

| Pattern | Likely meaning |
|---|---|
| edit_rate = 0%, veto_rate = 0%, first_pass = 100% | Pure compliance. Protocol is decorative. Rewrite elicitation. |
| edit_rate = 0%, veto_rate = 0%, first_pass = 50% | Principal is engaged but accepting whatever the agent proposes. Elicitation may be too narrow. |
| edit_rate > 50% | Principal disagrees with agent's framing. Either the agent is bad at elicitation, or principal is over-controlling. |
| tier_escalation_rate > 30% | Agent is mis-classifying tier at step 4. Recalibrate Risk Tier classification heuristics. |
| reversibility_used > 20% | Principal is reversing real actions. Either Tier 2 approvals are being too loose, or Comprehension Check is failing. |

## Integration with gstack and gbrain

- **Input data**: this skill reads `audit_note` YAMLs produced by `/consent-receipt` at the close of each Delegation Episode. If `/consent-receipt` is not in use, this audit has no data to operate on.
- **Source**: queries gbrain ledger via the `gbrain recall` CLI for episodes matching scope.
- **Output**: writes report as markdown to ledger, slug `audit-report-{date}`. Searchable later via `gbrain recall`.
- **Trigger**: can be cron-scheduled (e.g. weekly) via gbrain cron-scheduler skill, or run on demand.

## Failure modes to handle

- Ledger empty or fewer than 3 episodes → return "insufficient data, run more episodes first."
- Episodes missing Audit Notes → audit on what's available, flag the missing data in the report.
- All episodes Tier 0 → audit applies less strictly; first-pass Comprehension always passes because there's no Comprehension Check on Tier 0. Note this.

## What this skill does NOT do

- Does not change behavior automatically based on audit results — the operator decides what to do with the report.
- Does not edit past episodes / receipts.
- Does not run during an active episode.
