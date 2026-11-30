# Slots: vision

Why this mod exists and what comes first. With `FUNCTIONAL.md` (what) and
`TECHNICAL.md` (how) it is this mod's spec chain, in that order of truth.
Status: incubating, parked (`../projects.toml`). Built on `../attitudes`.

**Parked.** Written on the earlier `circle` draft, before the attitude
layer. A circle is now a shared space (`../attitudes/design/TECHNICAL.md`
section 8, foundation stage 5), and "statement" reads as attitude. This
chain is rewritten on `attitudes` when the app is picked up; until then its
circle references are history, not rules.

## Why

Finding a time to meet is the smallest real act of shared intention: each
person knows only their own week, and the group needs the overlap. Today a
poll service in the middle holds everybody's calendar answers. Slots does it
with no service: each member states their own free times in a circle, and
each member's watane computes the overlap.

Slots is also the first mod on `circle`, chosen because it is the simplest
complete case. It needs every part of circle's first stage (circles,
drafts, one confirmed share, reading members, a view) and nothing more. So
it drives circle's asks to watane (`../circle/design/TECHNICAL.md` section
5) with the least design on top. ComputeNet's `demo/slotfinder` proved the
view: one fan-in read at two thresholds.

## Goals

- **S1 Overlap without a middle.** The common free times of a circle, from
  each member's own statements, with no poll server.
- **S2 Near misses.** The times that all but one member can make, with the
  one who cannot, so the group can ask that person.
- **S3 Seconds to answer.** A member answers a poll by clicking hours and
  pressing share once.
- **S4 Time zones are invisible.** Each member sees times in their own zone.

## Order of work

1. A poll over a range of days, hours per member, the common and near-miss
   views. This is the first slice of circle too.
2. "If need be" as a second answer, ranked below "yes".
3. Import free times from a calendar file the member picks.

## Non-goals

- Not a calendar. Slots never books, invites or reminds.
- No vote that picks a time for the group; the convener says the time in
  words, outside slots, or in a later `slots.decided` statement.
