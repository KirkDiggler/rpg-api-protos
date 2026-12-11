# Run — 2026-12-12 — A save is a row of its own, the wire

Slice [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748) of the lane [rpg-project#1670](https://github.com/KirkDiggler/rpg-project/issues/1670). Base: `rpg-api-protos` `main` at [`c90f9e9`](https://github.com/KirkDiggler/rpg-api-protos/commit/c90f9e9123d44c075a2d1c2a4c627f2fb161bed5).

## Shipped

- `SaveResult save = 45` in `Act.body`, with `SaveResult` and its `source` comments made true for both uses — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).
- The "A save is a row of its own" section and the list of the act stream's body kinds in `docs/architecture/components/session-service.md` — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).

## Decided

- A saving throw that stands alone is a row of its own, `SaveResult save = 45`; options: keep it a `CastAct` and fill the saver in as the caster; because: a save is not a cast, and a save has one account of one roll — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).

## Found

- The architecture page listed the body kinds of an `Act` nowhere; the section lists all of them from `act.proto` at `c90f9e9` — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).
- `SaveResult` is referenced only in `act.proto` (the message and `ActivateAct.saves`) at `c90f9e9` — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).

## Mistaken

- none observed — [rpg-project#1748](https://github.com/KirkDiggler/rpg-project/issues/1748).
