---
name: rpg-api-protos status
description: Where we are with the proto contracts — active work, recently landed, paused, known rough edges, per-service confidence
updated: 2026-10-22
confidence: medium — seeded from `git log` since 2025-12, open PRs, and grep across rpg-api / rpg-dnd5e-web; needs Kirk's correction pass
---

# rpg-api-protos: Where We Are

This is a living doc. Edit it in the same PR that invalidates a line. Don't
let it rot.

The contract layer between `rpg-api` (Go) and `rpg-dnd5e-web` (TypeScript via
Connect-ES). When a proto change lands here, it ripples to both consumers; when
shape and consumer drift, it shows up here as a "rough edge."

## Active work

- **Personal Story v1alpha3** ([PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492),
  [rpg-project#1924](https://github.com/KirkDiggler/rpg-project/issues/1924)) —
  contract proposal only: a present personal checkpoint plus ordered Story for
  one player's experience; no producer, client or runtime proof. Its sheet is
  intended to replace the personal reads `GetKnowledge`, `GetView`, `GetAtlas`,
  `GetRoster` and `GetWhere` for migrated consumers; the v1alpha1 reads stay
  until those consumers migrate. Story is forward from a valid boundary; after
  an unreplayable gap a present checkpoint does not recover the skipped past.
  See [Personal StoryService](architecture/components/personal-story-service.md).

- **The v1 event stream is deleted (rpg-project#631, E5c c2)** —
  `SessionService.StreamEvents` and `GetStory` leave
  `dnd5e/api/session/v1alpha1`, with `StreamEventsRequest`,
  `GetStoryRequest`, `GetStoryResponse`, `Event`, `EventKind`, the 60 body
  messages only `Event` reached, and `PlacementKind` (only `Arrived` used it).
  This is a deliberate break under the alpha-package rule, carried by the
  `breaking-change-approved` label. The roll trace (`RollCalculation`,
  `RollComponent`, `RollSource`, `DiceTrace`, `DiceReroll`, `DiceKeep`,
  `KeepRule`) stays in `events.proto` because v1 verb responses still carry
  it, and `StructuralWallOpeningsReplacement` stays in `types.proto` because
  the web reads it as its reveal-patch type. The act stream on v1alpha2
  `StoryService` remains the live client Story while v1alpha3 is a contract
  proposal. Rough edge: the `seq`
  fields on v1 verb responses and `GetKnowledgeResponse` still describe the
  deleted per-recipient numbering; their producer leaves with the session's
  v1 cursor (rpg-project#631 c4).

- **The act stream, session v1alpha2 (rpg-project#630 / design
  ideas/event-stream)** — `StoryService` (`StreamEvents`, `GetStory`) beside
  `RecordService`, and the `Act` envelope: id, at, act, verb, family, segment,
  refused/refusal, and one typed body per family member (walk, attack, cast,
  activate, speak, death save, loot, hold, drop, door, equip, stay, sneak,
  rest, table answer, state, perception, clock). Shared `Party` and `Roll`
  (R17); the closed sets are enums (family, party kind, attack outcome, cast
  outcome, state kind, sense, clock mark, damage type). `act_geometry.proto`
  redefines the atlas geometry a perception act carries (R18). The recipient
  is the request's `member`, never an act field. An act's id is the id of the
  last record beat it folds (R31); acts sharing an id are one delivery unit,
  so the stream closes on lag and GetStory ends a page only between ids. A
  refused act keeps its id and carries no body (R22).
  Additive only: v1alpha1 and the record files are untouched.

- **The record stream, session v1alpha2 (rpg-project#628 / design
  ideas/event-stream)** — new package `dnd5e.api.session.v1alpha2` with
  `RecordService` (`StreamRecord`, `GetRecord`) and `RecordEvent` (id, at,
  act, beat, fields as `google.protobuf.Struct`). Not per recipient: every
  seated client receives the whole record before release (R13, R26). The id is
  a ULID-style ordering key, never a counter (R27); a subscriber that falls
  behind gets a final `lagged` message and catches up with GetRecord (R28); a
  resume from an id older than retention opens with a `restarted` message
  (R25). GetRecord pages by keyset on the id while `more` is true; a page is
  never unbounded.
  Additive only: v1alpha1 is untouched.

- **Room revelation and mutable observations (rpg-project#508 / design #509)** —
  GetKnowledge restores a coherent known atlas, latest view, own position/holdings
  and known public identities. ROOM_REVEALED supplies a full newly known fixed
  room using the existing RegionRevealed payload; internal LOS does not clip its
  floor/scenery. Mutable props and doors use GetView current/remembered testimony;
  Sighted.knowledge_changed signals a view refresh just like creature changes.
  No whole-atlas replacement event, DTO relocation or annotation cleanup.
  Existing fields/kinds stay; the legacy GetDoors RPC is deprecated. Provider
  persistence, authorization, appearance/source protection and browser recovery
  remain follow-on runtime acceptance. See
  [the contract](architecture/components/session-service.md#room-discovery-and-mutable-observations).

- **Presentation is content (rpg-project#479, 2026-09-19)** — additive on
  `GetAtlasResponse`: `dungeon_key = 15` names the authored dungeon the session
  was launched from, and `room_scene_json = 14` gains `[deprecated = true]`.
  What a room looks like remains World Builder content, not an encounter-owned
  rendering document. Individual knowledge adoption must deliver permitted
  appearance rather than let players fetch full source through GetDungeon.
  Source/appearance protection remains a provider adoption requirement. One string
  on the wire: no scene RPC and no scene DTO, so nothing on this contract models
  a visual scene. Empty `dungeon_key` means a session saved before the field
  existed and reads as *no authored scene*, never as an error. Tag 14 is burnt
  and the field is never removed; a producer that has dropped the presentation
  leaves it empty. **Merges first** — toolkit `encounter`, toolkit `session`,
  `rpg-api` and web follow in that order on pseudo-versions, and the wave is
  walked on the workshop room and one v2 dungeon before any of it merges. See
  [the contract](architecture/components/session-service.md#the-scene-is-served-by-key-not-by-the-encounter).

- **The `Stayed` beat (rpg-project#465, 2026-09-18)** — additive, from Kirk's
  walk: `EVENT_KIND_STAYED = 38` with `Stayed { member, cause, why }` at
  `Event.body` arm 44, appended when a creature's routed walk moves nobody
  because the ordered cell was unreachable or it already stood there. **The
  silence was costing a round** — the world clock charges one per driven
  creature whether or not anybody moves, and a walk that moved nobody used to
  narrate nothing, so the log could not tell a creature nobody asked from one
  that refused from one sent somewhere it could not reach. A beat rather than
  an error, because a creature with a wall at its back has obeyed. `cause` is
  the engine's ref string (`<module>:<type>:<id>`), which separates a creature
  under its own orders from one shoved, commanded or routed by a spell; `why`
  is the route's refusal phrase verbatim for the debug log, and **empty is the
  commonest answer** — the route had nowhere strictly nearer to offer. No cells
  on it: nothing moved, and the roster and atlas already say where it stands.
  Audience is everyone in the run, like `ARRIVED`. See
  [the contract](architecture/components/session-service.md#the-stayed-beat--a-routed-walk-that-moved-nobody).

- **The creature's table (rpg-project#465, 2026-09-18)** — additive on the
  v1alpha1 session surface: `AnswerWord` gains the time words `HOLD = 3`,
  `ATTACK = 4`, `TOWARD = 5`, `AWAY = 6`; `AnswerKey
  { UNSPECIFIED, INTIMIDATED, INTIMIDATE_FAILED, PERSUADED, PERSUADE_FAILED,
  TIME }` names which table the world rolled on; `Temper
  { UNSPECIFIED, NONE, SOLDIER, COWARD, AGGRESSIVE }` names the weight profile;
  `AnswerCandidate { entry, weight, percent, loaded }` carries one line of the
  loaded table; `Answered` gains `key = 10`, `candidates = 11`, `temper = 12`
  and deprecates `verb = 2` and `beaten = 3`; and `EVENT_KIND_TEMPERED = 35`
  arrives with `Tempered { member, temper, roll, of, faction }` at `Event.body`
  arm 41. The table is
  now rolled whenever a creature **has time**, not only when a social verb
  resolves against it, which is what `verb` plus `beaten` could not spell — the
  pair multiplied to exactly four keys and a time pick would have read as a
  threat that failed and never happened. Both stay filled for the four social
  keys and are never filled for `TIME`; neither is removed and neither number is
  reused. A creature's **temperament loads the die**, so `of` is the sum of
  `loaded` (`weight × percent`, undivided, hence hundredths of a weight) and the
  face grew two digits for every creature, tempered or not. `EVENT_KIND_TICK`
  is untouched and stays body-less. **`Temper` is an enum, not a string**, for
  the reason `AnswerWord` and `AnswerKey` are — the design seals the set at
  three words and says there is no fourth — and the multipliers stay off the
  wire as content; an untempered creature is `NONE`, never `SOLDIER` (they
  differ by provenance rather than arithmetic) and never `UNSPECIFIED` — having
  no temperament is a real answer, so it gets its own word and zero keeps its
  meaning as a producer defect, the shape `Slot` already uses with `SLOT_NONE`
  beside `SLOT_UNSPECIFIED`. A word the projecting build cannot name is a
  refusal, never a quiet demotion to `NONE`. `Tempered.faction` names
  **the die's entity** (rpg-project#463: every dice pool names the entity whose
  rule threw it); the mix is the faction's, so the faction threw it. Merges
  first — toolkit, `rpg-api` and web
  follow on pseudo-versions. See
  [the contract](architecture/components/session-service.md#the-creatures-table).

- **`Answered.fact` deprecated (rpg-project#458, 2026-09-17)** — **a fact never
  rides a broadcast beat** (Kirk's ruling). The field shipped one PR earlier as
  "the fact id taught"; a learned fact is **per-observer knowledge**, and
  `Answered` has one body delivered to an audience, so the field either tells a
  member something they never learned or stays empty in a way a member who
  *did* learn cannot distinguish from "no fact was taught". It now carries
  `[deprecated = true]`, `rpg-api` leaves it empty, and clients read it as
  absent. Not removed and **9 is burnt** — a number is never reused here. The
  only lawful road is a **per-viewer "what I know" projection**, which is **not
  built**; nothing was added to stand in for it. The engine still teaches the
  fact and `until` still reads it, and a resulting flip still arrives as
  `STANCE_CHANGED`, which is truth-grain and broadcast-safe. See
  [the contract](architecture/components/session-service.md#answeredfact-is-deprecated-and-never-filled).

- **The front room goblin (rpg-project#458, 2026-09-17)** — additive on the
  v1alpha1 session surface: `rpc Persuade` with `PersuadeRequest
  { session, member, target }` and `PersuadeResponse { paused, roll, saved,
  delivery }`, `VERB_PERSUADE = 9`, `EVENT_KIND_PERSUADED = 33` with
  `Persuaded { actor, target, dc, total, beaten }` at `Event.body` arm 39,
  `EVENT_KIND_ANSWERED = 34` with `Answered { creature, verb, beaten, roll, of,
  entry, word, say, fact }` at arm 40 (`fact` since deprecated, see above) and
  its `AnswerWord` enum (`FACT` and
  `FLEE` in that slice, joined by the four time words in the creature's table
  above — the design's `tell` collapsed into `FACT`, because a fact is an id
  and nothing else and there is no truth bit for a second word to set), and
  `Sighting.stance = 10`. Persuade is Intimidate field for field — **the
  response never duplicates the beat**, so the numbers live only on `Persuaded`
  — and is the first verb offered on the **world clock** as well as the turn
  clock (R3): the front room has no fight and therefore no turn. `Answered` is
  the design's second roll, the world picking one entry of the author's
  weighted table; R1 puts the die, the summed weights and the entry index on
  the beat for the debug log while the story shows the word and the creature's
  line. It is **not** the `React` verb, which is the D&D reaction — the beat
  was drafted as `Reacted` and renamed before merge so a body arm one letter
  from `VERB_REACT` could not be read as an opportunity attack. `Sighting.stance` is what THAT VIEWER
  believes, never the roster's truth, and nothing was added to
  `PublicMemberInfo`. Merges first — toolkit, `rpg-api` and web follow on
  pseudo-versions. See
  [the contract](architecture/components/session-service.md#the-front-room-goblin).

- **Intimidate, the first shenanigan (rpg-project#454, 2026-09-16)** — additive
  on the v1alpha1 session surface: `rpc Intimidate`, `IntimidateRequest
  { session, member, target }`, `IntimidateResponse { paused, roll,
  saved, delivery }`, `VERB_INTIMIDATE = 8`, and `EVENT_KIND_INTIMIDATED = 32`
  with the `Intimidated { actor, target, dc, total, beaten }` body at
  `Event.body` arm 38. The response is `UnlockResponse`'s shape pointed at a
  creature instead of a lock, but **not** its response shape: `beaten`, `total`
  and `dc` were cut, because the outcome of this verb is the beat on the log
  and **everyone reads it, the actor included**. A response repeating those
  numbers would be a second account of one throw. What survives is the offer
  window, which is the caller's alone and exists before any beat, plus the two
  S6 reports Unlock omits and every other mutating verb here keeps. Nothing
  anywhere says **what the threat did**: a beaten check lands a deed and the
  threatened creature's own mind decides what that is worth, so the outcome
  arrives as that creature's next turn and differs by monster. Merges first — the toolkit,
  `rpg-api` and web legs follow on pseudo-versions. See
  [the contract](architecture/components/session-service.md#intimidate).

- **The level-up wire contract (rpg-project#452, 2026-09-16)** — additive on
  v1alpha1 `CharacterService`: `Character.entitled_level` and
  `Character.next_level_threshold`, a read `GetNextLevel` and a write `LevelUp`,
  and `CHOICE_SOURCE_LEVEL_UP` marked `[deprecated = true]`. Experience stays
  **read-only over the wire** — no RPC writes it, deliberately, because the only
  consumer of a mutator would be the host and a host must not grant a game
  quantity. `GetNextLevel` returns the same `Choice` message creation renders,
  so the level-up screen is the creation choice renderer pointed at a delta with
  no class in it, and a level that asks nothing still has features, a hit die and
  pool deltas to confirm. Merges first — the toolkit, `rpg-api` and web legs
  follow on pseudo-versions. See
  [the contract](architecture/components/character-service.md#level-progression-2-rpcs).

- **A weapon list door for the dungeon builder palette (rpg-project#448,
  2026-09-16)** — additive `ListWeapons` on `AuthoringService`, with
  `WeaponDescriptor { ref, name, ranged, category }`. The palette writes
  `ref` verbatim into a placement's `actions:` list, so an author can arm one
  goblin archer with a scimitar as backup and the next with nothing but the
  bow, without touching Go. `ref` is a string rather than the generated
  `dnd5e.api.v1alpha2.weapons.Weapon` enum on purpose — a new weapon in the
  rulebook must not need a proto release before an author can reach it, and a
  client that rebuilt `"dnd5e:weapons:" + id` would eventually rebuild it
  wrong. No damage or range: the toolkit assembles the attack at spawn from
  the wielding monster's own scores. Merges first — a proto is a contract; the
  toolkit, `rpg-api` and web legs follow on pseudo-versions. See
  [the contract](architecture/components/authoring-service.md#weapondescriptor-carries-the-ref-the-author-writes).

- **Spare the Dying stabilization (session/v0.86.1, toolkit #1743)** — additive
  `ActivationResult.stabilized` reuses life-state/progress types and carries
  unchanged HP, source, and target in live events and Story. Private-sheet
  fields already suffice. API/browser acceptance and the proto release tag
  remain pending merge/publication; see [the adoption handoff](architecture/components/session-service.md#stabilization-results).

- **Paid cast misses on the session wire (session/v0.82.0)** — additive
  `EVENT_KIND_CAST_MISSED` and `CastMissed { actor, target, spell }` preserve
  the provider's per-target misses in live events and saved story. Mixed
  misses/effects retain cast target order; `CastResponse` stays unchanged.
  API mapping and web narration require subsequent released SDK adoption;
  see [the contract and adoption steps](architecture/components/session-service.md#paid-cast-misses).

- **Explicit Death Saves on the session wire (rpg-api-protos#277,
  session/v0.54.1, 2026-09-03)** — additive transcription of the released SDK:
  `VERB_DEATH_SAVE`, compiled `DeathSaveRef`, dedicated request/response RPC,
  session-owned `LifeState`, `DeathSaveProgress`, typed outcome/continuation,
  and whole-party `EVENT_KIND_DEATH_SAVE_ROLLED` body. `Participant.life_state`
  is explicit independently of optional progress; the authenticated-owner
  v1alpha2 `CharacterData` reuses the same types at tags 15/16. Remaining counts
  are provider-derived and no client threshold is exposed. Response and event
  share one authoritative roll and opaque generated `presentation_id`; the
  token contains no Story/global sequence, presentation retries retain the same
  result, and presentation `authority_seq` remains separate from every
  recipient-local event/response sequence. Proto/docs only; API and web
  adoption remain follow-on work.

- **World NPCs on the session wire (rpg-toolkit#1404/#1434, 2026-09-03)** —
  additive: `MemberKind` gained `MEMBER_KIND_WORLD`, and a new `Interact` RPC
  on `SessionService` reaches a placed non-combatant world NPC (a vendor,
  today) and reports identity plus resolved vendor stock
  (`VendorStockEntry`, mirroring the toolkit's `npcs.StockEntryView`).
  Deliberately narrow: no `PlaceNPC` RPC (placement is authored dungeon
  content, resolved server-side the same way monster `Spawn` already is —
  see `docs/architecture/components/session-service.md`), no prices, no
  buy/sell (`rpg-toolkit#1275`, open), no hostile/disposition NPCs (a hard
  toolkit-side architectural exclusion, not a policy default). Landed only
  after two rounds of catching wrong assumptions: an earlier attempt
  (rpg-api-protos#268, closed) built the same feature against the dead
  `v1alpha2.encounter.Interact` before `EncounterService`'s retirement was
  documented (see rpg-api-protos#272), and this pass's own draft initially
  assumed a `PlaceNPC` RPC was needed before checking how monster `Spawn`
  actually reaches a session (it doesn't — it's server-internal).

- **Shared dice presentation contract (rpg-api-protos#256,
  rpg-project#289 / #303, 2026-08-27)** — additive new subpackage
  `dnd5e/api/session/presentation/v1alpha1`, provider-first before the
  `rpg-api` relay (`rpg-api#852`) and `rpg-dnd5e-web` playback
  (`rpg-dnd5e-web#837`). Two RPCs only: `PublishDiceThrow` validates one
  client-generated `DiceThrowDraft` and answers with the published
  `DiceThrowPlan`; `StreamDiceThrows` fans that same plan out live to roller
  and witnesses. The plan is group-shaped from day one — bodies, sparse
  contact checkpoints, per-body `SETTLED`/`OFF_TABLE` terminals — so later
  damage handfuls add enum values and more repeated entries rather than a
  second service. Explicitly presentation-only: live/no-replay intended host in
  rpg-api (Redis-backed fanout), server-bound `roller`, and no hit/miss,
  damage, HP, target legality, or Story authority on the wire. Evidence here is
  buf/generation only; runtime confidence waits on the consumer legs.

- **Provider-neutral class outfit color contract (rpg-api-protos#278,
  rpg-project#362, 2026-09-03)** — additive contract-first surface for the
  fixed Barbarian, Fighter, Monk, and Rogue outfits. Adds the reusable
  `OutfitCustomization` message with independently optional packed sRGB primary
  and secondary channels, `Appearance.outfit = 6`, and public session
  `Customization.outfit = 2`. Channel absence preserves the provider-authored
  channel; explicit zero remains a real black override. The four legacy
  Appearance color fields remain at tags 1–4 with their original names,
  deprecated and inert, and `hair = 5` is unchanged. Semantic validation and
  public projection are toolkit-owned; the API converts and delegates. The
  wire carries no provider paths, class/outfit vocabulary, defaults, or render
  implementation facts. Proto-only here; generated publication and toolkit,
  API, and web consumer work are separate follow-on slices.

- **Session production combat experience (rpg-api-protos#252,
  rpg-project#270, 2026-08-25)** — contract-first, before toolkit/API/web.
  `Declaration` is intentionally reshaped in place from flat per-target rows to
  one compiled action/cost variant. The migration explicitly renames
  `affordable = 3` to `available = 3`: tag/type stay fixed, while generated
  source names and the default JSON name change. Removed `shortfall = 4` and
  `target = 6` are reserved by tag/name; the PR requires
  `breaking-change-approved`. A compiled Attack includes every current
  live-sight member except the actor exactly once; missing live position fails
  Afford, candidate `why` is present iff unavailable, TARGET_OUT_OF_REACH is
  candidate-level, and NO_TARGET_IN_REACH disables the declaration without
  deleting rows. Every compiled Attack/turn Move/End Turn has a non-empty ID;
  every early per-verb blocker remains a row (including an uncompileable
  Attack) with `available=false`, `why`, empty ID, absent attack, empty
  candidates, and fixed target kind. `remaining` is Move-only. DOWNED blocks
  Attack/Move only; End Turn uses solely clock/turn. The selected
  `Declaration.attack`, `AttackResponse.attack`, and Struck/Missed attack must
  match as one full `core.Ref.String()` `AttackRef`. Selector clock rules remain
  fail-closed. `CharacterData` fields 9–14 add level, HP, speed, features,
  conditions, and non-magical resources only for the authenticated owner;
  foreign `Entity.character` projections withhold them, so peers receive no
  exact private sheet data. Temporary HP stays zero until toolkit ownership and
  `SpellSlots` / legacy `ClassResources` are excluded. No `CharacterHud`, magic
  fields, or future target kinds are introduced. Proto/docs only; no
  generated-mechanics tests.

- **Dungeon Builder restart: authoring REPLACED, regions on the atlas
  (rpg-api-protos feat/256-dungeon-authoring-v2, rpg-project PR #255 /
  issue #256, 2026-08-23)** — one PR, two halves. `dnd5e/api/session/v1alpha1`
  is additive: `AtlasRegion` + `Lighting` in `types.proto` and
  `GetAtlasResponse.regions = 9` (every floor cell in exactly one region;
  regions replace rooms; lighting is a world fact). `dnd5e/api/authoring/v1alpha1`
  is **rewritten, breaking by design** and carried on the
  `breaking-change-approved` label: the `FloorPlan` dialect (rooms, `door_row`,
  `start_column`, an archetype that chose the spawn) is gone — not reserved,
  deleted — because its only server went with the old encounter module in
  rpg-api#801 and there is no wire left to keep safe. `PutDungeon` now
  answers with `session.GetAtlasResponse` itself (the builder has no second
  geometry), `errors` is a list of `FieldError{path, message}`, and
  `GetDungeon` returns the stored file verbatim. Deleted with the dialect:
  `authoring/v1alpha1/testdata/`, and — by Kirk's ruling on this PR (*"we do
  not need tests in the protos. we have them mechanically compiled"*) —
  every hand-written presence suite this repo had: `tests/regions`,
  `tests/placement-facing`, `tests/declaration-remaining`, their fixtures,
  Makefile targets and CI steps. `tests/` is gone. Evidence for a proto
  change is `buf lint`, `buf format`, `buf breaking` and generation
  compiling, nothing else. See
  [architecture/components/authoring-service.md](architecture/components/authoring-service.md).
  Proto-only — rpg-toolkit (T1–T3), rpg-api (A) and rpg-dnd5e-web (W) are
  the parallel legs (`rpg-project/ideas/dungeon-builder/plan.md`).

- **Character v1alpha2: `GetCharacterData` (rpg-api-protos
  feat/character-get-data, rpg-project#249 §2, 2026-08-22)** — additive,
  `buf breaking` green when introduced. The owner-private read from which
  character surfaces, including the equipment screen (rpg-dnd5e-web#571), load
  their state on the session stack:
  `CharacterService` had only
  `EquipItem`/`UnequipItem` (protos#187) because the old route seeded from the
  encounter snapshot, which the session stack does not carry. Returns the same
  `CharacterData` the equip writes return; host binds to the owner.

- **Session contract: the combat turn (rpg-api-protos
  feat/session-combat-turn, rpg-project#249, 2026-08-22)** — additive, `buf
  breaking` green against v0.1.131, no hand-written tests (generation is the
  evidence). The whole of design §3 in one PR, merged AHEAD of its SDK by
  Kirk's ruling so toolkit/api/web build in parallel: `Standing`,
  `Participant` + `TurnResponse.participants`, `Seen.standing`,
  `Sighting.name` (rpg-toolkit#1137); `DamageType`, `AttackRef` +
  `AttackResponse.attack` (rpg-toolkit#866); `ShortfallReason`, `Currency`,
  `Shortfall` + the original declaration refusal shape (rpg-toolkit#1010), now
  superseded by #252's nested declaration/candidate contract; Attack's refusals
  documented, empty hand → `dnd5e:weapons:unarmed-strike`
  (rpg-toolkit#1168); `oneof Event.body` with seven typed bodies, `payload` kept
  for untyped kinds
  (rpg-toolkit#941). See
  [architecture/components/session-service.md](architecture/components/session-service.md)
  "The combat turn".

- **Session contract: Move on the turn clock (rpg-api-protos
  feat/session-move-clock, rpg-toolkit#1169, 2026-08-22)** — additive, `buf
  breaking` green. `VERB_MOVE = 2`, `optional int32 Declaration.remaining = 5`
  (feet; present for Move, absent for Attack), and the `Move` RPC's two new
  refusal cases documented (`ErrNotYourTurn`; `ErrCannotAfford` naming
  movement) in place of the retired blanket fight-lock. (Its presence suite
  `tests/declaration-remaining` was removed 2026-08-23 with the rest —
  see the restart entry above.)

- **Session contract: `Afford` at `session/v0.21.3` (rpg-api-protos
  feat/session-afford, 2026-08-22)** — additive, `buf breaking` green. Adds
  `rpc Afford(AffordRequest) returns (AffordResponse)` beside `Turn`, plus
  the initial `Declaration` and `Verb` / `Slot` enums. The initial flat fields
  are superseded by #252's compiled-offer shape. Closes the "economy spends but
  nothing reports a budget" gap
  (rpg-toolkit#1138) the way ADR-0042 rules: declarations, not remaining
  currencies. 15 RPCs.

- **Session contract: `Seen` on `Sighting`/`Report` at `session/v0.21.2`
  (rpg-api-protos feat/session-seen, ADR-0041, rpg-toolkit#1157/#1158/#1159,
  2026-08-22)** — purely additive, `buf breaking` green, no label. Adds
  `message Seen { Position position = 1; }` plus `Sighting.seen = 7` and
  `Report.seen = 3`: the sight channel's position now travels typed instead of
  inside opaque `payload`. On `Report`, `seen` is inferred by decoding the
  payload rather than gated on channel — `intel.Report` carries no channel of
  its own (rpg-toolkit#1160 tracks closing that gap). See
  [architecture/components/session-service.md](architecture/components/session-service.md).

- **Session contract: `GetWhere` at `session/v0.13.0` (rpg-api-protos#228,
  issue #227, 2026-08-16)** — purely additive, `buf breaking` green, no label.
  Adds `rpc GetWhere(GetWhereRequest) returns (GetWhereResponse)` mirroring the
  SDK's `Where` verb: the caller's own cell in dungeon-absolute space.
  **This closes design rule 11 on the wire** — a cold client can learn its own
  position from a read, so reconnect is `GetWhere` + `GetAtlas` + `GetStory`
  rather than story replay carrying position. Deliberately singular: there is
  no roster-of-positions read, because one would leak the cells of members a
  client has never perceived. The v0.12.0 -> v0.13.0 surface diff was verified
  in full and is additive-only — two new types, zero field changes on existing
  ones, sentinels unchanged at 35, all enums unchanged. 14 RPCs.

- **Session contract re-transcribed against `session/v0.12.0`
  (rpg-api-protos#226, issue #225, W1 of the API session integration,
  2026-08-16)** — the
  one-map contract. #222 landed `dnd5e/api/session/v1alpha1/` against
  `session/v0.9.0`; #226 re-transcribes it in place against `session/v0.12.0`
  after Kirk's ruling (*"we should be going off the latest session version.
  traverse is dead... let's get the contract we want not one that matches"*).
  **Breaking by design**, carried on the `breaking-change-approved` label: the
  `Traverse` RPC and its messages are gone (a walk crosses a doorway —
  toolkit#1048/#1049), `AtlasRoom` is gone (the Atlas is one map — v0.10.0), and
  `Member`/`MemberOutcome`/`JoinRequest` are roomless, trading room IDs for
  absolute cells (v0.11.0). Every position on the seam is now dungeon-absolute.
  13 RPCs. Verified field-for-field against the **tag**, not a checkout tree —
  37 message-struct pairs, zero mismatches. See
  [architecture/components/session-service.md](architecture/components/session-service.md).
  Proto-only — `rpg-api` (W2, in flight against the v0.9.0 shapes, absorbs this
  reshape) and `rpg-dnd5e-web` (W3) are the next legs (design:
  `rpg-project/ideas/session-api/design.md`, umbrella `rpg-project#227`).
  **This surface is what eventually replaces the
  `dnd5e.api.v1alpha2.encounter` package**, which is deleted in place at
  cutover; until then the two stacks coexist with server config selecting
  exactly one.

- **Dungeon Builder: authoring contract (rpg-api-protos#200, S0 of the
  Dungeon Builder arc, 2026-07-30) — SUPERSEDED 2026-08-23, see the
  restart entry above** — was additive-only, one PR: `dungeon_key`
  field on `StartEncounterRequest` (`dnd5e/api/lobby/v1alpha1/service.proto`);
  `ListDungeons` RPC + `DungeonSummary`/`ListDungeonsResponse` on
  `LobbyService`, deliberately ungated (reads content, mutates nothing —
  the lobby dropdown needs it with authoring off); new `AuthoringService`
  in its own subpackage `dnd5e/api/authoring/v1alpha1` with `PutDungeon`
  (key/yaml/`validate_only`) returning a server-computed `FloorPlan` plus
  best-effort `field_errors`. See
  [architecture/components/authoring-service.md](architecture/components/authoring-service.md).
  Proto-only — `rpg-api` (S1: `PutDungeon` orchestrator + shared registry;
  S2: `dungeon_key` plumbing) and `rpg-dnd5e-web` (S3: lobby dropdown;
  S4a-c: `/author` route) are both queued as the next legs of the same arc
  (design: `rpg-project#170`, plan: `rpg-project/ideas/dungeon-builder/plan.md`).

- **Typed content vocabulary, increment 1 (rpg-api-protos#190, PR #191,
  2026-07-20) + equipment on the wire (rpg-api-protos#187, PR #188,
  2026-07-21)** — #190 adds `tools/refgen` (a codegen tool, own `go.mod`,
  generates a proto enum 1-to-1 from a toolkit registry) plus the first two
  generated enums, `dnd5e.api.v1alpha2.weapons.Weapon` (38 values) and
  `dnd5e.api.v1alpha2.armor.Armor` (13 values) — see
  [how-to/regenerate-content-enums.md](how-to/regenerate-content-enums.md)
  for the number-stability contract, which shipped a real bug (caught in
  review, fixed before merge) worth reading before touching either enum.
  #190's enums are proto-only, deliberately not wired into `Item` yet —
  `Item.ref` is still a plain untyped `Ref` today. #188 adds
  `dnd5e/api/v1alpha2/character/service.proto`
  (`CharacterService.EquipItem`/`UnequipItem`, character-scoped,
  out-of-encounter) and five equipment fields on `CharacterData` — see
  [architecture/components/equipment-v1alpha2.md](architecture/components/equipment-v1alpha2.md).
  **#188 is live**: rpg-api serves it as of rpg-api#682 (merged 2026-07-21,
  closing rpg-api#680) — real toolkit-computed AC, shared composition
  between the encounter snapshot and the character-service response.
  rpg-dnd5e-web has not adopted it yet (still on v1alpha1 equip/unequip;
  pin predates the merge). Verify consumer state like this at `origin/main`
  after a fetch, never a local clone — this doc's first pass got the
  rpg-api half backwards by checking a stale one. Deliberately deferred by
  #188: relocating the `encounter`-owned `Ref` primitive into a shared
  package (rpg-api-protos#189, open decision, blocked on a coordinated
  api+web cut since the web imports `RefSchema` from `encounter` directly
  today).

- **LobbyService v1alpha1 (rpg-api-protos#176, 2026-07-06)** — new
  `dnd5e/api/lobby/v1alpha1/` service: `CreateLobby`, `JoinLobby`, `SetReady`,
  `LeaveLobby`, `StartEncounter`, `StreamLobby`. Party-assembly slice 1 of the
  game-screen rebuild (`rpg-project#81`; design at
  `rpg-project/ideas/game-screen-rebuild/lobby-surface.md`). Also removes
  `EncounterService.CreateEncounter` (`dnd5e/api/v1alpha2/encounter/`) —
  subsumed by `LobbyService.StartEncounter` — carried via the
  `breaking-change-approved` label. Proto-only so far; no `rpg-api` handler
  or `rpg-dnd5e-web` client yet (next legs of the same umbrella issue).

- **PR #136 just merged (2026-04-03)** — unified entity state protos
  (`EntityState`, `CharacterDetails`, `MonsterDetails`, `ObstacleDetails`,
  `EncounterStateData`, `RoomLayout`). Currently no open PRs. Branch
  `feat/unified-entity-state` was the last in-flight change before
  this docs branch.

- **This branch** (`docs/honest-status-snapshot`) — adds `docs/status.md` and
  `docs/quality.md`. Not yet merged.

## Recently landed (last ~6 weeks, highlights)

- **Unified entity state** — PRs
  [#135](https://github.com/KirkDiggler/rpg-api-protos/pull/135) +
  [#136](https://github.com/KirkDiggler/rpg-api-protos/pull/136)
  (2026-03-29 / 2026-04-03). Adds `EntityState` (one shape per entity in an
  encounter) and `EncounterStateData` (full snapshot). Replaces the
  fragmented `CharacterCombatState` / `MonsterCombatState` / `EntityPlacement`
  trio. Most legacy event fields were `reserved`'d on this pass; the legacy
  messages remain in the file (not yet removed).
- **Death save / unconscious / rest contracts** — PR
  [#134](https://github.com/KirkDiggler/rpg-api-protos/pull/134) (2026-03-22).
  Adds `DeathSaveProgress`, `ShortRest`/`LongRest` RPCs, `RestType` enum,
  and `DeathSaveRolledEvent` / `CharacterDiedEvent` /
  `CharacterStabilizedEvent` / `CharacterUnconsciousEvent`.
- **`equipment_detail` on `EquipmentItem`** — PR
  [#133](https://github.com/KirkDiggler/rpg-api-protos/pull/133)
  (2026-03-22). Equipment shape resolved at choice-build time so UI
  doesn't have to look it up.
- **Resource fields on `AvailableAbility`, expanded `CombatAbilityId`** — PR
  [#132](https://github.com/KirkDiggler/rpg-api-protos/pull/132) (2026-03-22).
  Adds `resource_current` / `resource_max` for class-resource UI.
- **`AvailableAbility` / `AvailableAction` messages** — PR
  [#130](https://github.com/KirkDiggler/rpg-api-protos/pull/130) (2026-01-25).
  UI-shape contracts for the action/ability buttons.
- **Two-level action economy protos** — PR
  [#127/#128](https://github.com/KirkDiggler/rpg-api-protos/pull/128)
  (2026-01-08). `ActivateCombatAbility` + `ExecuteAction` RPCs and
  `ActionEconomy` message. The legacy single-shot `Attack` and
  `MoveCharacter` RPCs were marked `option deprecated = true` here and
  in [#117](https://github.com/KirkDiggler/rpg-api-protos/pull/117).
- **Multi-room dungeon shape: `Room.walls`, `room_origin`, doors,
  `dungeon_id` everywhere** — PRs
  [#117](https://github.com/KirkDiggler/rpg-api-protos/pull/117),
  [#120](https://github.com/KirkDiggler/rpg-api-protos/pull/120),
  [#125](https://github.com/KirkDiggler/rpg-api-protos/pull/125),
  [#126](https://github.com/KirkDiggler/rpg-api-protos/pull/126).
  Required for the multi-room rendering work tracked in the project.
- **Entity asset/visual type system** — PR
  [#121](https://github.com/KirkDiggler/rpg-api-protos/pull/121) (2026-01-04).
  `EntityType` enum + `oneof visual_type { MonsterType | ObstacleType }` on
  `EntityPlacement`. Drives asset selection on the web.
- **Multiplayer streaming** — PR
  [#89](https://github.com/KirkDiggler/rpg-api-protos/pull/89) +
  follow-ups [#95](https://github.com/KirkDiggler/rpg-api-protos/pull/95) /
  [#105](https://github.com/KirkDiggler/rpg-api-protos/pull/105). Lobby
  RPCs, `StreamEncounterEvents`, `GetEncounterState`,
  `GetEncounterHistory` (load-then-stream pattern).

## Paused / on hold

- **Sandbox proto package** (`sandbox/api/v1alpha1`) — `SandboxRoomService`
  and `sandbox_common.proto`. Defined and generated, but **no consumer in
  rpg-api or rpg-dnd5e-web** (verified by grep, 2026-05-02). Either an
  experimental harness from earlier room-generation work or genuinely dead
  code. Decide: keep as scaffolding or delete.
- **`api/v1alpha1` room services** (`EnvironmentService`,
  `SpatialService`, `SpawnService`, `SelectionTableService`) — fully
  defined, but only `DiceService` from this package is consumed by rpg-api.
  Room generation in the live game flows through the encounter service,
  not these. Status: defined, not wired. See per-service confidence below.

## Known rough edges

### Encounter proto carries two parallel state shapes

Post-PR #135/#136, `GetEncounterStateResponse` carries **both** the legacy
fragmented fields (`CombatState`, `Room`, `[]MonsterCombatState`,
`[]CharacterCombatState`, `[]DoorInfo`) **and** the new unified
`EncounterStateData encounter_state_data = 20`. Events were converted via
`reserved` (old field tags retired, new `EntityState`/`EncounterStateData`
fields added at higher tag numbers). The legacy messages
`CharacterCombatState` and `MonsterCombatState` and the legacy
`EntityPlacement` are still present and still populated by orchestrator
code. Two-shapes-for-one-thing is the biggest rough edge in the repo right
now.

### Deprecated but still implemented RPCs

- `EncounterService.Attack` — `option deprecated = true` in proto, but
  `rpg-api` still implements it (`internal/handlers/dnd5e/v1alpha1/encounter/handler.go:60`)
  and the web still calls "attack" flows in several components. Replacement:
  `ActivateCombatAbility` + `ExecuteAction`.
- `EncounterService.MoveCharacter` — same situation
  (`handler.go:278`). Replacement: `ExecuteAction` with `ACTION_ID_MOVE`.
- `EncounterService.DungeonStart` — `option deprecated = true`. Replacement:
  `CreateEncounter` + `StartCombat`. rpg-api still implements
  (`handler.go:96`).
- `EncounterService.GetCombatState` — proto comment marks it deprecated;
  rpg-api now returns `codes.Unimplemented` (`handler.go:193`). The
  message is still in the proto. Decide whether to remove the RPC or
  formally `option deprecated = true` it.

### Deprecated fields still in scope

- `TurnState.movement_used` / `movement_max` / `action_used` /
  `bonus_action_used` / `reaction_available` — superseded by
  `ActionEconomy`. Marked `[deprecated = true]` (proto field options).
- `TurnState` itself reserves slots 9, 10 for `disengage_active` /
  `dodge_active` (removed in favor of conditions).
- `Proficiencies.armor` / `Proficiencies.weapons` — superseded by
  `armor_categories` / `weapon_categories` / `specific_weapons`. Marked
  `[deprecated = true]`.
- `DamageComponent.source` (string) — superseded by `SourceRef source_ref`.
  Marked `[deprecated = true]`. rpg-api tests still cover the deprecated
  path with `//nolint:staticcheck` annotations
  (`encounter/converters_test.go`).
- `EquipmentSlot.EQUIPMENT_SLOT_GLOVES` — proto enum still has it; rpg-api
  rejects it with `InvalidArgument` ("EQUIPMENT_SLOT_GLOVES is deprecated
  and not supported", `character/converters.go:1309`). The enum value
  remains; consumers must know not to send it.
- `ChoiceSubmission.selection` `oneof` — comment says
  "DEPRECATED: Category-specific selections (maintained for backward
  compatibility)" (`choices.proto:177`). New code should use
  `selection_ids` (repeated string). Both shapes are still populated in
  practice.

### Duplicate / overlapping types across packages

- **Two `Room` messages.** `api.v1alpha1.Room` (in `room_common.proto`)
  is the rich generic version with `RoomStructure`, entities, tags,
  metadata. `dnd5e.api.v1alpha1.Room` (in `encounter.proto`) is the lean
  version actually used in encounters: id, type, w/h, grid, walls,
  entities map, origin. They coexist; consumers always mean the encounter
  one. The generic one is referenced by the unused room services.
- **Two `Entity` shapes.** `api.v1alpha1.Entity` (generic, dnd-agnostic)
  and `dnd5e.api.v1alpha1.EntityPlacement` / `EntityState` (D&D combat).
  Same situation — only the dnd5e versions are live.
- **Two `Wall` shapes.** `api.v1alpha1.Wall` is used by the encounter
  `Room`'s walls field (good — shared). `sandbox.api.v1alpha1.WallSegment`
  is a separate richer wall in the sandbox package.
- **Two `EntitySize` enums.** `dnd5e.api.v1alpha1.EntitySize` and
  `sandbox.api.v1alpha1.EntitySize` — same six values, different fully-
  qualified names. Either consolidate to a shared one in `api/v1alpha1`
  or delete the sandbox copy when the package goes.
- **Two `ValidationResult` messages.** `api.v1alpha1.ValidationResult`
  (in `room_common.proto`, generic) and
  `dnd5e.api.v1alpha1.ValidationResult` (in `common.proto`, character
  draft three-tier system). Different shapes, identical name.

### Inconsistent error/result patterns

Most response messages use the
`bool success / string error / ...` pattern (`AttackResponse`,
`OpenDoorResponse`, `EquipItemResponse` (implicit), `ShortRestResponse`,
`LongRestResponse`, `MoveEntityResponse` in sandbox, etc.). A handful use
richer error types (`MoveCharacterResponse` has `MovementError` with an
enum + map). Most have neither — they expose a `string error` and
expect callers to parse. Rare consistent path: gRPC status codes, used
for `Unimplemented` cases.

### Pagination is partial

- `ListCharacters`, `ListDrafts`, `ListEquipmentByType`,
  `ListSpellsByLevel`, `ListRaces`, `ListClasses`, `ListBackgrounds` all
  use `page_size` / `page_token` / `total_size`. Good.
- `GetEncounterHistory` uses `limit` + `up_to_event_id` + `has_more` —
  different shape from the character-side list endpoints.
- `ListSpawnTemplates`, `ListSelectionTables`, `ListRoomTemplates` use a
  `PageInfo` message; not used by anything live.

### Field-tag densification on event messages

After PR #136, several events have a noticeable hop in tag numbers:
`MovementCompletedEvent` reserves 3-6 and uses 1, 2, 10, 11.
`AttackResolvedEvent` uses 1-3, 7, 10, 11. `ActionExecutedEvent` uses
1, 2, 4, 6, 8, 10, 11, 20, with 3/5/7 reserved. Intentional (preserves
wire compatibility), but reading the proto front-to-back is jarring.

### Choice / submission redundancy

`ChoiceSubmission` has both:
- `repeated string selection_ids = 5` (the new, generic path)
- `oneof selection { SkillSelection | EquipmentSelection | ... }` (the
  deprecated category-specific path)

Both are still populated in places. There is no proto-level enforcement
of which is canonical; the comment is the only signal.

### Buf workflow

- `buf lint` clean as of 2026-05-02.
- `buf format --diff --exit-code` clean.
- `buf breaking` runs in CI on PRs as a **blocking** step. To intentionally
  land a breaking change, apply the `breaking-change-approved` label to the
  PR; the workflow then skips the breaking check and emits a CI annotation
  noting the override. See
  [breaking-change-workflow.md](how-to/breaking-change-workflow.md).
- The `generated` branch is force-pushed by CI on every main merge with
  a fresh tag (`v0.1.86` is the latest as of pull). Worth knowing if
  someone tries to checkout `generated` for proto edits.

## Per-service confidence

Your read of where we are. See [quality.md](quality.md) for grade + rationale.

| Service / package | Confidence |
|---|---|
| `dnd5e.EncounterService` | Medium — works in production; carries two state shapes (legacy + unified), four deprecated RPCs, and many `reserved` slots. Highest churn, biggest cleanup debt |
| `dnd5e.CharacterService` | Medium-high — the biggest service by RPC count (~25 RPCs); coherent draft + finalize flow; deprecated proficiency fields still present |
| `api.DiceService` | High — small (3 RPCs), consumed by rpg-api, well-shaped |
| `api.world.WorldService` | Contract draft — owner setup and delegated builder/player configuration; API/web consumer work tracked by rpg-project#514 and rpg-api#1065; no runtime proof yet |
| `dnd5e.authoring.AuthoringService` | High (contract) / no consumer yet — REPLACED 2026-08-23 (rpg-project#256): 4 RPCs, answers with the session atlas itself, plus the two ungated registry doors `ListScenarios` (2026-09-04) and `ListWeapons` (rpg-project#448, 2026-09-16) that hand the builder the rulebook's own vocabulary instead of letting the web hold a copy, and `GetMachineWords` (rpg-project#997, 2026-11-19), the engine's machine-words table; the 2026-07-30 `FloorPlan` contract is gone with its server (rpg-api#801). Consumers (rpg-api A, rpg-dnd5e-web W) are queued in the same plan, distinct from the Low-rated services below which have none in flight |
| `dnd5e.api.session.v1alpha3.StoryService` | Contract proposal — personal checkpoint and ordered Story; runtime capture, disclosure, replay and consumer migration unverified ([PR #492](https://github.com/KirkDiggler/rpg-api-protos/pull/492)) |
| `dnd5e.session.SessionService` | High (contract) / consumer adoption pending — current explicit Death Save surface is transcribed from released session/v0.54.1; earlier core came from #222/#226 and `GetWhere` from #228. Proto lint/breaking/generation are the contract evidence; API/web runtime acceptance remains follow-on work |
| `dnd5e.session.presentation.SessionPresentationService` | High (contract) / no consumer yet — new (rpg-api-protos#256, 2026-08-27). Presentation-only live-session dice throw plans: `PublishDiceThrow` + `StreamDiceThrows`, group-shaped bodies/contacts/terminals, server-bound `roller`, intended live/no-replay Redis-backed host in rpg-api. Both consumer issues are already assigned (`rpg-api#852`, `rpg-dnd5e-web#837`), so this is consumer-pending rather than speculative unused proto |
| `api.EnvironmentService` | Low — defined, not consumed. Generic room shape duplicates encounter Room |
| `api.SpatialService` | Low — defined, not consumed |
| `api.SpawnService` | Low — defined, not consumed |
| `api.SelectionTableService` | Low — defined, not consumed; largest unused service (1.8k lines) |
| `sandbox.SandboxRoomService` | Low — defined, not consumed; duplicates concepts from `api/v1alpha1` |
| `dnd5e/choices.proto` | Medium — works; submission shape has dual paths (generic `selection_ids` + deprecated `oneof`) that are not enforceable at the schema level |
| `dnd5e/enums.proto` | Medium-high — comprehensive; some enums (`Spell`, `MonsterType`, `FeatureId`, `ConditionId`) grow per-feature with no deprecation discipline yet |
| `dnd5e/equipment_types.proto` | Medium-high — small, focused, clean |
| `dnd5e/common.proto` | Medium — solid building blocks; `ValidationResult` name collides with `api.ValidationResult` |
| `api/room_common.proto` | Medium-low — generic shapes that aren't used by live consumers; risk of being kept "for the future" indefinitely |

## Upcoming work (not yet planned in detail)

- **Decide the fate of `sandbox/` and the unused `api.v1alpha1` room
  services.** Either wire them up or delete them. Right now they are
  schema noise.
- **Drop legacy combat state messages** once unified `EntityState` /
  `EncounterStateData` are fully adopted by the orchestrator. Today both
  shapes coexist in `GetEncounterStateResponse`.
- **Remove deprecated RPCs** (`Attack`, `MoveCharacter`, `DungeonStart`,
  `GetCombatState`) from the service after consumers migrate.
- **Reconcile duplicate names** (`Room`, `Entity`, `EntitySize`,
  `ValidationResult`). Either consolidate or rename to remove
  ambiguity. (`DiceRoll` collision resolved 2026-05-04 — issue #141.)

## Related references

- [README.md](../README.md) — package overview, usage examples
- [CLAUDE.md](../CLAUDE.md) — proto workflow, branch rules,
  `buf format -w` requirement
- [architecture/overview.md](architecture/overview.md) — contract
  rules (Rules 1-6) with current violations cited at file:line
- [architecture/data-model.md](architecture/data-model.md) — common
  message types, error and pagination patterns
- [architecture/components/](architecture/components/) — one doc
  per service (Encounter, Character, Dice, the v1alpha2 equipment
  slice, plus the unused
  Environment/Spatial/Spawn/SelectionTable/SandboxRoom)
- [how-to/](how-to/) — running buf checks locally, regenerating
  SDKs, regenerating content enums, breaking-change workflow,
  consumer integration, adding a new service
- [archive/](archive/) — older docs (usage-go.md, usage-typescript.md,
  ADRs, plans, P001 UE plugin design) preserved for context
