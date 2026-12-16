# Run — 2026-12-17 — Lootable on the wire

Slice [rpg-project#1840](https://github.com/KirkDiggler/rpg-project/issues/1840) of [Loot is the one call](https://github.com/KirkDiggler/rpg-project/issues/1824). Base: `rpg-api-protos` `main` at [`2ca23f4`](https://github.com/KirkDiggler/rpg-api-protos/commit/2ca23f43e0c258b3a58f1452daf4441440758f50).

## Shipped

- Both session versions carry `bool lootable = 7` on `AtlasPlacedProp`; `LootRequest.target` documents both kinds of ID and the unseen-placement `NOT_FOUND` refusal without changing its fields — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1840).

## Decided

- The bool says only whether Loot can be tried, not what the placement is or holds; the client learns of a lootable placement through `PropSighting` rather than the fixed `placed` list — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1840).

## Found

- Both messages already use field 6 for `cells`, making 7 the next free number; the play client's `origin/main` pins `v0.1.207` while `origin/dev` pins `v0.1.318` — [base check](https://github.com/KirkDiggler/rpg-project/issues/1840#issuecomment-7785223349).

## Mistaken

- None observed — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1840).
