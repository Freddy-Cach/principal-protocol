# The Delegation Contract
## A Principal Protocol for AI Agents

> Working draft v0.1. May 2026.
> **Status:** open to comment, edit, and pull requests. Not a finished spec.

---

## 1. The gap

Cory Doctorow named a real problem. A *reverse centaur* is a worker forced by a machine into an inhuman pace: the Uber driver punished by an algorithm for refusing a ride, the Amazon picker timed by a wrist-mounted scanner, the radiologist whose disagreement with the AI is logged as a deviation. The pattern is coercive. The human supplies the labor and the accountability; the machine supplies the pace and the authority. Doctorow's critique is right. His June 2026 book is going to land it harder.

It is also incomplete.

Garry Tan, in a recent episode of *The Light Cone*, gave the other half: *"I never want to be entirely out of the loop. I just want the machine to do the stuff that I don't want to do."* Tan is describing a different relationship: human supplies intent, machine supplies execution. He calls this living above the API line. The phrase is exact: *"unless you have your own prompts and you can write it for yourself, you are below the API guideline for some PM or developer that is not you."*

Two pictures. Two populations. Doctorow's worker is below the API line and cannot get out. Tan's builder is above it and stays there by writing his own prompts. Between them is a third population: below the line, wanting out. Neither Doctorow nor Tan describes it.

That space is large. It is full of people who have an idea they cannot translate into action, who have tried fifteen tutorials and ended up further from doing the thing than when they started, who have paid consultants for work they could not evaluate, who have asked their children to do "the computer part" and watched the project die on the handoff. They are not coerced by an algorithm. They are not directing one either. They live in the place where competence costs more than they can pay, and inaction costs more than they can admit. They would gladly delegate to an agent — if the delegation had a legible contract.

This document specifies that contract.

The **Principal Protocol** is a design pattern for AI agents that act on behalf of humans who cannot inspect the agent's code, debug its failures, or audit its memory. The pattern has one rule: the human stays the principal. The agent is bounded. The agent's authority is named, scoped, revocable, and recorded. The human can edit, veto, or reverse any action before it leaves the room. When an action does leave the room, a consent receipt is generated in the human's language and stored where the human can find it later.

This is not human-in-the-loop. Human-in-the-loop is too weak — it assumes the human will catch the agent's mistakes by being present at the right moments. The Principal Protocol assumes the human *directs* the agent in advance, by signing a small contract for each delegation.

It is also not "AI cofounder." Cofounder implies equality. The Principal Protocol is asymmetric on purpose: the human owns the will, the machine owns the work. That asymmetry is what protects the human when something goes wrong.

The rest of this document specifies the protocol, then sketches what implements it.

---

## 2. The protocol

### 2.1 Definitions

A **principal** is a human who delegates a bounded task to an AI agent. The principal supplies intent and authority. The principal retains veto, reversibility, and final accountability for any action taken in their name.

An **agent** is an AI system that performs work on behalf of a principal under explicit, scoped authority. The agent does not own intent. It does not own decisions outside its delegated scope. It does not act without a delegation contract.

A **Delegation Episode** is one complete cycle: intent → contract → action → receipt. Episodes are atomic units. Multi-step work is composed of multiple episodes, each with its own contract.

A **Delegation Contract** is a plain-language record of what the agent may do, what it may not do, what requires explicit approval, and what is reversible. The contract is generated at the start of each episode and stored.

A **Consent Receipt** is a post-action record of what the agent actually did, what artifacts were produced, what was sent externally, and what the principal will see in their own memory. The receipt is generated at the end of each episode and stored next to the contract.

### 2.2 Risk tiers

Every Delegation Episode is classified into one of five tiers before the agent acts:

| Tier | Description | Agent authority | Approval required |
|---|---|---|---|
| **0** | Private ideation (brainstorm, summarize, draft notes for the principal only) | Full within scope | None beyond starting the episode |
| **1** | Internal artifact (drafts visible only to the principal) | Full within scope | Principal review of artifact before next step |
| **2** | External communication (messages, scheduling, soft publications) | Compose only; principal reviews and approves before send | Explicit approval per outgoing artifact |
| **3** | Money, legal, medical, tax, contract | Analyze only. Cannot send, sign, or transact. | Mandatory handoff to a human professional |
| **4** | Irreversible public or financial action | Out of scope | Not allowed in this version of the protocol |

The tier is named in the Delegation Contract before the agent acts. If the agent's planned action shifts to a higher tier mid-episode, the agent must pause, present the new tier, and obtain explicit approval before continuing.

Tier 4 deserves its own note. The protocol does not allow irreversible public or financial action in v0.1, and the reason is structural, not paranoid. When the agent can perform an action that the principal cannot undo, the principal stops being the principal. They become a witness to their own delegation. The point of the protocol is to prevent that configuration from forming. A future v1.0 may revisit Tier 4 with the infrastructure that makes reversibility real — escrow, multi-signature approval, cool-down windows, undo-by-default architectures. v0.1 takes the conservative cut: if you cannot undo it, the agent does not do it. The principal handles those moments themselves.

### 2.3 The episode flow

