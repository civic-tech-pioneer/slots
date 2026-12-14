# Slots: vision

Why this mod exists and what comes first. With `FUNCTIONAL.md` (what) and
`TECHNICAL.md` (how) it is this mod's spec chain, in that order of truth.

## Why

Finding a time to meet is the smallest real act of shared intention: each
person knows only their own week, and the group needs the overlap. Today a
poll service in the middle holds everybody's calendar answers. Slots does it
with no service: each member states their own free times in a circle, and
each member's watane computes the overlap.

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
