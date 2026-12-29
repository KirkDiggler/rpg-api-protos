# Run — 2026-12-29 — Personal Story contract

Follow-up to [rpg-project#1924](https://github.com/KirkDiggler/rpg-project/issues/1924). Base: [main at bfad9e6](https://github.com/KirkDiggler/rpg-api-protos/commit/bfad9e6d5c95e7cd5f1b6d9112f600d51db068d1).

## Shipped

- Proposed a personal checkpoint, typed Acts and paged and streaming delivery; no runtime changes — [PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492).

## Decided

- KirkDiggler chose v1alpha3 on 2026-12-29 because the guarantee that a recipient can apply each result is stronger than compatibility with existing notices — [Story service](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/story_service.proto).
- KirkDiggler chose typed results and complete sight replacements on 2026-12-29 because a remembered subject can become unplaced without another loss of sight — [world contract](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/world.proto#L149-L173).
- Separate ordered cues from state ownership because an experience can matter without mutating a sheet — [experience contract](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/experience.proto).

## Found

- A Stealth roll against a watcher does not supply the player's current sneaking toggle or watch zones — [view fields](https://github.com/KirkDiggler/rpg-api-protos/blob/bfad9e6d5c95e7cd5f1b6d9112f600d51db068d1/dnd5e/api/session/v1alpha1/service.proto#L1341-L1356).

## Mistaken

- Separately valid drafts assigned table answers and wake cuts twice; the combined schema check exposed the overlap and the final draft gives them one owner — [experience bodies](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/experience.proto#L50-L83).
