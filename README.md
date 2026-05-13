# principal-protocol

> An implementation kit for the **Principal Protocol** — a design pattern for AI agents that act on behalf of humans who cannot inspect the agent's code, debug its failures, or audit its memory.

**Status**: working draft v0.1. Not a finished spec. See [`PROTOCOL.md`](./PROTOCOL.md) for the protocol text and [`CHANGELOG.md`](./CHANGELOG.md) for what changes between versions.

---

## What this repo contains

```
principal-protocol/
├── PROTOCOL.md           the protocol text, ~2,000 words
├── README.md             this file
├── LICENSE               MIT
├── CHANGELOG.md          version history
├── manifest.json         skill registry
├── skills/               four skills following the gstack pattern
│   ├── delegation-contract/    start an episode, draft contract, ask-user gate
│   ├── consent-receipt/        comprehension check + receipt + audit note
│   ├── agency-audit/           detect rubber-stamping across past episodes
│   └── noncoder-office-hours/  7-question scope-narrowing, bilingual ES/EN
└── cases/                templates for case notes + failure notes
```

## The protocol in one paragraph

The human stays the principal. The agent is bounded. The agent's authority is named, scoped, revocable, and recorded. The human can edit, veto, or reverse any action before it leaves the room. When an action does leave the room, a consent receipt is generated in the human's language and stored where the human can find it later. Five primitives: Delegation Episode, Delegation Contract, Consent Receipt, Comprehension Check, Risk Tier classification.

This is not human-in-the-loop. Human-in-the-loop is too weak — it assumes the human will catch the agent's mistakes by being present at the right moments. The Principal Protocol assumes the human directs the agent in advance, by signing a small contract for each delegation.

## How to use the skills

The four skills are compatible with [gstack](https://github.com/garrytan/gstack) (Garry Tan's Claude Code skill format) and reference primitives from [gbrain](https://github.com/garrytan/gbrain) (`ask-user` ≥ v0.31.10, hot-memory facts ≥ v0.31.0). The reference implementation pairs them with [Hermes Agent](https://github.com/NousResearch/hermes-agent) as the runtime and a Telegram surface for the principal.

Implementations can vary. The protocol specifies what the agent must produce, store, and ask before acting — not which model, framework, memory, or interface to use.

## What this protocol does NOT claim

- That consent-based delegation is the only ethical configuration for human-AI work.
- That Cory Doctorow's coercive reverse-centaur critique is wrong. It is right; this protocol specifies the layer that prevents the configuration from forming when delegation is voluntary.
- That AI agents should perform irreversible public or financial actions on behalf of non-experts. Tier 4 is out of scope in v0.1, by design.
- Novelty in the underlying concepts. The novelty is the synthesis into an implementable protocol with falsifiable metrics.

## License

MIT. See [`LICENSE`](./LICENSE).

## Status

- **v0.1** (May 2026): working draft. Three case studies planned (self, family, non-family).
- **Anti-rubber-stamp commitment**: across the three cases, at least one principal must produce a real veto or edit of the Delegation Contract. If no one edits, the elicitation flow is declared broken and gets rewritten before further deployment. Tracked in [`CHANGELOG.md`](./CHANGELOG.md).
- A companion long-form essay, *The Human as Principal: Life After Reverse Centaurs*, is being drafted alongside the case studies.

---

— Freddy Cach
