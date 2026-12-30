# Run — 2026-12-29 — Personal disclosures

## Shipped

- Proposed additive v1alpha3 testimony, owner profile, prompt and private experience bodies, with no runtime or command changes — [PR #493](https://github.com/KirkDiggler/rpg-api-protos/pull/493).

## Decided

- KirkDiggler chose to preserve deliberate private looks even without a mutation, excluding passive refreshes and retries because a player can learn something without taking anything — [disclosure rule](https://github.com/KirkDiggler/rpg-api-protos/blob/6511d47/docs/architecture/components/personal-story-service.md#deliberate-disclosure-versus-a-refresh).
- Keep a displayed choice historical by indexing the last disclosed menu, not by retaining the executable declaration — [scene contract](https://github.com/KirkDiggler/rpg-api-protos/blob/6511d47/dnd5e/api/session/v1alpha3/scene.proto#L134-L219).

## Found

- The earlier sound testimony required a hop count but held voices can differ by loudness without reporting distance; an attack attempt also leaves independent deed testimony — [world contract](https://github.com/KirkDiggler/rpg-api-protos/pull/493/files).

## Mistaken

- Treating the existing event catalog as the entire disclosure surface missed private reads and seated advancement — [investigation](https://github.com/KirkDiggler/rpg-project/issues/1924).