```
1. Principal states intent in natural language.
2. Agent elicits missing context (3–5 questions maximum).
3. Agent drafts an Intent Brief in plain language.
4. Agent proposes a Delegation Contract:
     authority, forbidden actions, risk tier,
     approval rule, reversibility, memory policy.
5. Principal approves, edits, or rejects the contract.
   The contract may be edited any number of times before the agent acts.
6. Agent generates the action artifact
   (draft message, draft outline, draft post, etc.).
7. Principal passes a Comprehension Check:
   a one-line restatement of what they are about to authorize.
8. For Tier 2+ episodes, principal explicitly approves external action.
9. Action is executed (or prepared for manual execution).
10. Consent Receipt and Audit Note are stored in the principal's ledger.
```

### 2.4 Required artifacts per episode

| Artifact | Function | Where it lives |
|---|---|---|
| **Intent Brief** | Captures what the principal wants and why. ~50 words. | Principal's ledger. Searchable. |
| **Delegation Contract** | Names authority, forbidden actions, risk tier, approval rule, reversibility, memory policy. | Principal's ledger. Searchable. |
| **Action Artifact** | The actual output: message, document, post, schedule entry, etc. | Wherever the artifact normally lives + reference in ledger. |
| **Comprehension Check** | One-line principal restatement, captured verbatim. | Ledger, attached to the contract. |
| **Consent Receipt** | Post-action record: what was done, what was sent, what was retained. | Ledger, attached to the contract. |
| **Audit Note** | What worked, what failed, what was reversed, what was edited. | Ledger. Used by the agency-audit skill to detect rubber-stamping. |

### 2.5 The Delegation Contract schema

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

### 2.6 The Consent Receipt schema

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

### 2.7 The Comprehension Check

Before any Tier 2+ external action, the agent presents a one-line summary of what the principal is about to authorize. The principal restates it in their own words. If the restatement does not match the proposed action, the agent does not proceed.

This check exists because rubber-stamping is the dominant failure mode of consent UX. Without a forced restatement, the principal clicks *approve* while not actually understanding what is about to happen. The check costs three seconds and removes most rubber-stamp failures.

### 2.8 What is *not* in the Principal Protocol

The protocol does not specify which model. It does not specify which framework. It does not specify the memory implementation. It does not require a particular interface — Telegram, web, voice all work. It does not require multi-agent architecture; one agent is enough.

The protocol specifies what the agent must produce, store, and ask before acting. Implementations vary. The current reference implementation (see Section 3) uses Hermes Agent for runtime, a markdown ledger for memory, and Telegram as the principal-facing surface.

---

## 3. What's next

This is v0.1. It is a working draft, not a finished spec. It will change as Delegation Episodes are run with real principals and the protocol's gaps surface.

While I was drafting this v0.1, Garry Tan merged two technical contributions of mine into his open-source repo `garrytan/gbrain` (release v0.31.1.1-fixwave, May 2026). I am not a programmer. I have never studied software professionally. The contributions were possible because I directed an AI agent inside an explicit, bounded delegation: a Comprehension Check before each external action, an audit note after each one, a Delegation Contract naming what the agent could and could not do. In Tan's own metaphor, *"using OpenClaw these days is like driving a Ferrari, you better be a mechanic."* The protocol described here is a way of saying: the agent becomes the mechanic; the human stays the principal. v0.1 wants to accumulate more evidence of this configuration working — or failing — before v1.0.

**The reference implementation** is being built as a public, MIT-licensed implementation kit: four skills (`/delegation-contract`, `/agency-audit`, `/consent-receipt`, `/noncoder-office-hours`), compatible with Garry Tan's gstack ([github.com/garrytan/gstack](https://github.com/garrytan/gstack)). The implementation kit repo URL goes here once it's scaffolded.

**The first three case studies** will be Delegation Episodes run end-to-end:

1. The protocol's author runs the flow on his own real personal goal — vague to action, with whatever fails along the way logged.
2. A non-technical family member runs the flow on their own informal business idea (compassion case; **not** counted as validation).
3. A Spanish-first micro-operator from outside the author's family runs the flow (external validity).

Case notes and failure notes get published alongside this protocol as separate documents. The point is not to demonstrate that the protocol always works. The point is to show what fails first, what got edited, what got vetoed, and what reversibility looks like in practice.

**Anti-rubber-stamp metric.** Across the three cases, at least one principal must produce a real veto or edit of the Delegation Contract. If no one edits, the system is producing compliance, not agency. The elicitation flow is broken and gets rewritten before any further deployment.

**Open invitations:**

- If you are an HCI or AI-ethics researcher with prior art on consent receipts, agentic delegation rights, or fiduciary AI: tell me what I'm missing. The prior-art map for v0.1 is incomplete.
- If you are a builder shipping personal-AI products: pull requests welcome at the reference-implementation repo. The skill schemas above are the contract.
- If you are Cory Doctorow: I take the reverse-centaur critique seriously and the June book is pre-ordered. This protocol does not steal the term. It specifies the layer that stops the configuration from forming when the delegation is actually voluntary — by giving the principal something they can hold up against the agent.

**Status:** working draft, versioned. The ledger of what changes between v0.1 and v1.0 will be public.

— Freddy Cach, May 2026
