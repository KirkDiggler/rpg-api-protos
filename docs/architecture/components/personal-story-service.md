---
name: Personal StoryService v1alpha3
description: One recipient's checkpoint and ordered, replayable Story contract
updated: 2026-12-29
confidence: contract proposal — runtime and consumer adoption unverified
---

# Personal StoryService v1alpha3

[PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492) introduced
`dnd5e.api.session.v1alpha3.StoryService` as the contract follow-up to
[rpg-project#1924](https://github.com/KirkDiggler/rpg-project/issues/1924).
It is separate from v1alpha2 Story and the developer-facing Record service.
The North Star is one player's checkpoint plus subsequent ordered Story
capturing that player's whole experience, not NPC machine internals. Those
internals belong only in the developer Record. A disclosed question, historical
budget, or other Story fact does not grant current command permission.

## Files and RPCs

The v1alpha3 package separates the service, checkpoint, `StoryEvent` envelope,
world, character, scene and experience contracts into `story_service.proto`,
`checkpoint.proto`, `story_event.proto`, `world.proto`, `character.proto`,
`scene.proto` and `experience.proto`.

| RPC | Purpose |
|---|---|
| `GetCheckpoint` | Atomically pair the present personal sheet and its complete Story boundary for the requested member. |
| `GetStory` | Page complete ordered deliveries forward after a boundary, or report a gap. |
| `StreamEvents` | Catch up forward after a boundary and then stream live; lag and gaps are distinct. |

The checkpoint's `member_id` identifies its seat. `delivery_id` groups adjacent
Story events into an atomic delivery ending at `end_of_delivery`; `action_id`
correlates an action and is not a cursor. `world_tick` is world time, not a
delivery sequence. A reader validates and applies a whole delivery before
committing its boundary; an interrupted delivery is discarded and retried from
the last complete boundary. Disclosed cues remain ordered even when no sheet
value changes; silent gestures can be experienced and sustained posture is a
separate state. Relayed observations are not automatically the recipient's own
knowledge.

`GetCheckpoint` reads the present only. A gap has no far-side cursor or
historical checkpoint: it must be surfaced, never silently repaired by appending
retained events or inventing results. A fresh checkpoint restores present state
but does not replay the missing interval; retained events between that interval
and the present checkpoint are not recoverable by that reader. Replay from the
start for a fresh consumer after a gap is outside this contract. Faithful replay
requires a suitable already-held sheet and an uninterrupted supported history.

## Deliberate disclosure versus a refresh

A player who looks inside a body and takes nothing still learned something.
`LootInspection`, `VendorDisplay` and `TableChoicesShown` are private
occurrences, not changes to inventory, ownership, table state or live permissions.
A second intentional inspection is a second occurrence even if it yields the
same empty list. Retrying the first request, prefetching a panel, or polling
for changes does not create a new inspection. A completed trade can disclose
both a `TradeReceipt` and updated stock; neither changes the character sheet.

The producer must distinguish intent and retries before capture. Response
equality, timestamp proximity and repeated RPCs cannot do that. A disclosure
records the authorized answer as given, not whether a client rendered it or a
human read it. The Story service does not introduce a write on a read RPC.
No occurrence here authorizes acting on an old price or a historical option.

## Other replay distinctions

- The owner's profile is independent from XP, HP and remaining movement. A
  seated level-up can change several of these together. The producer must
  supply each changed unit; an older absent profile is not a level-zero hero.
- An offer's display is separate from its identity and from what was paid.
  The selected index refers to the last displayed list before closing, even
  if the question was replaced. Never correlate by a live declaration ID.
- The walker can be told why a route stopped even if no step succeeded. A
  witness need not hear the explanation.
- A strike's outcome is not the witness's remembered attempt. File masked
  testimony separately, without identities in a hidden key. A remembered
  shout and a normal voice can coexist without disclosing distance or speaker.

## Read migration and status

The personal sheet is intended to replace the personal state currently read via
v1alpha1 `GetKnowledge`, `GetView`, `GetAtlas`, `GetRoster` and `GetWhere` for
migrated consumers. These reads remain until their consumers migrate; this
proposal does not remove them or claim all live-only authority moves to Story.
A coordinated consumer cut is needed rather than two permanent shapes for the
same fact.

This is a proto contract proposal, not a producer, API handler, renderer or
runtime migration. It does not prove atomic capture, recipient disclosure,
ordered replay or recovery in the running stack. Bindings are CI-owned; there
is nothing to playtest until the producer and consumers exist.
