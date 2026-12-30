# Run — 2026-12-30 — Player bodies S2

[Contract #1974](https://github.com/KirkDiggler/rpg-project/issues/1974) of [Player bodies #1971](https://github.com/KirkDiggler/rpg-project/issues/1971). Base: `main` at [`bf4bd91`](https://github.com/KirkDiggler/rpg-api-protos/commit/bf4bd91).

## Shipped

- The character and public roster envelopes carry an additive body reference — [S2](https://github.com/KirkDiggler/rpg-project/issues/1974).

## Decided

- Empty means use the existing body, so old saves and callers need no migration. Keep provider vocabulary out of the messages — [sheet contract](https://github.com/KirkDiggler/rpg-toolkit/pull/3165).

## Found

- The v1alpha3 observation embeds the public customization message. It needs no duplicate body field — [world contract](https://github.com/KirkDiggler/rpg-api-protos/blob/bf4bd91/dnd5e/api/session/v1alpha3/world.proto).

## Mistaken

- None observed — [scope](https://github.com/KirkDiggler/rpg-project/issues/1974).
