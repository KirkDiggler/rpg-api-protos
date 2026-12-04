# Run — 2026-12-04 — The compare and the table tool steps on the wire

Wire prerequisite of [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529). Base: `rpg-api-protos` `main` at [`ca3c6d0`](https://github.com/KirkDiggler/rpg-api-protos/commit/ca3c6d0).

## Shipped

- `TABLE_STEP_KIND_COMPARED = 19`, `BARRED = 20`, `UNBARRED = 21`, `FINED = 22`, `CALLED_OFF = 23`, `CLOSED = 24`, `REOPENED = 25`; `TableStepAct.scores = 17`, `beaten_member_ids = 18`, `payee = 19`; message `TableSeatScore { member_id = 1; score = 2; source = 3 }` — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).
- `TableStepAct.shareable = 20`, set on SPOTTED only, so the author's view can say a catch may pass to the spotter's friends — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).
- Comment nits on `RecordService` (served only in development) and `TableHandSeat.turns_left` (the table's turn cheat; a table may list several) — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Decided

- COMPARED is in the record only and never in a player's acts; the six tool steps are public steps the whole table sees, as the engine marks them — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).
- The cheat total, roll and turner ride the existing `total`, `roll` and `seat_member_id`; a fine's coins ride `amount_copper` and its payee the new `payee` — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Found

- The engine's `Step.Note` is never serialized and `Told` and `RecordOnly` are not serialized; `Shareable` now has `shareable = 20` — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Mistaken

- The COMPARED comment first said it carried the cheat roll, which the engine's compared step does not; a review caught it and the comment now points at the TURNED step — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).
