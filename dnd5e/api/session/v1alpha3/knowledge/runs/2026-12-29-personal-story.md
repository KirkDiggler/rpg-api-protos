# Run — 2026-12-29 — Personal Story contract

Follow-up to [rpg-project#1924](https://github.com/KirkDiggler/rpg-project/issues/1924). Base: [main at bfad9e6](https://github.com/KirkDiggler/rpg-api-protos/commit/bfad9e6d5c95e7cd5f1b6d9112f600d51db068d1).

## Shipped

- Proposed a personal checkpoint, typed Acts and paged and streaming delivery; no runtime changes — [PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492).

## Decided

- KirkDiggler chose v1alpha3 on 2026-12-29 because the guarantee that a recipient can apply each result is stronger than compatibility with existing notices — [Story service](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/story_service.proto).
- KirkDiggler chose typed results and complete sight replacements on 2026-12-29 because a remembered subject can become unplaced without another loss of sight — [world contract](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/world.proto#L149-L173).
- The team separated ordered cues from state ownership because an experience can matter without mutating a sheet — [experience contract at the initial draft](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/experience.proto).
- The team chose full atlas replacement because complete recipient-permitted geometry has unambiguous application, including wall openings; this trades bandwidth and was not benchmarked — [PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492).
- The team chose a historical budget display because playback must preserve a reaction changing 1 → 0 → 1 within one command. It is never permission to act: live declarations remain authoritative, consistent with [toolkit ADR-0042](https://github.com/KirkDiggler/rpg-toolkit/blob/da9ec1858ae1674aac1df39eb537091480fbb61b/docs/adr/0042-afford-answers-in-declarations-not-currencies.md) — [review finding](https://github.com/KirkDiggler/rpg-api-protos/pull/492#discussion_r5091432354).
- KirkDiggler approved the North Star on 2026-12-29: one player's checkpoint and subsequent ordered Story capture their entire experience, not NPC machine internals, which belong only in the developer Record — [PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492).
- The present-only checkpoint and forward Story do not offer a far side to an unreplayable hole; fresh replay from the start after such a gap is a non-goal because a present checkpoint cannot establish the missing history — [review](https://github.com/KirkDiggler/rpg-api-protos/pull/492#pullrequestreview-6551752945).

## Found

- A Stealth roll against a watcher does not supply the player's current sneaking toggle or watch zones — [view fields](https://github.com/KirkDiggler/rpg-api-protos/blob/bfad9e6d5c95e7cd5f1b6d9112f600d51db068d1/dnd5e/api/session/v1alpha1/service.proto#L1341-L1356).

## Mistaken

- Separately valid drafts assigned table answers and wake cuts twice; the combined schema check exposed the overlap and the first integration gave them one owner. The player-only revision then excluded wake-cut diagnostics altogether — [first integration](https://github.com/KirkDiggler/rpg-api-protos/blob/0d98ffe39578ebbc5de9c4053dd4b77ddbeb7064/dnd5e/api/session/v1alpha3/experience.proto#L50-L83).
