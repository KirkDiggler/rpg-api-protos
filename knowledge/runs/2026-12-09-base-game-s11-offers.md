# Run — 2026-12-09 — base game S11 offers on the wire

Slice [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619) of story [rpg-project#1605](https://github.com/KirkDiggler/rpg-project/issues/1605). Base: `rpg-api-protos` `main` at [`c4bc249`](https://github.com/KirkDiggler/rpg-api-protos/commit/c4bc249).

## Shipped

- `TableMoveOffer` (fields 1-8), `GameTable.offered = 13` and `GameTable.as_of = 14` in `dnd5e/api/session/v1alpha2/table.proto` — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).

## Decided

- A client tells "no offers" from "a server that does not send offers" by `as_of`: set on every answer of a server that sends offers, so an empty `offered` with `as_of` unset is an older server and the client must not read it as "no move"; the brief did not say how, this is the derivation — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).
- Field numbers are the brief's (1-8, 13, 14); none were taken or reserved — [rests-on comment](https://github.com/KirkDiggler/rpg-project/issues/1619#issuecomment-7526040655).
- Known limits are stated in the `faces` comment, not built: one number of sides per game, no face names — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).

## Found

- A seated player always has `leave` offered, so an empty `offered` with `as_of` set means a viewer with no seat who may not sit (or a guard) — [tableplay view.go at v0.283.8](https://github.com/KirkDiggler/rpg-toolkit/blob/rulebooks/dnd5e/v0.283.8/rulebooks/dnd5e/tableplay/view.go).

## Mistaken

- none observed — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).
