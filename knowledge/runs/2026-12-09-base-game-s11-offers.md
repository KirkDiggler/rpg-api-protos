# Run — 2026-12-09 — base game S11 offers on the wire

Slice [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619) of story [rpg-project#1605](https://github.com/KirkDiggler/rpg-project/issues/1605). Base: `rpg-api-protos` `main` at [`c4bc249`](https://github.com/KirkDiggler/rpg-api-protos/commit/c4bc249).

## Shipped

- `TableMoveOffer` (fields 1-8), `TableOffers{moves = 1}`, `GameTable.offers = 13` (type `TableOffers`) and `GameTable.as_of = 14` in `dnd5e/api/session/v1alpha2/table.proto` — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).

## Decided

- Presence of `GameTable.offers` (a message) tells "this server does not say" (absent: client falls back, never reads it as no move) from "no move now" (present, no moves); `as_of` cannot be the signal because rpg-api ships `as_of` first and offers later, so a server would set `as_of` with no offers — lead's ruling on [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).
- Field 13 changed type (repeated `TableMoveOffer offered` to message `TableOffers offers`) before any release; nothing deployed reads it — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).
- Field numbers are the brief's (1-8, 13, 14; `TableOffers.moves` = 1); none were taken or reserved — [rests-on comment](https://github.com/KirkDiggler/rpg-project/issues/1619#issuecomment-7526040655).
- Known limits are stated in the `faces` comment, not built: one number of sides per game, no face names — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).

## Found

- A seated player always has `leave` offered, so a present `offers` with no moves means a viewer with no seat who may not sit (or a guard) — [tableplay view.go at v0.283.8](https://github.com/KirkDiggler/rpg-toolkit/blob/rulebooks/dnd5e/v0.283.8/rulebooks/dnd5e/tableplay/view.go).

## Mistaken

- none observed — [rpg-project#1619](https://github.com/KirkDiggler/rpg-project/issues/1619).
