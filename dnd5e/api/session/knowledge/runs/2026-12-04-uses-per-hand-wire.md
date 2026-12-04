# Run — 2026-12-04 — Uses per hand, the wire

Wire part (PR 4) of [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530). Base: `rpg-api-protos` `main` at [`247521b`](https://github.com/KirkDiggler/rpg-api-protos/commit/247521b).

## Shipped

- `TableCheat.uses_per_hand = 4` (0 means no limit) and `optional int32 TableHandSeat.turns_left = 9` — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).
- Comment fixes: `TableHandSeat.turned` beside `turns_left`, `TableStepAct.die` equals the turn's index plus 1, and the over-long `roll_beat_seconds` line re-wrapped — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).

## Decided

- `turns_left` is `optional` so absent means no limit, and 0 means a limit that is used up — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).
- The issue does not say what `turned` still means, so it reads "true once the seat has turned at least one die this hand", as the lead's brief gave — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).

## Found

- Both numbers (`TableCheat` 4, `TableHandSeat` 9) were free on `main` — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).

## Mistaken

- none observed — [rpg-project#1530](https://github.com/KirkDiggler/rpg-project/issues/1530).
