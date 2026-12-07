---
name: AuthoringService
description: Dev-gated dungeon authoring surface — PutDungeon compiles a dungeon file and answers with the same GetAtlasResponse the game plays from; GetDungeon hands the stored file back verbatim; ListScenarios and ListWeapons hand the builder the rulebook's own vocabulary
updated: 2026-09-16
confidence: high for the contract — verified by buf lint/format/breaking and generated Go/TypeScript compilation; no consumer yet (rpg-api A and rpg-dnd5e-web W of the same plan are the next legs)
---

# AuthoringService

Own subpackage `dnd5e/api/authoring/v1alpha1`, defined in
`dnd5e/api/authoring/v1alpha1/service.proto`. The seam of the in-game
dungeon builder (journey `rpg-project#169`, design+plan `rpg-project` PR
#255, slice `rpg-project#256`): write a world file, get back the world the
game will play.

## This is the second contract at this path — a replacement, not a revision

The first `AuthoringService` (rpg-api-protos#200, 2026-07-30) described the
room-chain dialect: `FloorPlan`, `door_row`, `start_column`, connector
columns, and an `archetype` that silently chose where the party stood. Its
only server was deleted with the old encounter module in rpg-api#801. Under
no-backcompat there was nothing left to stay compatible with, so on
2026-08-23 the file was rewritten outright — old messages gone, not
`reserved` (there is no wire to keep safe) — and `buf breaking` reports the
replace as expected. Carried on the `breaking-change-approved` label per
[breaking-change-workflow.md](../../how-to/breaking-change-workflow.md).

The one idea that survives is the transport decision from the first cut: a
malformed **request** is a gRPC status, a file that fails to **compile** is
a body.

## Shape

- 1 service, 4 RPCs, 12 messages, 1 enum. Imports
  `dnd5e/api/session/v1alpha1/service.proto` for `GetAtlasResponse` — the
  only cross-package dependency, and the point of the design.

| RPC | Purpose |
|---|---|
| `PutDungeon` | Compiles a dungeon file and, unless `validate_only`, stores it under its key. Either way answers with the compiled atlas. Gated server-side by `RPG_AUTHORING_ENABLED` (Unimplemented when off) |
| `GetDungeon` | Returns the stored file for a key, verbatim. `NotFound` for an unknown key. Ungated — reading content mutates nothing |
| `ListScenarios` | Every scenario a dungeon may be bound to, and the form each one needs filled in. Ungated, for `GetDungeon`'s reason |
| `ListWeapons` | Every weapon the rulebook can arm a placed monster with, for the builder's action palette. Ungated, for `GetDungeon`'s reason |
| `GetMachineWords` | Every word a behaviour machine's step may use (beats, conditions, acts, comparisons), with where each is allowed and its labels and sentence templates, mirroring the engine's published table (`encounter.MachineWords()`) for the engine version the server runs. No file argument. Ungated, for `GetDungeon`'s reason (rpg-project#997) |

```proto
message PutDungeonRequest  { string key = 1; string yaml = 2; bool validate_only = 3; }
message PutDungeonResponse {
  repeated FieldError errors = 1;                         // empty ⇒ compiled, atlas set
  dnd5e.api.session.v1alpha1.GetAtlasResponse atlas = 2;  // the same message the game plays from
  ReadBack read_back = 3;
  string content_hash = 4;                                // empty unless compiled
}
message FieldError { string path = 1; string message = 2; }   // "regions[1].cells[0][3]", "walls[3]", "start"
message GetDungeonRequest  { string key = 1; }
message GetDungeonResponse { string yaml = 1; string content_hash = 2; }  // verbatim text; hash empty when it no longer compiles

message ListScenariosRequest  {}
message ListScenariosResponse { repeated ScenarioDescriptor scenarios = 1; }
message ScenarioDescriptor    { string id = 1; string name = 2; repeated ScenarioField fields = 3; }
message ScenarioField         { string key = 1; string label = 2; FieldType type = 3; string kind = 4; string guidance = 5; }
enum FieldType { FIELD_TYPE_UNSPECIFIED = 0; FIELD_TYPE_ENTITY_REF = 1; FIELD_TYPE_CHECK = 2; }

message ListWeaponsRequest  {}
message ListWeaponsResponse { repeated WeaponDescriptor weapons = 1; }
message WeaponDescriptor    { string ref = 1; string name = 2; bool ranged = 3; string category = 4; }

message GetMachineWordsRequest  {}
message GetMachineWordsResponse {
  string encounter_version = 1;                // the engine module version the words are for
  repeated MachineBeatWord beats = 2;
  repeated MachineConditionWord conditions = 3;
  repeated MachineActWord acts = 4;
  repeated MachineOpWord ops = 5;
  repeated MachineWhoWord who_words = 6;     // who takes a note, whom it is about, whom a read asks
}
```

`ReadBackConnection` carries `is` (5), `op` (6), `negated` (7) and `at` (8) on a
connection of kind `condition`: the value a machine step's condition compares,
its comparison where not equality, whether the step needs it false, and where
it sits in the step's `when` (rpg-project#997).

There is no `DeleteDungeon`. Not now: nothing in the builder's first loop
(draw, validate, save, play, reopen) deletes.

## The atlas is the response — the builder has no second geometry

`PutDungeon` answers with `dnd5e.api.session.v1alpha1.GetAtlasResponse`,
not a builder-shaped projection. The builder draws what `PutDungeon`
returns, and what `PutDungeon` returns is what `GetAtlas` will return once
a session starts on that file: one message type, one producer, one
geometry. The first cut's `FloorPlan` was a second projection of the world
that had to be kept in step with the atlas by hand, and the moment the two
disagreed the builder was lying. Returning the atlas itself leaves nothing
to keep in step. Regions and lighting reach the builder the same way every
other world fact does — on the atlas
([session-service.md](session-service.md), "The Atlas").

## Error transport

- **Malformed request** — `key` outside `[a-z0-9-]`, or `key` not equal to
  the YAML's own `key:` line — is gRPC `InvalidArgument`, no body. A
  request that could not name its target has no meaningful atlas or error
  list, and a non-OK status never delivers a body anyway.
- **Well-formed request, file does not compile** — gRPC `OK` with `errors`
  populated and `atlas` unset. The builder's inline-error path: the author
  needs the list, not a status code. Every problem the compiler found comes
  back at once, each with the YAML path it is about.
- **Compiled** — `errors` empty, `atlas` set, and (unless `validate_only`)
  the file stored under its key. There is no `bool success`: an empty error
  list *is* success, and a flag that could disagree with it would be a
  second source of truth.
- `validate_only` affects persistence only, and **never refuses a
  half-drawn map** — a file with no start cell comes back as an error on
  `start`, not as a status. The author is in the middle of drawing.
- Gate off — `Unimplemented`; the RPC is not registered. This is how a
  client tells "authoring is off" from "server unreachable".

## Verbatim text

`PutDungeonRequest.yaml` is compiled and stored exactly as sent;
`GetDungeonResponse.yaml` is exactly that UTF-8 text back. The server never
re-marshals: an author reopening a map gets their comments, ordering and
spacing, not the server's opinion of the file.

## The registry RPCs hand over the rulebook's words, not the builder's

`ListScenarios` and `ListWeapons` exist for one reason: the rulebook owns the
vocabulary and the builder must not hold a copy of it. A web client carrying
its own list of scenarios, or of weapon names, would need a release before an
author could reach something the server's rulebook already has — and the day
the two lists disagreed, the palette would be offering a chip that writes a
file the compiler refuses.

Both are ungated for `GetDungeon`'s reason: they read a registry and mutate
nothing. Both take an empty request and none are coming — the set is a
property of the **server's rulebook build**, not of any one dungeon, so there
is nothing to scope it by, and a builder with nothing drawn yet still needs
the list to show what a map or a monster could become.

### `ScenarioDescriptor` is content, translated verbatim

Each scenario package in the rulebook exports its own descriptor — the field
keys its `New(cfg)` validates and the refusal words that constructor would use
— and `rpg-api` copies it onto the wire without interpreting it. Nothing on
the server path learns what a captain is or what winning means. That is why
there is no `recover_the_artifact` message here and never will be: a typed
message per scenario would put the rulebook's vocabulary in this contract, and
every new scenario would then need a proto change, an `rpg-api` change and a
web change before an author could use it.

`ScenarioField.kind` is an open string for the same reason, while `FieldType`
beside it is a closed enum: the set of **widget shapes** is the builder's own
vocabulary and grows only when the builder learns to render something new,
while the set of **things a widget can point at** is content and grows with the
rulebook.

### `content_hash`: is this run of what is open now?

`PutDungeonResponse.content_hash` (4) and `GetDungeonResponse.content_hash`
(2) carry the engine's hash of the compiled form (rpg-project#1001): the
value a run launched from that content records on its `scene_content` beat,
so a client can say whether a saved run was a run of the dungeon open in the
studio. It is engine-release-specific; compare only under one
`encounter_version`. It sits on the responses, not inside `ReadBack`, because
a save and a refused file carry no read-back. `ListDungeons` carries none: a
world record is listed without compiling it, so a hash there would be a
compile per entry on every list, or a stored hash gone stale at the next
engine release.

### `GetMachineWords` is the engine's table, translated verbatim

The machine words belong to the engine version, not to a file, so the read
takes no argument and a studio has its beat and condition dropdowns before any
file compiles; a field on the validate-only read-back would ride every check
and arrive only after a file compiled. Each message mirrors the Go published
view field for field (`BeatWord`, `ConditionWord`, `ActWord`, `OpWord`);
open words (`open`, `kind`) are strings for `ReadBackStatement.kind`'s reason.
Label templates carry the client-filled slots {id}, {value}, {n}, {op};
sentence templates also carry slots only the read-back fills.
Every word also says where it is written (`MachineWritten`: the step part,
the key, the field) and what it takes (`MachineArg`, in order: where each
goes, what it names, its kind), so a client builds any word with no code of
its own per word. Closed sets are documented open strings, not enums: the
engine grows them.

A sender's moments (rpg-project#1583) are beats of the same table:
`MachineBeatWord.sender` names who lands the moment (empty for the world's) and
`MachineBeatWord.step_stands` says what "no answer" means for it, mirroring
`BeatWord.Sender` and `BeatWord.StepStands` from `MachineWordsWith(senders)`.
Both are additive fields; a client that reads neither sees the world's table as
before.

Four wire names differ from the engine's Go names, because a wire name is
forever and must survive every target language: `ReadBackConnection.negated`
(Go `Not`), `MachineWritten.part` (`In`), `MachineArg.default_value`
(`Default`) and `MachineBeatWord.names_someone` (`Names`, a bool, kept apart
from `MachineArg.names`, a string). The api's mapper bridges them.

### `WeaponDescriptor` carries the ref the author writes

Design `rpg-project#448`. A dungeon file's placement names its actions in
order — `actions: [dnd5e:weapons:scimitar, dnd5e:weapons:shortbow]` — and the
palette emits `WeaponDescriptor.ref` **verbatim** into that list. `name` is the
chip's label, `ranged` is the server's answer to the one question a
"ranged / melee / both" filter asks, and `category` is the rulebook's own word
(`simple-melee`, `martial-ranged`, …) for grouping and for showing, opaque and
never branched on.

Two shape decisions worth keeping:

- **`ref` is a string, not this repo's `dnd5e.api.v1alpha2.weapons.Weapon`
  enum.** That enum is generated 1-to-1 from the toolkit registry, so a
  rulebook that grew a weapon would need a regeneration, a proto release and a
  web release before an author could reach it — the coupling this RPC exists
  to remove. And the enum names the weapon without naming its ref: a client
  holding `WEAPON_SHORTBOW` would have to rebuild `"dnd5e:weapons:" +
  "shortbow"` to write the file, and a client that reconstructs an id will
  eventually reconstruct it wrong. The enum keeps its own job — typed weapon
  identity on the equipment wire — and this door hands over the string the
  file wants.
- **No damage dice, no range, no properties.** The palette does not compute an
  attack; the toolkit assembles one at spawn from the wielding monster's own
  ability scores and proficiency, which is why a skeleton shortbow and a goblin
  shortbow are the same weapon. Numbers here would be a second copy of the
  rulebook's, lying the moment they disagreed.

`ranged` is not derived by the client from `category`. The category word fuses
the proficiency tier and the melee/ranged split today, and a client that took
that as license to split it apart would be holding the rulebook's vocabulary
again; the bool is the rulebook's own predicate, answered server-side.

## Live consumers

None at merge time. `rpg-api` (plan section A: the content registry, the
RPCs, the key) and `rpg-dnd5e-web` (section W: `/author` on the atlas)
are the next legs of the same plan
(`rpg-project/ideas/dungeon-builder/plan.md`).

## Design notes

- **`ListDungeons` stays on `LobbyService`**, ungated — a picker needs it
  with authoring off. `StartEncounterRequest.dungeon_key` is honoured:
  unknown key is `NotFound`, never the default tomb.
- **`validate_only` over a sibling `Preview` RPC** — one RPC, one message
  pair, a bool; the flag reads naturally at the call site.
- **No hand-written tests.** Per the repo rule, the evidence for this
  contract is `buf lint`, `buf format`, `buf breaking` and generation
  compiling; the old `tests/regions` suite against `FloorPlan` was deleted
  with the dialect it tested.
