# Log of spec changes

A record, newest first: never cite it as a rule.

## 2026-12-15: vision proposals approved

Merlijn, asked to approve the vision wording of the open spec rollout PRs: "merge all of them"

- proposed for VISION: the rewrite of 2026-12-14 (answer: yes, 2026-12-15)

## 2026-12-14: goal ids renamed to V-ids

Merlijn decided 2026-12-14 that goal ids that are not V-shaped become `V<n>`, keeping each number,
so that spec-lint sees the goals (M3, M5). Every citation is updated in the same change.

- V1 was S1
- V2 was S2
- V3 was S3
- V4 was S4

## 2026-12-14: vision proposals after the fresh-reviewer template check

Three rounds of a fresh reviewer (given only the template and the visions) found sentences that
said how, goals written as features, and part or technology names; each was reworded, still as a
proposal for the human. Left for the human: a "why now" sentence in Why, and Trade-offs (a should).
Non-goal lines that were the human's own wording in the former vision keep it.

## 2026-12-14: vision on the project template (proposed, awaiting the human)

The vision rewritten from the project VISION template of the spec skills (plugin 0.1.35). Each
new or reworded sentence is a proposal for the human, listed in the rollout PR:

- proposed for VISION: the statement (new)
- proposed for VISION: Why, "in a circle" read as "in the group", "each member's watane" as "each
  member's own copy"
- proposed for VISION: S1, "of a circle" read as "of a group"
- proposed for VISION: VB1 and VB2, ids added; VB2 drops "or in a later `slots.decided`
  statement" (TECHNICAL Q1 keeps that question)
- proposed for VISION: Priorities, from the former "Order of work" (step numbers and "the first
  slice of circle too" left out)
- proposed for VISION: Success (new)

## 2026-12-14: split check

- split check: none (complexity: the whole mod, eleven requirements and four TECHNICAL sections, is
  read whole by any slice; code: there is no code yet to align a capability with)

## 2026-12-14: adopted by spec-adopt

Adopted by spec-adopt (plugin 0.1.35), in the spec rollout PR: `[spec]` in `factory/config.toml`,
this log, `serves` on each FUNCTIONAL area and `Realises:` on each TECHNICAL section. No meaning
changed. The goal ids S1 to S4 are kept as they are: other documents cite them (the
collective-stack ledger cites "slots S1"), and ids are never renamed.
