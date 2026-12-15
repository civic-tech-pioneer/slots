# Slots: technical

How slots does what `FUNCTIONAL.md` says, on `../circle`'s interface
(`../circle/design/TECHNICAL.md` section 3).

## 1. Kinds

Realises: F-POLL-1, F-POLL-3, F-ANS-2, F-ANS-3

| Kind | Subject | Value | Author |
|---|---|---|---|
| `slots.poll` | poll id (random) | title, first day, last day, daily hours, slot length, zone of the starter | the starter |
| `slots.close` | poll id | none | the starter only; others' are ignored |
| `slots.answers` | poll id | the set of slot starts the member said yes to, in UTC minutes since the poll's first day 00:00 UTC | each member |

One `slots.answers` statement per member per poll holds the whole set, not
one statement per slot: a share is then one statement, the newest replaces
the old exactly, and retracting a slot is just a smaller set.

## 2. The view

Realises: F-VIEW-*

A pure function of `current(circle, "slots.*")`:

```
answered = members with a slots.answers for the poll
yes(s)   = { m in answered | s in answers(m) }
common   = { s | |yes(s)| = |answered| }
near     = { s | |yes(s)| = |answered| - 1 } with answered − yes(s)
```

This is ComputeNet's quorum set (`../computenet` `demo/slotfinder`,
`QuorumSetCell`): one count per slot read at two thresholds, any number of
members, no chained intersections. On watane the input is small (a poll is
at most a few hundred slots, a circle a few dozen people), so slots
recomputes the view on each `changed` event. No incremental engine.

Time: slots are stored in UTC and shown in the reader's zone (F-VIEW-4).
Working hours (F-VIEW-3) live in the member's private storage, never in a
statement.

## 3. Parts

Realises: F-POLL-2, F-ANS-1, F-ANS-2

- Logic: validates kinds, computes the view, holds working hours.
- Page: the grid, the draft marks, the three views.
- Grants: `circle` calls and its `changed` event; private storage. No
  network grant of its own: circle moves the bytes.

## 4. Tests

Realises: – (the requirements' tests: F-VIEW-5 and the kinds' rules)

Contract tests fake `circle` with fixtures of statements: order
independence (F-VIEW-5) by feeding the same statements in every order, the
near-miss member, a closed poll ignoring later answers, a `slots.close`
from a non-starter being ignored.

## Not designed yet

None: every requirement has a section above.

## 5. Open questions

- **Q1** Is a `slots.decided` statement worth having, or does the starter
  just say the time in words? Default: words.
- **Q2** This design is written on the interface of the earlier `circle`
  draft. A circle is now a shared space of `../attitudes` (attitudes'
  technical specification, section 8), and a statement reads as
  an attitude. Options: rewrite the kinds and the view on attitudes' shared
  space; keep circle. Default: rewrite on attitudes when slots is picked up.
  Owner: the human.
