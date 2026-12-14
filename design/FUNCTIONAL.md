# Slots: functional

What slots does, without technology. Circle's terms (`../circle/design/
FUNCTIONAL.md` section 1) hold here too.

## 1. Terms

| Term | Meaning |
|---|---|
| poll | A question "when can we meet?" in a circle, over a range of days and a slot length. |
| slot | One period of a poll, such as Tuesday 14:00 to 15:00. |
| answer | A member's yes for one slot. No answer means no. |
| common | The slots every member answered yes. |
| near miss | The slots all but one member answered yes, with that member named. |

## 2. Requirements

### 2.1 Polls (serves V1)

- **F-POLL-1** A member starts a poll in a circle with a title, a first and last day, daily hours and a slot length.
- **F-POLL-2** Every member of the circle sees the poll once it is read.
- **F-POLL-3** The poll's starter can close it. A closed poll takes no new answers and shows its last views.

### 2.2 Answers (serves V3)

- **F-ANS-1** A member answers by toggling slots in a grid of the poll. Each toggle shows at once as a draft.
- **F-ANS-2** The member shares their answers with one confirmation (circle `F-STA-2`).
- **F-ANS-3** A member can change an answer at any time while the poll is open. Only the newest counts.

### 2.3 Views (serves V1, V2, V4)

- **F-VIEW-1** The poll shows the common slots, the near misses with the missing member, and per slot how many members said yes.
- **F-VIEW-2** Every view counts only members who answered at least once, and shows who has not answered yet.
- **F-VIEW-3** A member can filter the views to their own working hours, without changing their answers.
- **F-VIEW-4** Every time shows in the member's own time zone.
- **F-VIEW-5** The view never depends on the order in which members' answers were read.

## 3. Journeys

**Alice asks.** In the circle "Thursday crew" Alice starts the poll "Next
meetup", Monday to Friday, 18:00 to 22:00, one hour. She toggles her free
hours and shares.

**Bob answers from another zone.** Bob lives one hour ahead. He sees the
grid in his own time, toggles three hours, shares. Alice's view shows two
common slots.

**Carol is the near miss.** Carol answers late and misses one of the two.
That slot moves to near misses with "Carol" next to it. Alice asks Carol in
their chat; Carol changes her answer, shares, and the slot comes back.

## Later

- An answer "if need be" for a slot, ranked below yes.
- Free times imported from a calendar file the member picks.
