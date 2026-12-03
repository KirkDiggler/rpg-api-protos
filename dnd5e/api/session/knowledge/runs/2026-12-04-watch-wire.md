# Run — 2026-12-04 — Watch, turn and spotted, the wire

Wire part of [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524). Base: `rpg-api-protos` `main` at [`e451c64`](https://github.com/KirkDiggler/rpg-api-protos/commit/e451c64).

## Shipped

- Moves `TableWatch watch = 17` and `TableTurn turn = 18`; step kinds `WATCHED = 16`, `TURNED = 17`, `SPOTTED = 18`; `TableStepAct` `roll = 12`, `from_face = 13`, `to_face = 14`, `die = 15`, `spotter_member_id = 16`; `TableHandSeat` `watching = 7`, `turned = 8`; `GameTable.cheats = 12` with `TableCheat` — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).
- The three comment fixes on `slow`, `TABLE_STEP_KIND_ROLLED` and `roll_beat_seconds` — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).

## Decided

- No `compared` kind: it is record-only and never reaches a player, as the issue rules — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).
- The client never sends a score, a roll or a time; `TableTurn` carries only the die index and the face — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).

## Found

- Every number named in the issue was free on `main` at `e451c64` — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).

## Mistaken

- none observed — [rpg-project#1524](https://github.com/KirkDiggler/rpg-project/issues/1524).
