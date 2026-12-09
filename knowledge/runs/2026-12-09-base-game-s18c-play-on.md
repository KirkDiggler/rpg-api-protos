# Run — 2026-12-09 — base game S18c the wire knows the nudge

Slice [rpg-project#1635](https://github.com/KirkDiggler/rpg-project/issues/1635) of story [rpg-project#1605](https://github.com/KirkDiggler/rpg-project/issues/1605). Base: `rpg-api-protos` `main` at v0.1.310.

## Shipped

- `TABLE_MOVE_SEND_PLAY_ON = 11` on `TableMoveSend` (`dnd5e/api/session/v1alpha2/table.proto`): the offer of the nudge, carried with `TableMoveOffer.not_before`.
- `TableMoveRequest.move` arm `TablePlayOn play_on = 19` with the empty `message TablePlayOn {}` (`dnd5e/api/session/v1alpha1/service.proto`).

## Decided

- Numbers are the next free: enum 11 (last was TURN = 10), arm 19 (last was turn = 18); nothing reserved in either.
- The brief names no step kind for a guard's cup being down, so none was added.
- `TablePlayOn` carries no fields; sent when nothing is due it is not refused and changes nothing.

## Found

- The brief's path says `TableMoveRequest` is in `session/v1alpha1/service.proto`, which is right; `TableMoveSend` is in `session/v1alpha2/table.proto`.
- `make test` exit 0 (lint, format, new-file policy, `buf breaking` against main: no output, no breaks); `make generate` exit 0, and generated code is not committed.

## Mistaken

- none observed.

— mini-game agent (sonnet), on behalf of KirkDiggler
