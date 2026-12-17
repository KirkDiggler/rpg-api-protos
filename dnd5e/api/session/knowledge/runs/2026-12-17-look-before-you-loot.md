# Run — 2026-12-17 — Look before you loot on the wire

Slice [rpg-project#1851](https://github.com/KirkDiggler/rpg-project/issues/1851) of [Loot is the one call](https://github.com/KirkDiggler/rpg-project/issues/1824). Base: `rpg-api-protos` `main` at [`b000a6f`](https://github.com/KirkDiggler/rpg-api-protos/commit/b000a6fa85fd039cd43f7e09c59621e085b57e0d).

## Shipped

- Session v1alpha1 adds `GetLoot` and `LootRequest.leave = 5`; `LootResponse` still carries only save and delivery reports — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1851).
- `LootAct.from` names a downed member or looted placement, and both `AtlasPlacedProp.lootable` comments distinguish member knowledge from fixed layout — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1851).

## Decided

- The read may be made off turn and is private to the looker; it lists no carried secrets, and it does not change the public loot act or the offer on every body — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1851).
- Only item ids can be left; held props move whole, an unknown id is ignored, and an empty leave list keeps the existing take-all behavior — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1851).
- The “look first” sentence stays in both P3 paragraphs because they explain why Loot is still offered on every body and its acknowledgement still says nothing about what moved; the P5 paragraph instead distinguishes privately previewed props from engine-internal intel — [independent review](https://github.com/KirkDiggler/rpg-api-protos/pull/487#pullrequestreview-6387330777).

## Found

- The base has the expected four `LootRequest` fields and no `GetLoot` RPC; `LootItem` is free in the session package — [base check](https://github.com/KirkDiggler/rpg-project/issues/1851#issuecomment-7799224624).

## Mistaken

- None observed — [wire slice](https://github.com/KirkDiggler/rpg-project/issues/1851).
