# Run — 2026-12-03 — Table games S5 the table on the wire

Slice [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469) of story [rpg-project#1458](https://github.com/KirkDiggler/rpg-project/issues/1458). Base: `rpg-api-protos` `main` at [`629da34`](https://github.com/KirkDiggler/rpg-api-protos/commit/629da34).

## Shipped

- `rpc TableMove` and `rpc ListTables` on the session service, with their request and response messages and the six move messages — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `dnd5e/api/session/v1alpha2/table.proto` with `GameTable`, `TableGame`, `TableSeat`, `TableHand` and `TableHandSeat` — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableStepKind`, `TableStepAct` and the `table_step = 44` act body in `act.proto` — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).

## Decided

- The table's messages live in their own `table.proto` in v1alpha2, not in `act.proto` or the v1alpha1 service file, because the act body needs them, v1alpha2 imports nothing from v1alpha1 and v1alpha1 may import v1alpha2, and under `FILE` breaking a message's file is fixed once published — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableMoveRequest` and `ListTablesRequest` name the session and the actor `session = 1` and `member = 2`, mirroring `SpeakRequest`, with `table_id = 3` on the move — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableMoveResponse` carries `SaveReport saved = 2` and `DeliveryReport delivery = 3` exactly as `WaitResponse` does, so every mutating verb keeps S6's law — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableStepAct` mirrors the toolkit's step: `by` is the act file's `Party`, and it carries the whole `GameTable` after the step so a client renders and computes nothing — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableSit`, `TableLeave`, `TableDeal` and `TableRoll` are empty messages because the mover and the table say everything and the server rolls — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- The act oneof field is named `table_step`, the beat's own name, at field 44 — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- Amounts are `int32 ..._copper`, never `Money`, because v1alpha2 cannot import the v1alpha1 `Money` — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- `TableKeep.picks` are 0-based indexes into `TableHandSeat.rolled`, and an unset `move` is refused `INVALID_ARGUMENT` as `SpeakRequest.target` is — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).

## Found

- This slice adds the first v1alpha1 file importing a v1alpha2 file; no v1alpha1 file imported v1alpha2 at `629da34` — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
- The slice issue's F8 puts the `InteractAct` comment at `act.proto:505`; it is at 506 at `629da34`, with no effect on the insertion — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).

## Mistaken

- none observed — [rpg-project#1469](https://github.com/KirkDiggler/rpg-project/issues/1469).
