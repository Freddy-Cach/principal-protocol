# Changelog

All notable changes to the Principal Protocol implementation kit.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v0.1.0] - 2026-05 (working draft)

### Added

- `PROTOCOL.md` — full text of the Principal Protocol, working draft v0.1 (~2000 words).
- Four skills under `skills/`:
  - `delegation-contract/SKILL.md` — start a Delegation Episode, draft contract
  - `agency-audit/SKILL.md` — detect rubber-stamping across past episodes
  - `consent-receipt/SKILL.md` — close episode, generate receipt + audit note
  - `noncoder-office-hours/SKILL.md` — narrow vague intent into actionable scope (7 questions)
- `manifest.json` — skill registry
- MIT LICENSE
- README pointing at PROTOCOL.md as the canonical text

### Status

Working draft. Three case studies planned. Not yet published — local-only scaffold awaiting:

1. Naming confirmation (currently `principal-protocol` as working name)
2. First self-case run end-to-end
3. Case note + failure note from self-case
4. Public push to `github.com/Freddy-Cach/principal-protocol`

### Anti-rubber-stamp commitment

Per the protocol's own metric: across the three planned case studies, at least one principal must produce a real veto or edit of the Delegation Contract. If no one edits, the elicitation flow is broken and gets rewritten before any further deployment. This commitment will be tracked here.
