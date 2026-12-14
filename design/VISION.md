# slots: vision

Slots is for the members of a group who want to meet: it shows the times they can all make,
computed from each member's own statements, unlike a poll service that holds everybody's answers
in the middle.

## Why

Finding a time to meet is the smallest real act of shared intention: each person knows only their
own week, and the group needs the overlap. Today a poll service in the middle holds everybody's
calendar answers. Slots does it with no service: each member states their own free times in the
group, and each member's own copy computes the overlap.

## Goals

- **V1 Overlap without a middle.** The common free times of a group, from each member's own
  statements, with no poll server.
- **V2 Near misses.** The times that all but one member can make, with the one who cannot, so the
  group can ask that person.
- **V3 Seconds to answer.** A member answers a poll by clicking hours and pressing share once.
- **V4 Time zones are invisible.** Each member sees times in their own zone.

## Non-goals

- **VB1** Not a calendar: slots never books, invites or reminds.
- **VB2** No vote that picks a time for the group: the convener says the time in words, outside
  slots.

## Priorities

1. A member sees the common free times and the near misses of a group over a range of days, after
   each member answered by clicking hours (V1, V2, V3, V4).
2. A member answers "if need be" for a time, ranked below yes (V1, V2).
3. A member brings in their free times from a calendar file they pick (V3).

## Success

- In a group whose members live in different time zones, each member answers a poll by clicking
  hours and sharing once, and every member sees the same common times and near misses, each in
  their own zone, with no server holding the answers.
