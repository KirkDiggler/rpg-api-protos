# Run — 2026-12-04 — The record carries an audience and a typed table step

Wire prerequisite of [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529). Base: `rpg-api-protos` `main` at [`dce30bf`](https://github.com/KirkDiggler/rpg-api-protos/commit/dce30bf).

## Shipped

- `RecordEvent.audience = 7` (repeated string) and `RecordEvent.table_step = 8` (`TableStepAct`) in `record.proto` — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Decided

- `record.proto` imports `act.proto` for `TableStepAct`; this is allowed because `act.proto` imports only `act_geometry.proto` and `table.proto`, so there is no cycle — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Found

- Fields 7 and 8 were free on `RecordEvent` (1 to 6 used, field 5 deprecated, nothing reserved) — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).

## Mistaken

- none observed — [rpg-project#1529](https://github.com/KirkDiggler/rpg-project/issues/1529).
