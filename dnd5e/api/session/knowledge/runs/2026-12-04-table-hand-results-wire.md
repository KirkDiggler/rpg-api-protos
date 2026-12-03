# Run — 2026-12-04 — Table games S11 R2 the hand result on the wire

Slice R2 of [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513) of story [rpg-project#1458](https://github.com/KirkDiggler/rpg-project/issues/1458). Base: `rpg-api-protos` `main` at [`5dfad30`](https://github.com/KirkDiggler/rpg-api-protos/commit/5dfad30).

## Shipped

- `GameTable.last_hand = 10` and `GameTable.past_hands = 11`, with `TableHandResult`, `TableResultSeat` and `TablePayment` in `table.proto` — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).

## Decided

- The lead's `HandResult` is named `TableHandResult`, to match the file's `Table*` prefix in a package where every message name is shared — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).
- `past_hands` is on a table read only; a step's table never carries it, so a step stays small (D4) — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).
- No new step kind: `paid`, `settled`, `voided` and `button` already mark the moment — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).

## Found

- `GameTable` used fields 1 to 9 with nothing reserved, so 10 and 11 were the next free numbers at `5dfad30` — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).

## Mistaken

- none observed — [rpg-project#1513](https://github.com/KirkDiggler/rpg-project/issues/1513).
