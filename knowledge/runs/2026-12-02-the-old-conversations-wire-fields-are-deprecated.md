# Run — 2026-12-02 — retire the old conversation R4 the wire fields are deprecated

Slice [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398) of story [rpg-project#989](https://github.com/KirkDiggler/rpg-project/issues/989). Base: `rpg-api-protos` `main` at [`d00bfe7`](https://github.com/KirkDiggler/rpg-api-protos/commit/d00bfe7).

## Shipped

- Nine fields, one enum value and two messages marked deprecated, nothing removed or renumbered — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
- Comments that name the old way reworded on the option revisions, `InteractRequest`, `RelocateAct.cause`, the who-words, `SpeakRequest.revision`, `InteractRequest.revision`, the `RelocateAct` message comment and the `InteractOption` header — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Decided

- A deprecated field's comment is one sentence: what it was, that nothing sets it since rpg-project#989, and that a client must not read it — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
- No `reserved` statement is added, because nothing is removed — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Found

- The `SpeakRequest.revision` and `InteractRequest.revision` comments still described an interaction's revision, and Design 4 did not list them; the amendment answered the gap and `SpeakRequest.revision` now says what `SpeakOption.revision` says, and `InteractRequest.revision` says only that the client echoes `InteractOption.revision` verbatim, that a thing done on a prop is offered at revision 0 and that no stale check is made on it (amendment 3 corrected the first wording) — [amendment](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325989374), [amendment 3](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7326166900), [gap](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325956701).
- The `RelocateAct` message comment gave an arrest as its example; the amendment answered the gap and the example was first worded as a status that moves the one who has it, which is false of the engine, and amendment 2 corrected it to a line's row that relocates, a passage say (no issue number), in the message comment and in `RelocateAct.cause`; two comment lines past the width were wrapped — [amendment 2](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7326103728), [gap](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325957504).
- The `InteractOption` header comment said a thing "holds a conversation, waits on a roll"; found by the F2 re-grep the amendment asked for and reworded — [amendment](https://github.com/KirkDiggler/rpg-project/issues/1398#issuecomment-7325989374).
- `deprecated = true` lines across the three files went from 20 to 32 — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).

## Mistaken

- none observed — [rpg-project#1398](https://github.com/KirkDiggler/rpg-project/issues/1398).
