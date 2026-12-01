# Run — 2026-12-02 — retire the old conversation R4 the wire fields are deprecated

Slice [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398) of story [rpg-project#989](https://github.com/KirkDiggler/rpg-project/issues/989). Base: `rpg-api-protos` `main` at [`d00bfe7`](https://github.com/KirkDiggler/rpg-api-protos/commit/d00bfe7).

## Shipped

- Nine fields, one enum value and two messages marked deprecated, nothing removed or renumbered — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
- Comments that name the old way reworded on the option revisions, `InteractRequest`, `RelocateAct.cause` and the who-words — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Decided

- A deprecated field's comment is one sentence: what it was, that nothing sets it since rpg-project#989, and that a client must not read it — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
- No `reserved` statement is added, because nothing is removed — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Found

- The `SpeakRequest.revision` and `InteractRequest.revision` comments still describe an interaction's revision, and Design 4 does not list them; left untouched — [gap](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325956701).
- The `RelocateAct` message comment still gives an arrest as its example, and Design 4 does not list it; left untouched — [gap](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325957504).
- `deprecated = true` lines across the three files went from 20 to 32 — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Mistaken

- none observed — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
