---
name: SessionService
description: D&D 5e session contract (v1alpha1) — the wire transcription of the toolkit's session package; one map, no rooms on the seam; the surface that replaces the v1alpha2 encounter stack
updated: 2026-12-30
confidence: high for released SDK transcriptions and generated contract shape; existing API/web consumers; room discovery and mutable-prop/door memory require runtime adoption
---

# SessionService

Defined in `dnd5e/api/session/v1alpha1/` (service-first layout:
`service.proto`, `types.proto`, `events.proto` — the split
`dnd5e/api/v1alpha2/encounter/` set and `dnd5e/api/lobby/v1alpha1/` followed).
Package `dnd5e.api.session.v1alpha1`.

Design doc: `rpg-project/ideas/session-api/design.md`. Umbrella:
`KirkDiggler/rpg-project#227`. Landed by rpg-api-protos#222 (issue #221) against
session/v0.9.0, re-transcribed by #226 (issue #225) against
**session/v0.12.0**, extended by #228 (issue #227) with `GetWhere` at
**session/v0.13.0**, caught up to **session/v0.18.0** by the delta below,
extended to **session/v0.20.0** with `GetAtlasResponse.layout`
(rpg-toolkit#1140), extended to **session/v0.21.2** with `Seen` on
`Sighting`/`Report` (ADR-0041, rpg-toolkit#1157), carrying **the combat-turn
contract** (rpg-project#249, design `rpg-project/ideas/combat-turn/design.md`
§3), which is the one part of this package that merged *ahead* of its SDK
(see "The combat turn" below), and most recently extended with **`Interact`
and `MEMBER_KIND_WORLD`** against **rulebooks/dnd5e/v0.131.0**
(rpg-toolkit#1404/#1434, design `rpg-toolkit/docs/ideas/world-npcs/`), and now
adds the explicit Death Save surface from **rulebooks/dnd5e/session v0.54.1**
(rpg-api-protos#277) — the state this doc describes. See "Death Saves" and
"World NPCs" below.

## What makes this service different from every other one here

**It is a transcription, not a design.** The toolkit's
`rulebooks/dnd5e/session` package is the game server's single point of contact
with the rules engine, and it already exposes exactly one verb surface. This
package mirrors that surface field-for-field. rpg-api invents no vocabulary:
per the design's rule 1, a proto field with no SDK counterpart is a *design
change* and goes through the design doc before it goes into the proto.

That constraint is the reason several shapes here look unlike the rest of the
repo, and each apparent oddity is the SDK's, faithfully carried:

- `Position` is `double x/y` — two axes, floating point — because
  `spatial.Position` is. It is **not** the repo's `int32` cube `Position`.
  See [data-model.md](../data-model.md#position) for the three-Position
  situation and why reuse was rejected rather than overlooked.
- Responses are the SDK's Output structs flattened, not envelopes.
  `MoveResponse` *is* `session.MoveOutput`.
- `SaveReport` and `DeliveryReport` ride on every mutating response, because
  the SDK reports persistence and delivery as separate facts with different
  consequences (a failed save means the world did not change; a failed
  delivery means it did and some clients have not heard).
- Free-form SDK strings (`Sighting.channel`, `Sighting.status`) stay strings.
  Promoting them to enums would be inventing a closed vocabulary the toolkit
  has not committed to.
- `Sighting.seen` / `Report.seen` are a typed sub-message, not more payload
  bytes: the sight channel's position travels as `Seen{position}` (ADR-0041).
  Gated on channel provenance for `Sighting`; on `Report` it is only inferred
  by decode, since `intel.Report` carries no channel of its own
  (rpg-toolkit#1160 tracks closing that gap). `payload` stays, for channels
  the SDK has not typed.

## Action information (consumer adoption pending)

`Declaration.information` carries `ActionInformation`: the content owner's
plain-text `description` and ordered `ActionInformationDetail` label/value
facts from the assembled action. It precedes, but does not replace, existing
`effects` and target-specific answers in an inspection. A zero-effect action
still explains itself; an unavailable compiled offer retains its information.
Absent information or empty description identifies missing metadata, not a
permission to synthesize rules from names. Detail labels may repeat and their
order is preserved. A present detail row has a non-empty label and value; a
blank field is a producer defect, never a missing game fact for the client to
invent.

`CastOption.description` explains the current option alongside its unchanged
ID and label. Reading either message is inert: no command, cost, target rule,
selector material or predicted outcome is derived from text. Clients echo the
existing selectors and option IDs only. The shared offer refresh lifecycle
owns currency; there is no separate inspection RPC or event.

Design: `rpg-project/ideas/action-information/design.md`, tracking
KirkDiggler/rpg-project#543. Publishing this contract does not establish toolkit,
API or web adoption; those consumers require separate integration evidence.

## CloseDoor intent (in-flight adoption)

`CloseDoor` transcribes the existing toolkit close operation exposed by the
session SDK. Its request carries session/member/door identifiers and its response
carries `DoorInfo`, following the existing OpenDoor wire convention. The host binds
the actor to the caller, and the SDK owns reach, state, concealment probing,
persistence and event delivery. Closing does not lock. State/perception changes
continue through the existing session stream; no new event kind or local toggle
is introduced. Consumer adoption follows CI-published bindings.

## Captured wall and prop material choices

`PropPresentation.material_overrides` and
`AtlasStructuralWall.material_overrides` carry `MaterialOverride` values in
both snapshot and act-geometry packages. A value names a provider-declared
`surface_id` and a shared `material_ref`; both are nonempty, and an owner's
list has no duplicate surface IDs. Empty means the original authored material
for that complete render record. An unavailable or incompatible explicit choice
is reported, not silently replaced by Original.

These are opaque captured appearance facts. They follow the prop or wall's
existing audience and observation lifetime; mutable props retain the choices
captured with their sighting. Later source edits do not change existing
encounters. The engine does not load images or infer mechanical substance, and
play does not fetch the editor document to reconstruct a missing choice.

Design: `rpg-project/ideas/courtyard-walls/texture-design.md`; tracking
KirkDiggler/rpg-project#895. The first consumer applies the authored-UV atlas
choice to its declared whole-material target. Independent A/B and mixed
feature/door wall sections remain separate work. This additive contract alone
does not establish generated consumer adoption or Save & Play completion.

## Captured wall-face finishes

`AtlasStructuralWall.face_finishes = 11` carries `WallFaceFinish` in both
v1alpha1 snapshots and v1alpha2 act geometry. Each entry names one `side`
(`positive-z` or `negative-z` in the wall-local frame) and an opaque
`material_ref`. Sides are unique within a wall; unknown/empty sides and blank
refs are malformed. Missing/empty lists apply no explicit face finish.

These immutable choices follow the existing wall projection. Opening-only
replacements leave them unchanged. They are separate from provider-scope
`material_overrides`, and do not define blocking, door state or material rules.
The client uses the already-delivered wall start/elevation plus verified
provider bindings and map/repeat/basis facts. It does not fetch an authoring
scene or infer undisclosed regional geometry. An unavailable explicit material
is an unresolved choice, not permission to substitute Original.

## Region ground appearance

`AtlasRegion.ground` carries `RegionGround` in both the v1alpha1 snapshot and
v1alpha2 act-geometry packages. Its `base_ref` is an opaque appearance identity;
empty means no authored base, so the existing default remains. `paint` groups
explicit refs by absolute cell. Paint remains explicit when equal to the base.
An absent ground block preserves the pre-ground contract.

Every paint cell belongs to the containing delivered region's `cells`. Partial
discovery carries only its permitted slice: clients union paint by cell with
already-held permitted paint rather than replacing the whole paint map. These
facts are captured by the encounter, not fetched from subsequently edited site
source. Ground changes no elevation, movement cost or visibility rule. A
nonempty unavailable style is an error, not a request to substitute the default.

Design: `rpg-project/ideas/courtyard-ground/design.md`; delivery tracking:
KirkDiggler/rpg-project#874. Wire publication does not establish consumer adoption.

## Structural wall layout (in-flight promotion)

`AtlasStructuralWall`, `AtlasStructuralOpening` and `AtlasStructuralDoor`
transcribe the fixed structural records for World Builder promotion
(rpg-project#527). The encounter provider supplies these records and the session
adapter carries them; API and client do not compute their visibility. This
contract is in flight, not a claim that published consumers have adopted it.

Both the knowledge snapshot's `GetAtlasResponse` and the existing
`RegionRevealed`/`ConcealmentRevealed` payloads carry these same messages.
Snapshots contain the complete permitted set. Reveal payloads introduce complete
wall/door records and can update a known wall using
`StructuralWallOpeningsReplacement` in
`structural_wall_openings_replacements` (tag12 on both reveal messages). A
replacement carries only `wall_id` and the complete permitted opening list;
unchanged endpoints, dimensions and appearance are not repeated.

A present replacement with an empty/default list clears that wall's openings;
absence of a replacement means no change. Apply structural introductions and
replacements atomically using the existing recipient sequence and Knowledge
snapshot cutoff. If a replacement names a wall missing from the local baseline,
recover through GetKnowledge without inventing a partial wall or applying only
the sibling doors. Empty identities, duplicate replacement IDs, duplicate opening
IDs and a same-event full wall/replacement collision are malformed. Existing
geometry validation still applies to the assembled layout before drawing.

Historical complete changed-wall records retain their upsert semantics. No field
is removed and snapshots are unchanged. Producers do not dual-write a full wall
and a replacement for the same ID. A client that does not understand tag12 cannot
apply a patch-only reveal, so structural producer/API/web rollout is coordinated;
wire-additive does not imply old-client behavioral support. This adds neither a
generic patch language nor live map-editing semantics. Event payloads retain the
original recipient's projection rather than being enriched on replay.

Endpoints use `FootprintPoint` and all dimensions are canonical feet. Wall ids
are the raw fixed-presence ids; structural door ids are the canonical gameplay
ids used by observations and verbs. Opaque content refs and layout dimensions
never replace mechanical blocker data. Door layouts are independent records,
without parent identity or mutable state. Unknown door state does not conceal
its known opening; only the toolkit's withheld-identity answer omits that cut.

The messages contain no builder document, private attachment binding or starting
door state. They use existing read/event paths, not another appearance RPC.
Generation and published binding adoption remain CI-owned.

### Captured aperture-fitted frames

Both session versions add `AtlasStructuralOpening.frame_span = 4` and
`AtlasStructuralDoor.frame_presentation = 8`. These are optional immutable
appearance facts on the existing snapshot/reveal messages, not a new RPC or
mutable door state.

`WallFrameSpan` carries positive finite `before` and `after` extents about the
opening centre along its from-to axis, in canonical feet. The span encloses the
clear opening. A wall uses it to replace the surround's visual span rather than
only the aperture; it does not widen the passage or change blockers. The
existing permitted-opening gate owns this field, including complete opening-list
replacements. No door id or private attachment association is added.

`DoorFramePresentation` requires a span and carries zero-to-two
`DoorFrameFaceFinish` values with unique `positive-z`/`negative-z` sides, nonblank
opaque material refs and present finite `phase_u` values in `[0, 1)`. The phase
is measured at the aperture centre. Positive-z U increases along the supplied
door axis; negative-z U decreases. Existing elevation supplies vertical mapping;
provider metadata still owns resources and repeat size. Zero phase is valid,
so scalar presence distinguishes it from a missing fact. Empty finishes retain
authored/default materials; absence retains legacy complete-assembly behavior.
Malformed present facts are refused, not silently replaced.

The independently permitted door carries its own presentation even when its
parent wall is withheld. A wrapped phase does not disclose the full distance to
a hidden wall start. The consumer neither fetches a source scene nor joins an
unseen wall to recover appearance. Parent-later reveals do not change or repeat
an unchanged door presentation. Producers and consumers coordinate adoption:
wire-additive does not make an old renderer support aperture-fitted geometry.

## Wall-owned visual sections

Both session versions carry `AtlasStructuralWall.sections = 12`. Each
`WallSection` has a nonblank wall-local `id`, opaque `ref`, centre `position`
from the wall's start and positive `width`, with lengths in canonical feet.
Spans fit the wall and do not overlap one another or opening surrounds.
They inherit the wall's height, thickness, elevation and face finishes.

Sections replace visual art only: they neither cut gameplay openings nor
create independent prop identities, blockers or door state. The complete list
follows its owning wall's existing disclosure and immutable snapshot/reveal
path. A withheld wall carries none. Opening-only replacements preserve the
list; absent/empty legacy lists mean no sections, not a source-scene lookup.

## Stabilization results

`ActivationResult.result` adds `Stabilized stabilized = 8` in `events.proto`.
The body copies `session.ActivationResultBody.Stabilized` directly: `target`,
`source_ref`, `source_name`, `before`, `after`, unchanged `hit_points`, and
post-result `progress`. It reuses `LifeState` and `DeathSaveProgress`, including
all six progress fields: successes, failures, successes needed, failures
remaining, stabilized, and dead. Progress is populated even when counters are
zero; clients copy the provider's remaining counts rather than calculate them.

Verified provider: [toolkit #1743](https://github.com/KirkDiggler/rpg-toolkit/pull/1743),
merge `18d5b6e87c1d70f3b645519a5cc28014d4129638`, is tagged
`rulebooks/dnd5e/session/v0.86.1`. Its dependency combination is root
`v0.168.0`, resolution `v0.48.0`, and encounter `v0.82.0`.
`session/types.go` defines the body, `participation.go` defines the progress,
and `spare_the_dying_test.go` verifies public casting, action payment without
slots or dice, persistence, Story replay, private status, and stable turn
advancement for dying and already-stable recipients.

Spare the Dying clears both counters and leaves the target stabilized at zero
HP; this result is neither healing nor revival. Before/after may both be
`LIFE_STATE_STABILIZED`. It travels through the existing
`EVENT_KIND_ACTIVATION_RESULT` / `Event.activation_result` in live events and
Story, preserving the provider's event order. There is no new event kind,
death-save roll, or CastResponse result projection.

The authenticated-owner `v1alpha2.encounter.CharacterData` already carries
`hit_points = 10`, `life_state = 15`, and `death_saves = 16`. Its existing
privacy restrictions remain applicable. `Participant.life_state/death_saves`
also already use the shared types. No private-sheet fields need adding.

API adoption: after this proto PR is merged and its generated SDK tag is
published, record that actual tag in the handoff and pin it alongside verified
session `v0.86.1`. Map `ActivationResultBody.Stabilized` to the `stabilized`
oneof arm in the converter shared by live stream and Story. Copy every field,
including zero HP/counters and false `dead`, and populate `progress`; do not
route it through `healing_applied` or infer life state from HP. Validate dying
and already-stable recipients through both delivery paths and private-sheet
refresh. Browser acceptance must show stabilization without healing, revival,
or dice and preserve ordered narration. API/browser acceptance is outstanding;
this PR does not change consumer pins. The released proto version remains
pending merge/publication and must not be guessed from the previous tag.

Preparation, monster stabilization, and timed natural recovery remain deferred.

## Intimidate

`service.proto` adds `rpc Intimidate(IntimidateRequest) returns
(IntimidateResponse)`, `types.proto` adds `VERB_INTIMIDATE = 8`, and
`events.proto` adds `EVENT_KIND_INTIMIDATED = 32` with the `Intimidated
{ actor = 1, target = 2, dc = 3, total = 4, beaten = 5 }` body at `Event.body`
arm 38. Design: [rpg-project#454](https://github.com/KirkDiggler/rpg-project/issues/454),
`rpg-project/ideas/shenanigans/intimidate.md`.

**It merges ahead of its SDK**, the way the combat turn did (see below), and
for the stated reason rather than by accident: the design's order of work puts
the contract first so the toolkit, `rpg-api` and web legs can draft against one
agreed shape on pseudo-versions. Every field here has a named counterpart in
that design's Components section; nothing was invented at this seam.

`IntimidateRequest` is `{ session, member, target }` — `UnlockRequest`'s shape
with a creature where the door was. It carries no `declaration_id`, unlike
`Attack`, `Activate`, `Cast` and `React`: each of those echoes a selector
because each picks from a set, and this verb has none. `Afford` still compiles
and prices the row, which is what a `Verb` value has always meant. The caller
names no approach either, the law `UnlockRequest` states (rpg-project#350).

`IntimidateResponse` is `{ paused = 1, optional roll = 2, saved = 3,
delivery = 4 }` — an ack carrying only what is the caller's alone, plus the
seam's two S6 reports.

**The response and the beat are not two copies of the truth.** The draft of
this message was `UnlockResponse` field for field, with `beaten`, `total` and
`dc` on it beside the same three numbers on the beat. Kirk cut them
(rpg-api-protos#339): the outcome of this verb is the `Intimidated` beat on the
log, the way a find is `DOOR_REVEALED` on the searcher's own stream and
`SearchResponse` says nothing, and **everyone reads that beat, the actor
included**. A response repeating the numbers would be a second, differently
shaped account of one throw, and two accounts of one roll is how a client
learns to disagree with the table about what was rolled. `UnlockResponse`'s
`beaten` / `total` / `dc` are the older shape, not a precedent.

`paused` and `roll` survive the cut because the offer window is the caller's
alone: the question — spend a Bardic Inspiration on this? — is asked of them
and nobody else, it exists *before* any beat is published, and no witness is
entitled to know it was asked. `saved` and `delivery` stay at zero while
`paused`, because nothing has been written yet (`CastResponse`'s law for the
same pair).

All the numbers live on the beat. `Intimidated.dc` is **the target's own**:
authored on its placement when the author listed approaches, and otherwise
derived as passive Insight — 10 + Wisdom modifier, plus proficiency when the
definition lists Insight. That derivation is the living world's "passive is
derived, never stored" rule applied to a monster; a goblin's is 9. A client
renders the number and never derives it, and it never reads `beaten` off
`total` against `dc` either — the law `Saved.succeeded` and
`DeathSaveRolled.outcome` keep, because the day a rule changes what beating a
DC means, every client that derived it is wrong at once.

**Nothing says what the threat did.** A beaten check lands an intimidate deed
on the witnesses and stops there; what the deed is worth belongs to the
threatened creature's own mind, and the same threat sends a coward running and
brings a berserker at you. The outcome therefore reaches clients as that
creature's next turn — `Moved`, `Struck`, `TurnEnded`. The design records a
"fleeing" flag on the response as a cut that broke, so it is not proposed
again.

The beat is published **beaten or not**, to every member whose sight reaches
the actor's cell — exactly the set a beaten threat lands its deed on. That
audience rule is `landAttack`'s, and the publish-either-way rule is `DOOR`'s.

**The two reports are on, and Unlock's omission is not the precedent there
either.** S6's law as this repo states it reaches *every* mutating verb at this
seam, and `ActivateResponse`, `CastResponse`, `SearchResponse` and
`LootResponse` all keep it. A beaten threat lands a deed on the witnesses,
teaches the fact the author asked for, and publishes a beat — three writes, any
of which can half-fail, which is exactly the case the law exists for
(rpg-api-protos#339).

## The front room goblin

`service.proto` adds `rpc Persuade(PersuadeRequest) returns
(PersuadeResponse)`, `types.proto` adds `VERB_PERSUADE = 9` and
`Sighting.stance = 10`, and `events.proto` adds `EVENT_KIND_PERSUADED = 33`
with `Persuaded { actor = 1, target = 2, dc = 3, total = 4, beaten = 5 }` at
`Event.body` arm 39, plus `EVENT_KIND_ANSWERED = 34` with `Answered { creature
= 1, verb = 2, beaten = 3, roll = 4, of = 5, entry = 6, word = 7, say = 8,
fact = 9 }` at arm 40 and the `AnswerWord` enum it reads. `fact` is
**deprecated and never filled** — see below.
Design: [rpg-project#458](https://github.com/KirkDiggler/rpg-project/issues/458),
`rpg-project/ideas/shenanigans/front-room-goblin.md` (rulings R1–R4 closed by
Kirk 2026-09-17).

**It merges ahead of its SDK**, as Intimidate did and for the stated reason:
the design's order of work puts the contract first so the toolkit, `rpg-api`
and web legs draft against one agreed shape on pseudo-versions.

`PersuadeRequest` is `{ session, member, target }` and `PersuadeResponse` is
`{ paused = 1, optional roll = 2, saved = 3, delivery = 4 }` — Intimidate's
two messages field for field, with Persuasion where Intimidation was. Nothing
was reconsidered at this seam: **the response never duplicates the beat**, so
`beaten`, `total` and `dc` are on `Persuaded` alone, and what survives on the
response is the offer window, which is the caller's and nobody else's, plus the
two S6 reports.

**`VERB_PERSUADE` is the first verb offered on the world clock as well as the
turn clock** (R3). Every value above it is a turn-clock row, and Afford answers
`SHORTFALL_REASON_NOT_YOUR_TURN` to everyone else. The front room has no fight
and therefore no turn, so the row is compiled and priced on the world clock
too, where Search and Unlock already spend. No new `ShortfallReason` value was
needed: `NOT_YOUR_TURN` is the refusal for a verb that wants a turn the member
does not have, and a member on the world clock has none.

**`Persuaded` and `Intimidated` mirror each other on purpose.** One shared
"skill check beat" with a verb field to discriminate on was considered and
rejected: a client switching on `Event.body` gets a typed verb out of the arm
it matched, and against a shared body every consumer would branch twice — once
to find the arm, once to read the discriminator. The cost of mirroring is five
field numbers. A third social verb joins as a third body.

**`Answered` is the second of the design's two rolls.** The player's check
publishes `Intimidated` or `Persuaded`; the world then rolls one entry of the
author's weighted table and publishes this. R1 puts the die on the beat: `roll`
is the throw, `of` what it was thrown against (weights are relative and an
author writes 3 and 1 or 70 and 30, so the total is the engine's sum — since
the creature's table below, that sum is over the temperament-loaded weights),
and `entry` the zero-based index into the author's own list, so a builder can
highlight the line that fired. A story renderer shows `word` and
`say` and ignores the rest; the debug log shows all of it, which is the
full-data-down-the-log rule every beat here keeps until v1.

It is **not the `React` verb, which is the D&D reaction.** `VERB_REACT` is the
rules' reaction — a window a player answers with the fight frozen on it; this
is a creature answering, rolled by the world, freezing nothing.

**The wire says "answer" where the design doc says "reaction table", and that
is deliberate.** The beat was drafted as `Reacted` and renamed before merge:
Reaction is a rules term this seam already spends on `VERB_REACT`, and a body
arm named one letter from it would be read as an opportunity attack by every
client that switched on the arm. The design's prose keeps its own word; the
contract does not borrow it.

`AnswerWord` carried only the words that shipped in this slice — `FACT` and
`FLEE`; the creature's table below adds the four time words. The design names
`alarm`, `lure`, `pretend` and `patrol` as words the vocabulary will take and
they are deliberately absent: a value arrives with the slice that can make a
creature do it, the way a `Verb` value arrives the day the SDK gates the verb. `say` is the author's line carried verbatim; the engine never
composes it, and empty means the author wrote none.

**`tell` collapsed into `FACT` rather than being deferred.** The design lists
it separately as "the party learns a fact, possibly false", but teaching a fact
is exactly what `FACT` already does, and the "possibly false" half has no
engine meaning: **a fact is an id and nothing else**, so there is no truth bit
for a second word to set differently. Two words producing one behaviour would
have been a distinction every consumer branched on and no engine could honour.
Whether a creature was lying lives in the author's `say` line and in what the
party finds when they walk into the room — a truth bit on the beat would hand
every client the answer to the bad directions the author wrote, and intel is
testimony, held per observer, where a false one has to look exactly like a true
one to whoever received it.

### `Answered.fact` is deprecated and never filled

**A fact never rides a broadcast beat** (Kirk, 2026-09-17, rpg-project#458).
The field shipped one PR ago as "the fact id taught", and that was the mistake:
a learned fact is **per-observer knowledge**. When the world's answer teaches
one, the members who were there learn it and the members who were not do not,
and the same holds for a member who arrives later or never looks. `Answered`
has one body delivered to an audience, so a field on it can only say the same
thing to everybody — it either tells a member something they have not learned,
or it says nothing and a member who *did* learn cannot tell that apart from a
beat where no fact was taught. The knowledge laws this contract keeps
everywhere else (`Seen`, `Sighting`, `Discovery` — knowledge addressed per
recipient, never broadcast) were not applied here, and this field is where that
shows.

`rpg-api` leaves it empty on every `Answered` it publishes, and a client reads
it as absent rather than as "no fact was taught". The field carries
`[deprecated = true]`; it is **not removed and 9 is burnt**, because a field
number is never reused and a type never changes in place on this seam.

**The only lawful road is a per-viewer "what I know" projection, and it is not
built.** Facts a member has learned belong on a read addressed to that member,
the way a sighting is, where absence means "I have not learned it" and presence
means "I have" — two claims this field cannot make. Nothing is added to stand
in for it: a second broadcast field with a recipient list would be the same
error with more wire, and the missing projection is a cost not yet paid rather
than a gap to paper over.

**Nothing about the world stopped working.** The engine teaches the fact
exactly as before and a disposition's `until` predicate reads it exactly as
before; when a pair flips, that arrives as `STANCE_CHANGED`, which is
truth-grain and broadcast-safe because a stance is the run's own fold rather
than anybody's knowledge. `ANSWER_WORD_FACT` still says a fact was taught to
whoever was there — only *which* one is no longer claimed.

**`Sighting.stance` is what one viewer believes, not what the roster says.**
The ring a client draws today is read off the roster and is the same colour for
everybody; this field is the perception law applied to a stance, and it rides
the per-viewer sighting for the reason the sighting doc already gives — the
seam must not state a fact a viewer's stale view could be wrong about, because
that is exactly what an illusion has to be able to lie about. It sits beside
`name` and `kind` rather than inside `Seen`: `standing` and `equipment` are
facts of the sight channel, and a belief is a fact of the observer. By default
it equals the derived stance, so with no deception in play every viewer's word
is the pair's folded stance and the ring is unchanged. An authored `pretend`, a
later slice, is where belief and truth diverge, and it adds no field. It is
presentation only and decides nothing about who may be attacked. Empty means
the observer has no word for it, which is not `neutral`. **Nothing was added to
`PublicMemberInfo`**, which is the whole point.

## The creature's table

`events.proto` turns the answer beat into the whole picture of a creature's
pick: which table was rolled, what the roll was thrown against once the
creature's temperament had loaded it, and every line that was eligible.
`AnswerWord` gains `HOLD = 3`, `ATTACK = 4`, `TOWARD = 5` and `AWAY = 6`; a new
`AnswerKey` enum carries `UNSPECIFIED 0, INTIMIDATED 1, INTIMIDATE_FAILED 2,
PERSUADED 3, PERSUADE_FAILED 4, TIME 5`; a new `Temper` enum carries
`UNSPECIFIED 0, NONE 1, SOLDIER 2, COWARD 3, AGGRESSIVE 4`; a new `AnswerCandidate
{ entry = 1, weight = 2, percent = 3, loaded = 4 }` carries one line of the
loaded table; `Answered` gains `key = 10`, `candidates = 11` and `temper = 12`
and deprecates `verb = 2` and `beaten = 3`; and `EVENT_KIND_TEMPERED = 35`
arrives with `Tempered { member = 1, temper = 2, roll = 3, of = 4,
faction = 5 }` at `Event.body` arm 41.
Design: [rpg-project#465](https://github.com/KirkDiggler/rpg-project/issues/465),
`rpg-project/ideas/creature-table/design.md` (rulings R1–R8 closed by Kirk
2026-09-18).

**It merges ahead of its SDK**, as Intimidate and the front room goblin did and
for the stated reason: the contract goes first so the toolkit, `rpg-api` and web
legs draft against one agreed shape on pseudo-versions.

**The table is rolled when a creature merely has time, which is why `verb` plus
`beaten` had to go.** Those two fields multiplied to exactly the four social
keys, and there is no `(verb, beaten)` pair meaning "it was this creature's
turn": a time pick would have arrived as an unspecified verb with `beaten`
false, which reads as a threat that failed and never happened. `AnswerKey` says
all five with one field. Both deprecated fields are **still filled on every
answer to a social key**, so a reader written against the shipped shape keeps
working, and **never filled for `TIME`**. Neither is removed and neither number
is reused.

**A time pick rides the same beat as a social answer** rather than getting a
second one. One table, one roll, one body: a client that narrates an answer
already narrates a creature's turn, and `key` is how it tells them apart.

**`temper` is on every pick, not only on the beat that dealt it.** A
temperament is a weight profile and nothing else — a map from table word to
multiplier — so a reader holding one `Answered` can say why the coward ran
without joining back to `Tempered`, and a creature whose `temper:` was authored
rather than dealt raised no `Tempered` to join to.

**It is an enum, for the reason `AnswerWord` and `AnswerKey` are.** The design
seals the set at three words and says in as many words that there is no fourth,
so the vocabulary is the contract's to carry and a client switches on it
exhaustively rather than string-matching content. **The multipliers are not on
the wire and never will be**: which factor a profile gives each word is content
the rulebook holds beside the default tables and a walk tunes, and what a
profile did to a particular roll is already carried exactly, per line, as
`AnswerCandidate.percent`. The enum names the profile; it does not describe it.

**An untempered creature is `NONE`, never `SOLDIER` and never `UNSPECIFIED`.**
`NONE` and `SOLDIER` multiply identically, so that distinction costs a reader
nothing arithmetically and keeps the one thing they do not share: `SOLDIER`
means a placement or a faction's mix named that word, and `NONE` means nobody
did. **Having no temperament is a real answer, so it gets its own word** and
zero keeps the meaning it has everywhere in this file — the producer failed to
set one, a defect. That is the shape `Slot` already uses for the same reason,
`SLOT_NONE` beside `SLOT_UNSPECIFIED`, with the projection mapping the empty
value to `NONE` explicitly rather than letting it fall through. A rulebook word
the projecting build cannot name is **a refusal, never a quiet demotion to
`NONE`**: demoting would publish a claim about the world where the truth is an
admission about the build, and that creature's picks would read as a soldier's
forever after. On `Tempered` the dealt word is never `NONE` or `UNSPECIFIED` —
that beat exists because a mix was rolled and produced one.

**`candidates` carries the arithmetic, not the result alone.** Each line has the
author's `weight`, the temperament's `percent` factor for that line's word, and
their product `loaded`; `of` is the sum of `loaded` and `entry` names the line
that fired. An entry whose `when` did not hold is **absent from the list, not
present with weight zero** — "was never on the table" and "was on it and lost"
are different facts, and a reader has to be able to tell a goblin with nothing
to run from apart from a goblin that rolled badly.

**`loaded` is `weight × percent` undivided, so the die's scale moved.** Dividing
by 100 would turn a coward's half-weighted `1` into `0` and drop the line out of
its own table, so the scale is hundredths of a weight and `roll` and `of` live
on it too: an untempered 70-and-30 table now rolls against 10000 rather than
100. The ratios were always the meaning and the absolute number never was a
percentage, but a consumer printing the face should know it grew two digits.

**`EVENT_KIND_TEMPERED` is placement-scoped like `ARRIVED`** and audienced the
same way — everyone in the run. What a creature is made of is not anybody's
private knowledge, and the deal happens at spawn, before a member could have
perceived anything. **Only a dealt temperament raises it**: a placement that
names `temper:` outright rolled nothing, so absence means "not dealt" rather
than "no temperament", and that creature's word still reaches every reader on
`Answered.temper`.

**The beat names the die's entity.** `faction = 5` is whose mix was dealt, and
it is there because every dice pool on this seam names the entity whose rule
threw it (rpg-project#463). The mix belongs to the faction, so the faction
threw; `member` is who the word landed on. A reader holding the roll without
the thrower could not say which mix produced it.

**`EVENT_KIND_TICK = 7` is untouched and stays body-less.** The world clock is
the toolkit's to advance; nothing on this seam changed to carry it.

### The `Stayed` beat — a routed walk that moved nobody

`EVENT_KIND_STAYED = 38` arrives with `Stayed { member = 1, cause = 2,
why = 3 }` at `Event.body` arm 44. It is appended when a creature is sent
somewhere and does not move: the ordered cell was unreachable, or the creature
was already standing where it was sent, so the route came back with no path and
the turn ended where it began. From Kirk's walk of the front room.

**The silence was costing a round.** The world clock charges a round per driven
creature whether or not anybody moves, and a walk that moved nobody used to
produce nothing at all — so the log could not tell a creature that was never
asked from one that refused from one sent somewhere it could not reach. The
bandits spent rounds and narrated none of them. Every one of those cases now
says so.

**A fact about the world, not a malfunction**, which is why it is a beat rather
than an error: a creature with a wall at its back has obeyed its orders, and
the turn is over.

**`cause` is the engine's own reference string** — `<module>:<type>:<id>` — so a
creature walking under its own orders is distinguishable from one being shoved,
commanded or routed by a spell. It is a ref rather than a sentence because it
is the same question every routed walk already answers, required exactly so an
observer is never told a creature walked for no reason. This beat says it did
not walk; `cause` is why it was trying.

**`why` is the route's own refusal phrase, verbatim** ("is blocked by
dnd5e:props:pillar"), for the debug log — the engine still composes no prose for
a story renderer. **Empty is an answer, not a missing one**, and it is the
commonest case: the route had nowhere strictly nearer to offer, which is its own
reason rather than a blocker it could name.

**No cells on it, deliberately.** Nothing moved, so there is no from and no to;
where the creature stands is what the roster and the atlas already answer, and a
position here would be a second copy of a fact nothing changed.

Placement-scoped like `ARRIVED` and audienced the same way, everyone in the
run: a creature standing still is not anybody's private knowledge, and the
party's reading of the world clock depends on knowing a round went by with
nothing in it.

## Paid cast misses

`events.proto` adds `EVENT_KIND_CAST_MISSED = 31` and the `Event.body`
arm `cast_missed = 37`. `CastMissed` carries only `actor = 1`, the named
`target = 2`, and the existing `SpellRef spell = 3`. This transcribes
`EventCastMissed` / `CastMissedBody` from released
[session v0.82.0 (rpg-toolkit#1712)](https://github.com/KirkDiggler/rpg-toolkit/pull/1712),
backed by [encounter v0.79.0 (#1711)](https://github.com/KirkDiggler/rpg-toolkit/pull/1711).
The provider preserves this body through live delivery and saved-story replay.

`Cast.targets` retains request order; subsequent per-target `CastMissed`,
`Saved`, and `ActivationResult` beats retain that order even for mixed
misses/effects. A missed target has no save or effect for that cast. For example,
targets `[ally-a, ally-b, ally-c]` can narrate `Cast`, an effect on ally-a,
`CastMissed` for ally-b, then an effect on ally-c. Consumers must not gather
misses into a separate batch. The provider rejects contradictory outcomes before
recording; the proto carries the resulting facts.

The strike-specific `Missed` body remains distinct: a gateless cast miss has
no attack roll, AC, aimed/actual position, or inferred reason. `SpellRef` carries
the supplied reference and name (for example `dnd5e:spells:bless` and `Bless`);
there is no Bless-specific enum. Existing ordered targets, spell choices,
source-qualified condition bodies, and `Shortfall.available/why/text` cover
the rest of this slice.

`CastResponse` remains unchanged. Cast outcomes reach clients through events;
the toolkit's internal `CastOutput.MissedTargets` convenience projection is not
a second wire account of those outcomes.

Consumer adoption follows the published proto SDK release:

- **rpg-api:** pin the released Go SDK and map `session.EventCastMissed` plus
  `CastMissedBody` to the new kind/body in both stream and story conversion.
  Copy actor, target, and spell directly, retaining recipient-local sequence
  and event order. API/SDK setup explicitly defaults the host's
  `Session.Config.StaleTargetPolicy` to `refuse`, with `attempt` as an override,
  as already approved. That configuration belongs in host setup, never generated
  protobuf code or a player-selectable request field.
- **rpg-dnd5e-web:** adopt the published TypeScript SDK after the API provider
  is available, and render `castMissed` in the ordered feed and replay using the
  named actor, target, and spell. Do not render an attack roll or guess why it
  missed. Verify mixed and all-missed casts without duplicate response narration.

These consumer changes and pins are follow-on work. The root Cleric acquisition
slice in toolkit #1713 is not a prerequisite for this additive contract.

## Captured normal and emissive adjustments

`session/presentation/material/v1alpha1/types.proto` supplies the shared
`MaterialChannelAdjustment` leaf to snapshot and live geometry contracts.
Each row names a unique nonblank `target_id` and at least one channel. An absent
channel message means the effective complete look's authored default. A present
`ChannelAdjustment` selects either an explicit `off` or a finite positive
`multiplier`; a present message without a oneof value is invalid. Explicit one
remains explicit, and Off carries no multiplier.

The containing owner supplies custody: `PublicMemberInfo.material_channels = 11`
is the observer-captured body appearance; `PropPresentation.material_channels = 11`
follows permitted static or observed mutable props; `AtlasStructuralWall.material_channels = 13`
follows the permitted wall; `DoorFramePresentation.material_channels = 3` is an
independent fixed-frame capture. Snapshot/live geometry preserve the same value.
Remembered copies are not enriched from live members, props or source documents;
unknown observations carry no facts and concealed parents need not be disclosed.

These values contain no resource paths, replacement maps or illumination rules.
The provider verifies target eligibility, representation bindings and ranges.
Multipliers preserve the effective authored normal basis or emissive tint and
cannot activate source-zero emission. Empty legacy lists retain defaults.

## Observed body appearance

`PublicMemberInfo.appearance_ref = 9` is an optional opaque appearance identity,
independent of `monster_ref` (the rules/template identity) and faction. Toolkit
projects it from the recipient's captured sight testimony, not current hidden
member data or a freshly loaded authoring document. Remembered appearance stays
captured; a never-seen NPC has no roster row.

An empty ref preserves legacy model resolution. A nonempty ref uses exact catalog
lookup; an unavailable explicit ref is a diagnostic, not a fallback to another
model. API only copies the field. No new stats/faction messages, asset paths or
binary content accompany it. The contract does not by itself claim provider or
consumer implementation.

## Observed default activity

`PublicMemberInfo.default_activity_ref = 10` carries an optional authored
presentation default independently of body appearance and rules identity.
For example, `dnd5e:activities:thoughtful` names an activity defined by the asset
provider. Toolkit validates reference structure and captures the value with
sight testimony; session projects that captured value and API copies it.
Remembered observations do not acquire a newer live/source value. A never-seen
creature remains absent from the public roster.

Empty means no explicit captured override, including legacy observations, so
the consumer uses the appearance provider's declared default. An unsupported
explicit reference is a named diagnostic, not a different activity selected by
guesswork. The field does not carry the current animation phase, clip filenames,
playback speed, turn timing, or a new command. No gameplay rule reads its value.

This additive field declares the wire contract; it does not by itself claim
provider persistence, studio controls, or renderer transitions are integrated.

## Counted response activity (v1alpha2)

`dnd5e.api.session.v1alpha2.TableAnswer.activity = 12` optionally carries an
`ActivityCue { ref, cycles }`, including on the answer nested in `Speech`.
It is the selected response's captured cue, not a client inference from the
question, its wording or a later authoring-document read. Absence means no cue.
A present cue requires a nonempty provider-owned reference and a positive
uint32 sustain-cycle count; zero does not mean forever. Enter/Exit do not count.

The existing presentation cursor starts the cue with the live response. The
existing body sequencer owns completion and return to the configured default.
Movement or a newer request discards unfinished cycles, and arrival does not
resume them. Catch-up retains the recorded data without replaying the animation;
remembered/hidden bodies and lost render lifecycles must not acquire a live cue.
Unsupported activity/body combinations are diagnosed, never silently replaced.

This message carries no playback clock, clip names, movement or rules authority.
API maps it literally. The additive wire contract does not itself establish
provider persistence, Studio controls or renderer integration.

## Public roster customization

`PublicMemberInfo.customization = 7` remains the public identity shelf and now
projects `Customization.hair = 1`, `Customization.outfit = 2` and
`Customization.body_ref = 3` with the same semantics as character creation.
An empty body reference preserves the original default; a nonempty string
selects a cosmetic variant. This player choice is not the authored NPC
`PublicMemberInfo.appearance_ref = 9`. Customization
belongs beside public name/body identity: peers may render the hair and outfit
intent a member chose, while hit points, ability scores, inventory, features,
conditions, resources, and all other sheet/rules data remain behind the
character service's owner gate.

The toolkit owns semantic validation and public projection for both Hair and
Outfit. The API performs pure protobuf/toolkit conversion and delegates without
interpreting customization values. The nested presence contract is preserved
across that projection: absent Hair messages, selections, color, and roughness
use provider defaults; absent Outfit messages and optional channels preserve the
provider-authored channel. Present `style_ref` and packed sRGB values are
carried as intent. `none` explicitly requests no style. A present
`StyleSelection` with no oneof arm is semantically invalid; toolkit validation
owns that refusal and the API passes the shape through for delegation.

This is a schema contract for the toolkit and later API/web consumers. It does
not claim that runtime persistence or roster projection has landed.

## One map — the ruling arrived

Design §0 recorded Kirk's ruling that *"the encounter has rooms but projects
the absolute geo of the dungeon so the session package sees it as all one
map."* When #222 landed, that was still the seam's **destination**, and the
contract carried room IDs plus a transitional `Traverse` RPC. It is now the
seam's **state**, delivered across three toolkit releases:

| release | what changed |
|---|---|
| `session/v0.10.0` | the Atlas became one map — no per-room decomposition, one grid for the field, cells sorted by coordinate |
| `session/v0.11.0` | joins, placements and outcomes went roomless — `Member` trades its room ID for an absolute `position` |
| `session/v0.12.0` | a walk crosses a doorway; the `Traverse` verb retires |
| `session/v0.13.0` | a client can ask where it stands — the `Where` read arrives (purely additive) |
| `session/v0.14.0` | the seam speaks one map to the last frame (rpg-toolkit#1053) |
| `session/v0.15.0` | **a fight can be lost, and the seam says so** — `DissolveByDefeat` and `EventDowned` arrive (rpg-toolkit#1079) |
| `session/v0.16.0` | the swing notices its own kill (rpg-toolkit#1083) |
| `session/v0.17.0` | **a second swing costs something** — the action economy starts refusing (rpg-toolkit#1097) |
| `session/v0.17.1` | the walk speaks only absolute positions (rpg-toolkit#1059) |
| `session/v0.18.0` | **the new Atlas** — props that say what they are, replacing bare occluder coordinates (rpg-toolkit#1130) |
| `session/v0.19.0` | the hex-orientation correction lands (rpg-toolkit#1141/#1143/#1145) — no contract change; every served cell of a hex map moves |
| `session/v0.20.0` | **the atlas says which way its hexes point** — `Atlas.Layout` (rpg-toolkit#1140, ADR-0040) |

Consequences for this contract, all live:

- **No `Traverse` RPC.** It is gone, not deprecated — there is no SDK verb
  behind it. A doorway crossing is an ordinary step of `Move`.
- **No room ID anywhere on the seam.** `JoinRequest`, `Member`,
  `MemberOutcome` and `AtlasDoorway` all speak cells.
- **Every position is dungeon-absolute**, uniformly. There is no room-local
  frame left on this contract to get wrong.

## RPCs

Twenty-three, mirroring the exposed SDK verbs one-for-one plus the stream.

| RPC | SDK verb | Request:Response | Notes |
|---|---|---|---|
| `Join` | `Join` | `JoinRequest:JoinResponse` | Players only. Takes an absolute cell — a caller places somebody on the map, not in a chamber |
| `Exit` | `Exit` | `ExitRequest:ExitResponse` | Returns the knowledge that leaves with the member (`carry`); last member out auto-closes the encounter (`closed`) |
| `GetSeat` | `GetSeat` | `GetSeatRequest:GetSeatResponse` | Read-only: the run (`session`) holding a character, asked by character id. `NotFound` when the character holds no live seat (never seated or cleared); a successful response always has a non-empty `session`. A client refused launch with `FailedPrecondition` "seated in another run" reads this and offers `Exit` on that run; the server never exits a character during launch |
| `Move` | `Move` | `MoveRequest:MoveResponse` | A **path**, not a destination; crosses doorways as ordinary steps. Fewer `steps` than requested `path` is an answer, not an error. **On the turn clock it spends** (rpg-toolkit#1169): only the active member walks (`ErrNotYourTurn`), and the whole path is priced at 5 ft/cell and paid before the first step (`ErrCannotAfford`, "movement: N ft needed, M ft left"). Both `FAILED_PRECONDITION`. The old blanket in-a-fight refusal (`ErrInBubble`) is gone from this verb |
| `Attack` | `Attack` | `AttackRequest:AttackResponse` | Character attackers only in v1. **It spends now** — a second swing can be refused with `ErrCannotAfford`. `Afford` announces not-your-turn, DOWNED, unreadable dependency, no-target-in-reach, and action-budget blockers first. DOWNED blocks Attack and Move, not End Turn. An empty hand is **not** a refusal — it swings `dnd5e:weapons:unarmed-strike` (rpg-toolkit#1168). Response carries the same full-ref `AttackRef` selected from the declaration and recorded by Struck/Missed |
| `DeathSave` | `DeathSave` | `DeathSaveRequest:DeathSaveResponse` | Requires the current non-empty Death Save declaration ID. The response carries the authoritative d20, typed provider outcome/continuation, provider-derived progress/remaining counts, actor-local `seq`, and one opaque generated `presentation_id` shared with every witness event |
| `Turn` | `Turn` | `TurnRequest:TurnResponse` | Asked of a **member**, never of the session. See below. Carries `participants[]` beside `order[]` — name, kind, standing, active per member (rpg-toolkit#1137) |
| `Afford` | `Afford` | `AffordRequest:AffordResponse` | Nested compiled offers, not a flat target list and not remaining currencies. A compiled Attack carries non-empty `id`, the sole `AttackRef`, `target_kind = MEMBER`, and every current live-sight member except the actor exactly once. Move uses `PATH` and display/context-only `remaining`; End Turn uses `NONE`. Early per-verb blockers remain rows with empty ID/detail and authoritative `why`. `available` is the full per-verb gate. Empty on the world clock is the answer |
| `EndTurn` | `EndTurn` | `EndTurnRequest:EndTurnResponse` | No "end the current turn" form, for the same reason `Turn` takes a member |
| `Dissolve` | `Dissolve` | `DissolveRequest:DissolveResponse` | Cause required. The fight is reached *through* a member, because a fight has no name |
| `End` | `End` | `EndRequest:EndResponse` | Declared external endings only — `NotFound` means the key was never on the menu |
| `GetStatus` | `Status` | `GetStatusRequest:GetStatusResponse` | Encounter-wide, never per-member |
| `GetStory` | `Story` | `GetStoryRequest:GetStoryResponse` | The resync source of truth |
| `GetKnowledge` | Observer snapshot (provider adoption pending) | `GetKnowledgeRequest:GetKnowledgeResponse` | Coherent known atlas, latest view, own position/holdings, known public identities and recipient-local seq |
| `GetView` | `View` | `GetViewRequest:GetViewResponse` | Current/remembered creatures, mutable props and door state; creature sightings skip self |
| `GetWhere` | `Where` | `GetWhereRequest:GetWhereResponse` | The caller's own cell; no roster-of-positions read |
| `GetAtlas` | `Atlas` | `GetAtlasRequest:GetAtlasResponse` | Fixed known-room records; cache and merge room reveals |
| `GetRoster` | Observer public identities (adoption pending) | `GetRosterRequest:GetRosterResponse` | Self and known creatures, not unobserved identities; member-scoped |
| `GetDoors` | Legacy door read | `GetDoorsRequest:GetDoorsResponse` | Deprecated; individual knowledge uses current/remembered `GetView.doors` |
| `Interact` | `Interact` | `InteractRequest:InteractResponse` | Reaches a placed `MEMBER_KIND_WORLD` member and reports identity plus resolved vendor stock, if any. See "World NPCs" below |
| `StreamEvents` | `EventStream` | `StreamEventsRequest:stream Event` | Per-recipient projections |

**No `StartSession`, no `Spawn`, and no `PlaceNPC`**, though the SDK exposes
all three. Creation is the lobby's: `LobbyService.StartEncounter` calls them
in-process (design rule 5). There is no creation RPC here, in v1 or after.

## Death Saves

Session v0.54.0 introduced `VERB_DEATH_SAVE`; the current v0.54.1 contract has
one `DeathSaveRef` on its compiled
`Declaration`, and the dedicated `DeathSave` RPC. The request is only
`session`, authenticated `member`, and required opaque `declaration_id`: no die,
target, state, threshold, or proposed outcome crosses into the provider. Empty,
stale, mismatched, spent, and no-longer-eligible selectors are refused before
entropy or mutation.

`LifeState` is always explicit on each turn `Participant`; optional
`DeathSaveProgress` does not define it. Both are session-owned projections of
provider facts, not another persistence ledger. Progress and its
`successes_needed` / `failures_remaining` values are table-visible, provider-
derived answers. Clients never inspect HP, compare counts to three, or infer
Dying/Stabilized/Dead. The authenticated-owner `CharacterData` reuses these
same two wire types at tags 15/16 so owner and public turn views cannot invent
parallel life-state vocabularies; foreign legacy encounter projections still
withhold all owner-only fields.

`DeathSaveResponse` and the whole-party
`EVENT_KIND_DEATH_SAVE_ROLLED`/`DeathSaveRolled` body expose the same
authoritative roll, typed outcome/continuation, progress facts, and identical
opaque generated `presentation_id`. The token contains no Story/global sequence
and is never parsed. Presentation retries keep that token and the same
already-authoritative result, increment only the presentation attempt, and do
not issue a second game RPC. The presentation service's numeric `authority_seq`
is supplied separately from the actor's recipient-local response `seq` and
each witness's local `Event.seq`; none is encoded in the token.

Continuation is provider instruction after in-bounds settlement:
`END_TURN` invokes the current End Turn declaration, `KEEP_TURN` refreshes
CharacterData/Turn/Afford and leaves the recovered actor active, and
`ALREADY_ADVANCED` refreshes authority without a second mutation.

## World NPCs

`rpg-toolkit#1404`/`#1434` (rulebooks/dnd5e/v0.131.0) added placed,
non-combatant world NPCs to the SDK — a vendor today, any other
`npc.Capability`-tagged content later. This seam's slice of it:

- **`MemberKind` gained `MEMBER_KIND_WORLD`.** A placed NPC shows up in the
  roster like any other member, structurally excluded from combat — never a
  side in a fight, never on the turn clock.
- **`Interact`, not a generic verb reused from the old encounter stack.** The
  earlier `dnd5e.api.v1alpha2.encounter.Interact` (see "Relationship to the
  v1alpha2 encounter service" below) is a different, dead RPC on a different,
  dead service — this one is a fresh transcription of `session.Interact`,
  field-for-field, sharing nothing but a name.
- **`WorldNPCDescriptor.capabilities` and `.combat_policy` are plain
  strings, deliberately not enums.** The toolkit's own `npc.Capability` and
  `npc.CombatPolicy` are open, extensible string types with no fixed catalog
  (today's only capability value is `"vendor"`) — this seam mirrors that
  rather than inventing a closed set ahead of the SDK committing to one.
- **`VendorStockEntry.equipment_type` is also a plain string**, mirroring
  the toolkit's `shared.EquipmentType`. Checked against this repo's existing
  `dnd5e.api.v1alpha1.EquipmentType`/`EquipmentCategory` enums first — neither
  matches the toolkit's coarse vocabulary (weapon/armor/tool/pack/item/
  ammunition), and forcing a fit would mean deriving categorization this
  seam has no business deriving.
- **No `PlaceNPC` RPC.** Placing a vendor into a session is authored dungeon
  content (a `place:` entry keyed by an `npcs:`-namespaced ref, the same
  mechanism monster placement already uses), resolved server-side into a
  `PlaceNPC` call the same way a `monsters:` ref becomes `Spawn` — never a
  caller-facing RPC. See "Known gaps" for what's still open.

## Movement, and the trap in it

A walk crosses a doorway because the far side of a doorway is simply the next
cell along. That is what made `Traverse` unnecessary.

But **adjacency is not permission**, and this is the part worth knowing before
writing a client. A pair of cells can be perfectly adjacent and still have
nothing to walk through. The composition's internal chambers are what create
those gaps, but a client never sees chambers and does not need to — the
observable rule is entirely about cells: the joint is in
`GetAtlasResponse.doorways` or it is nowhere. A route planner must consult that
list as well as `cells`.

Through v0.13.0 the SDK gave that refusal its own sentinel — `ErrNoCrossing`,
*"no doorway joins those cells"* — distinct from `ErrBrokenPath` (the cells are
not adjacent at all) and `ErrBadPosition` (there is no cell there). **That
sentinel is gone as of v0.18.0**, and its removal is worth understanding rather
than working around: on one canvas the composition no longer distinguishes a
walled crossing from a missing cell, so nothing upstream could still produce it.
The SDK deleted it rather than leave a name nothing answers to. A walk stopped
by a wall now arrives as `ErrBadPosition`.

That collapse costs a client something real, and it is filed:
**rpg-toolkit#1135** — a locked door and a bad coordinate currently come back as
the same sentinel, so the tomb's most player-visible beat ("the door is locked,
DC 12") is indistinguishable on the wire from a client bug. `ErrLocked` exists
in the SDK for a door verb this seam does not expose yet; when #1135 lands, the
walk case joins it and nothing on this contract has to change.

> The `MoveInput` godoc warning that stood here — *"A WALK STILL DOES NOT CROSS
> A DOORWAY"*, stale since v0.12.0 and contradicted by its own code — is
> **resolved**. rpg-toolkit#1052 is closed and the paragraph is gone at v0.18.0.

## Room discovery and mutable observations

Individual knowledge has two lifecycles:

- **Fixed rooms:** opening a door reveals the opener's full adjacent-room fixed
  data; first observing part of a room also reveals it to that observer. Floor
  behind an opaque altar is included. Unknown rooms remain absent. A further
  closed door does not reveal its next room. Fixed records stay known when
  visibility is lost; LOS-clipped geometry discovery is outside this first slice.
- **Mutable subjects:** creatures, movable/holdable props and door state use
  current/remembered observations. A chest behind the altar is absent until
  observed. Unseen pickup/closing does not refresh another observer's memory;
  observing the former placement empty supplies an explicit correction, not
  the object's destination or carrier.

`GetKnowledge(session, member)` restores one coherent saved observer answer.
It reuses GetAtlas/GetView/GetWhere/GetRoster responses in their existing files,
plus own holdings and a recipient-local seq. `ROOM_REVEALED` kind 41/body arm 47
reuses the existing `RegionRevealed` payload, extended with fixed doorways,
footprints and exits. Its message is shared rather than deprecated; the old
REGION_REVEALED kind/arm stay deprecated and no fields move. First-slice rooms
use named AtlasRegions, with absolute coordinates rather than room-local frames.

`GetView.props` uses PropSighting with the existing cell or footprint shape;
`GetView.doors` uses DoorSighting. Both retain observation currency. The existing
Sighted member lists remain unchanged; `knowledge_changed = 4` signals a GetView
refresh when prop, door or sight-area observations change, even with empty member
lists. No whole-atlas replacement/refetch is required by normal discovery or
mutable observation. Legacy narrative beats are not parallel mutable-state
patches. Existing StreamEvents/GetStory carry delivery and recovery; no new
transport or readiness metadata is introduced here.

This is schema-first. Provider discovery, observation support, persistence,
recovery sequencing, permitted appearance/source protection and the authenticated
two-player walk still require runtime work. Schema gates do not establish them.

## Permitted prop presentation

`PropPresentation` supplies the existing prop renderer's input without exposing the
builder document: identity, opaque asset reference, planar origin and elevation in
canonical feet, canonical facing in degrees, positive visual height scale, label,
optional visual point light and optional supplied gameplay DoorID. It carries no
blocker or editor hierarchy. Collider dimensions/offsets never determine art pose
or scale. The renderer converts units and facing once and uses its asset catalog.
An absent door observation means unknown state, not a closed leaf. Presentation
IDs use the same PropID namespace as legacy props/placed rows and sighting shapes;
matching IDs denote one object whose legacy visual is replaced, not duplicated.
Opening-attached doors render only through `AtlasStructuralDoor` and never also
through `PropPresentation`; producers enforce that exclusion rather than asking
clients to infer a tie-break from incompatible IDs.

Fixed records ride `GetAtlasResponse.prop_presentations` (field19). Existing
`RegionRevealed`/`ConcealmentRevealed` carry full introductions/upserts under the
same name (field13); absent collections add nothing and do not delete old entries.
Provider selection includes decorative props with no mechanical declaration, but
never unpermitted room contents or explicitly concealed identities. A record's
presence is permission already decided by toolkit, not a client-side visibility
instruction. Validate complete updates before applying them. Numeric fields must be finite.
Present lights require an offset, valid RGB color and positive range even when
disabled. Offsets/elevation/intensity default to zero, enabled to false; no asset
style is guessed. A sighting with both observed-empty and a presentation is malformed
and refused, not silently stripped. Fixed collections are sorted by PropID.

Mutable appearances instead ride `PropSighting.presentation` (field8), captured
with the observed pose and its existing currency. An observed-empty sighting has
no presentation. Remembered objects keep the captured record; neither a later live
pose nor edited source may enrich it. Historical reveal records likewise retain
original-recipient content. Appearance is separate from the authoritative placement,
and a visual point light supplies no mechanical illumination or sight facts.

This is additive contract work, not evidence of a shipped renderer repair. Legacy
encounters without captured appearance omit the records; clients must not fetch
full YAML or infer the missing ref from a collider. Providers and consumers adopt
CI-published bindings, and joined snapshot/event/reload rendering must be verified.
The deprecated `room_scene_json` stays deprecated. No new RPC is introduced.

## The Atlas

`GetAtlasResponse` remains one map in one coordinate frame: grid/layout and the
union of fixed records from this observer's known rooms. Mutable props and door
state are supplied by GetView, not by room revelation.

**`regions` arrived 2026-08-23 (tag 9)**, ahead of its SDK by the same ruling
as the combat turn, as part of the Dungeon Builder restart (rpg-project PR
#255, slice rpg-project#256; toolkit side T1/T3 of the plan). `AtlasRegion`
is `{id, name, cells, archetype, lighting}`: the cells are absolute, sorted
with the same comparator as `cells`, and **every floor cell appears in exactly
one region** — no cell unowned, no cell shared. **Regions replace rooms.**
Nothing past the authored file has a room: no origin, no room-local frame, no
chain. A region is only a name over cells that already exist in `cells`, and
walls are still declared, not implied by it (below).

Regions are on the atlas because **lighting is a world fact, not a render
hint** — the ADR-0040/0041 argument again: a client that cannot read "this
hall is dark" off the wire re-derives it by experiment. `Lighting.intensity`
(0..1) is the dimmer on top of the region's archetype, carried from the
author *unread* by the composition; what an intensity means to perception is
a rule and lives in the rulebook. Audio will be a second field on
`AtlasRegion`.

`AtlasRegion.archetype` carries a law in its doc comment worth repeating
here: **an archetype never decides mechanics** — not start, not blocking,
not sight, not intensity. The dialect this replaces had an archetype that
silently chose where the party stood ("entrance" meant spawn here), the
rpg-toolkit#1033 trap; it is a presentation ref the assets resolve, and may
only say what they show and play. The builder (`AuthoringService.PutDungeon`,
[authoring-service.md](authoring-service.md)) answers with this very message,
so regions and lighting reach the builder the same way they reach the game.

**`layout` arrived at v0.20.0 (tag 8)**, and it exists because a client drew the
reference tomb as a diagonal staircase. Axial coordinates fix the topology —
the same six neighbours either way — and not the picture: the same cell set
laid out pointy-top and flat-top gives two different images. Nothing on the
wire said which, and the guess that looked right was wrong, because
`tools/spatial` had the two orientations running each other's offset schemes
(rpg-toolkit#1140 → #1141/#1143/#1145). With that corrected, the honest answer
is finally the authored one — and now the wire says it.

It is the **render** word, deliberately not the authoring word. The toolkit's
composition keeps `Orientation` — the frame an author typed offset cells in —
and the session seam consumes it when it enumerates the cells, never handing
it out. `layout` is what a client does with the cells it receives. Same two
values, a different question, and a different name so they cannot be confused
again (ADR-0040). Present exactly when `grid` is `HEX`; `UNSPECIFIED` on a
square map, which has no such thing. **Read it; do not infer it** — not from
the cells, not from the YAML, not from a bounding box.

**`props` replaced `occluders` at v0.18.0**, and the reason generalises past
this field. `occluders` was the subset of cells that blocked sight, carried as
bare coordinates — which could not tell a pillar from a statue
(rpg-project#227 filed it in exactly those words) and hardcoded **one** answer
to **two** independent questions. A coffin is walked around but seen over; a
pile of bones is neither. `AtlasProp` names what it is and answers both. A host
that wants the old list filters on `blocks_line_of_sight`.

It took a **new tag (7)** rather than a retype of 5. Reusing a tag while
changing its type is the one proto break that is *silent*: an old client
decoding `AtlasProp` bytes as `Position` would not fail, it would draw
furniture in the wrong places. Tag 5 and the name `occluders` are reserved.

**Walls are declared, not implied by rooms** — the migration hazard for
anything that authors a world for this service. When each chamber owned its own
grid, nothing crossed between chambers except through a declared doorway. On
one canvas, two chambers side by side are **one open space** until somebody
draws the seam. `boundaries` is therefore the whole answer to what a member
cannot walk through or see past; the room structure a world was authored from
is not on this wire and cannot stand in for it. The toolkit's tomb compiler
draws these automatically. Every hand-built world in the SDK's own tests
behaved wrongly until it did the same (rpg-toolkit#1130).

The sort order is load-bearing rather than cosmetic — the SDK sorts by
coordinate specifically so the flattening does not leak the old room grouping
back through iteration order. A map that still came out room-by-room would be
the old shape wearing a new type.

Known fixed records are retained. Hydrate them with GetKnowledge and merge
newly known room data from ROOM_REVEALED, keyed by existing ids/cells/endpoints.
Shared border geometry can appear in both adjacent room payloads; replay must
not duplicate records. A doorway endpoint is not revelation of the next room.

### The scene is served by key, not by the encounter

**`dungeon_key` arrived 2026-09-19 (tag 15), and `room_scene_json` (tag 14) is
deprecated the same day** (rpg-project#479). The two are one change: what a room
*looks like* — assets, transforms, lights, labels — is content the World Builder
owns, and it stops riding the atlas.

`room_scene_json` shipped two days earlier carrying a versioned JSON snapshot of
the toolkit's `RoomScenePresentation` on every atlas, which meant the engine
validated, stored and re-marshalled on every save a document from which play
reads **three numbers per prop** (`transform.x`, `transform.z`,
`transform.rotationY`, joined to the gameplay block's footprint). The rest — the
frame words, the lights, the labels, the height scales — was judged by an engine
that never reads it, and the editor's scalar bounds had to be mirrored in Go and
TypeScript in lockstep. That is a downstream consumer's document living inside
the engine, which is the coupling the toolkit's composability rule exists to
prevent.

`dungeon_key` identifies the authored source; it is not permission for a player
to fetch the full document. Individual knowledge consumers render permitted room
and observation data, not full source filtered in the browser. Appearance remains
content outside encounter. Broader appearance selection and source/provenance
protection require provider adoption; this contract does not add builder-policy
management or revise authoring DTOs.

Empty means the session predates the field — a session saved before it existed.
A client reads empty as *no authored scene* and draws what it drew before, never
as an error: everything else on this message is the whole mechanical truth
either way.

`room_scene_json` carries `[deprecated = true]` and **14 is burnt** — never
removed, never retyped, the discipline `occluders` and `Answered.fact` set here.
A producer that has dropped the presentation leaves it empty and a client built
against it keeps decoding.

Source/provenance binding remains a host concern. A mutable source lookup must
not rewrite already learned fixed room data or bypass individual disclosure.
The first-slice schema does not select the registry storage/migration mechanism.

## The event spine

`Event` (`events.proto`) mirrors `session.Event` exactly — `session`, `seq`,
`at`, `correlation`, `recipient`, `kind`, `payload`. The SDK's own godoc says
it was shaped flat and non-polymorphic *for this mapping*: no interface-valued
fields, no type switches on the wire, and no payload shape that varies by kind
in a way a generated client cannot express.

Three properties worth holding onto:

- **Per-recipient, not per-occurrence.** One underlying beat becomes several
  `Event`s, one per viewer who may know about it, and their payloads may
  differ. Projection happens inside the toolkit, where perception lives.
- **rpg-api never filters.** `StreamEvents(session, member)` delivers events
  whose `recipient` is that member, verbatim (design rule 4). A host that
  filtered would be reimplementing visibility, and its first mistake would leak
  fog of war.
- **Delivery is best-effort; the story log is truth** (design rule 6). `seq` is
  monotonic and dense **per recipient**, not per session: each member's stream
  is numbered for that member alone, so two members receiving the same beat
  carry different numbers and neither number means anything in the other's
  stream (ruled on rpg-project#351, built in rpg-toolkit#1377). The dense
  numbering is what makes a gap honest — a member never observes a hole even
  though retention trims the shared story underneath. A client that notices a
  gap in its *own* numbering re-queries `GetStory` from its last known value.
  The stream carries no replay obligation, which is why there is no
  snapshot-then-deltas pattern here — the shape `StreamEncounter` and
  `StreamLobby` both use.

`EventKind` now has 19 named values plus `UNSPECIFIED`, with the retired
`TRAVERSED` number/name reserved. The vocabulary held unchanged from v0.9.0
through v0.13.0, then grew additively as typed session beats landed; clients
must match names rather than counts.

It is **open to growth by construction**: proto3 preserves an unrecognised enum
number rather than dropping it, so a kind added later (rpg-toolkit#959) reaches
an old client intact and that client's `seq` accounting keeps working.

`EVENT_KIND_UNSPECIFIED` (0) and `EVENT_KIND_UNKNOWN` (100) are deliberately
different: 0 means the producer failed to set a kind (a defect), while
`UNKNOWN` mirrors the SDK's own `session.EventUnknown` — a beat *this toolkit
version* does not recognise, delivered on purpose so the recipient still learns
its sequence advanced. Same distinction `HexState` draws in the v1alpha2
encounter package.

**`EVENT_KIND_TRAVERSED` outlived the verb it was named for, and then the beat
outlived it.** It survived the loss of the `Traverse` RPC on the SDK's own
argument — *one map does not mean one narration* — and v0.18.0 retired it
anyway, for the reason that argument could not answer: **the composition
stopped emitting the beat.** A crossing is written like any other step
(rpg-toolkit#1048, #1059), which was the entire point of absolute coordinates,
so nothing upstream can tell the two apart. A kind nothing can produce is worse
than no kind at all — it reads as a contract.

The information is not lost, only moved. `GetAtlasResponse.doorways` lists every
crossable pair, so a step whose `from`/`to` matches one **is** a traversal and a
client that draws doorways differently derives it there. Number 2 and the name
are reserved, so no future beat inherits either: a client still holding the old
generated enum keeps a symbol nothing will ever send, which is a dead branch,
not a misreading.

**`EVENT_KIND_DOWNED` is the addition**, and it is *downed*, not *down* — a bare
"down" also reads as **prone**, which is a posture the rulebook tracks on a
member still in the fight and still acting. A client narrating the two the same
way would say somebody died every time they were knocked flat (Kirk's ruling,
rpg-toolkit#1084). It carries kind and who, and nothing else; how much damage
produced it is a separate question with its own answer. Nobody announces it —
the composition asks the rulebook who is standing at every sight refresh, so it
arrives on whatever verb happened to refresh sight, frequently **not** the verb
that dealt the damage. There is deliberately no kind for coming back up:
nothing in v1 can revive a downed member.

## The combat turn (rpg-project#249) — merged ahead of its SDK

Everything else in this package was transcribed from a shipped tag. This
section was **ruled whole and merged first** (Kirk, 2026-08-22, design
`rpg-project/ideas/combat-turn/design.md`) so the toolkit, rpg-api and the web
client build against one shape in parallel rather than a chain of one-field
PRs. Nothing in it is invented — each field projects a rule the composition
already holds — but until the named toolkit issue closes, the proto comment
says *"lands with rpg-toolkit#n"* rather than *"mirrors session.X"*.

The production combat experience revision is an intentional in-place source
break: `Declaration.affordable = 3` is renamed to `available = 3`. Tag 3 and
its wire type remain fixed, but generated source accessors and the default JSON
name change from `affordable` to `available`, so this is a JSON-name/source
break. Removed declaration tags/names are reserved and the PR requires the
`breaking-change-approved` label.

| Addition | Where | Waits on |
|---|---|---|
| `enum Standing { UP, DOWNED }` | types | rpg-toolkit#1137 |
| `message Participant { member, name, kind, standing, active }` + `TurnResponse.participants = 5` | types, service | rpg-toolkit#1137 |
| `Seen.standing = 2` (sight-channel knowledge of who is up) | types | rpg-toolkit#1137 |
| `Sighting.name = 8` | types | rpg-toolkit#1137 |
| `enum DamageType` (13 values) + `message AttackRef { ref, name, damage_type }` + `AttackResponse.attack = 10` | types, service | rpg-toolkit#866 |
| `enum ShortfallReason`, `enum Currency`, `message Shortfall { reason, currency, needed, left, text }` + `Declaration.why = 7` | types | rpg-toolkit#1010 (structured form) |
| `TargetKind`, nested `TargetCandidate`, and `Declaration { available, why, id, attack, target_kind, candidates }`; removed `shortfall = 4` / `target = 6` reserved | types | session combat experience, rpg-project#270 |
| Attack blockers documented (turn / DOWNED / unreadable / target / budget); empty hand → `dnd5e:weapons:unarmed-strike` | service | rpg-toolkit#1010, #1168 |
| `oneof Event.body { TurnEnded, Downed, Struck, Missed, FightStarted, FightEnded, Moved }` (tags 10–16) | events | rpg-toolkit#941 |

Rulings carried into the shape (design §6):

- **Closed sets are enums; refs are strings.** `DamageType`,
  `ShortfallReason`, `Currency`, `Standing` are enums because a UI branches
  on them and the set is the rulebook's. `AttackRef.ref` stays a string because
  the catalog is open, but its value is now the complete `core.Ref.String()`
  (for example `dnd5e:weapons:longsword`), never a bare definition ID. The
  selected `Declaration.attack` must equal `AttackResponse.attack` and the
  corresponding `Struck.attack` or `Missed.attack`; one offered Attack cannot
  silently resolve as another.
- **Nested Attack declarations.** Reach is never computed client-side. One
  declaration represents one exact authored Attack/cost variant. Its candidate
  universe is every current live-sight holding (`CurrentVia` non-empty) except
  the actor, each exactly once; stale/undisclosed members are excluded and a
  live holding with no position fails Afford rather than disappearing. Available
  and unavailable candidates remain in the rows, and candidate `why` is present
  if and only if candidate `available=false`. The declaration and candidate
  booleans are independent gates. `TARGET_OUT_OF_REACH = 6` is candidate-level;
  `NO_TARGET_IN_REACH = 3` disables the top-level declaration without removing
  candidate rows.
- **Compiled and blocked presence is fixed.** Every compiled Attack,
  turn-clock Move, and End Turn has a non-empty ID. Every compiled Attack also
  carries its exact `AttackRef` and candidate rows. An early per-verb blocker
  remains a declaration—including an Attack that could not compile—with
  `available=false`, `why` present, empty ID, absent attack, empty candidates,
  and fixed target kind (Attack `MEMBER`, Move `PATH`, End Turn `NONE`). Compiled
  offers disabled by later gates retain their compiled fields. `remaining` is
  present only on Move and absent on Attack/End Turn. No declaration emits
  `UNSPECIFIED` target kind.
- **Selectors are echoed, not interpreted.** Attack and End Turn require a
  non-empty `declaration_id`. Turn-clock Move requires one; world-clock Move
  requires it empty. A non-empty selector received after a world-clock
  transition is stale and must not become a free move. Unknown, mismatched,
  stale, or now-unavailable selectors fail with `FAILED_PRECONDITION`.
- **Blockers are per verb.** `UNREADABLE` covers the character/action dependency
  matrix: Attack needs the character and compiled action, Move needs its own
  character/economy dependencies, and End Turn needs neither. DOWNED likewise
  blocks Attack and Move only. One bad/downed Attack must not erase independently
  executable Move or End Turn; End Turn is governed solely by clock/turn.
- **No magic boundary and no speculative targets.** This contract adds no
  spell, spell-slot, concentration, magical-resource, or magical-targeting
  field, and `TargetKind` has only `NONE`, `MEMBER`, and `PATH` beyond
  `UNSPECIFIED`. A later executor must earn any later kind.
- **Typed event bodies now, done properly.** rpg-toolkit#941's accepted
  direction — beats record a declared kind and a typed body, session projects
  them — not a stopgap over `kindOf`-unmarshals-the-JSON. A client reads
  `Event.body` and **never decodes `payload`**; `payload` remains for the kinds
  with no body yet (`JOINED`, `EXITED`, `ENDED`, `SCENE_OPENED`, `TICK`,
  `UNKNOWN`).
- **The declaration migration is explicitly source/JSON breaking.**
  `affordable = 3` becomes `available = 3`, changing generated source names and
  the default JSON name while preserving tag 3 and its wire type.
  `Declaration.shortfall` and flat `target` are removed and reserved;
  `why.text` is the sole prose refusal and `candidates` is the nested target
  list. The break is carried with `breaking-change-approved`.
- **Not a roster read.** `Participant` carries no position; it lists the
  members of the fight the asker is *in*, who have by construction seen each
  other. Where a participant stands is still `GetView`'s, gated by sight.

Deliberately not in this proto: monster behavior, ranged weapons and cover,
reactions/opportunity attacks, a session-level equip verb, magic,
spells, spell slots, concentration, magical resources, or future target kinds.

## Contract edge cases (decided by the SDK, transcribed rather than re-decided)

- **`Turn` is asked of a member, never of the session.** Several clocks can run
  at once — a fight in the crypt while the rest of the party explores the hall
  — so "whose turn is it?" has no answer. A top-level query would have to pick
  one privileged clock to be *the* clock. `GetStatus` is correspondingly
  encounter-wide and must never learn anything per-member; the SDK pins this
  rather than merely leaving it unimplemented.

- **A verb's response describes only the caller's own action** (design rule 2).
  Monsters acting, other members moving, the world waiting — none of it appears
  in anyone's return value. It reaches a client through `StreamEvents`,
  single-player included. This is why the stream is not optional.

- **`Formed` appears on every verb that can put two sides in sight of each
  other** (`Join`, `Move`). A fight is *news*, not a decision: the composition
  detects contact wherever sight changes and starts the fight itself. A client
  renders "roll for initiative" from this; it never asks for one.

- **`Dissolve` covers only half of ending a fight, and the other half arrived
  exactly as predicted.** The party deciding to disengage is a verb. Defeat is a
  fact the world notices — and at v0.15.0 it landed as
  `DISSOLVE_KIND_BY_DEFEAT`, a second value of the same enum produced
  automatically, never a second RPC. The SDK sealing its `DissolveCause`
  interface with an unexported method is what made that the path of least
  resistance.

  The asymmetry this creates is worth stating plainly, because one enum now
  serves two directions with different rules: **`BY_DECISION` is the only cause
  a caller can honestly declare**, since the `Dissolve` verb *is* the decision.
  Sending `BY_DEFEAT` as a request cause does not fail the call and does not
  change the outcome — it simply does not survive contact with the answer, which
  reports what the world actually did. And only the **bubble** ends: the
  encounter stays open, the downed stay on the map and in the roster, and `Exit`
  still carries them out.

## Reconnect, and the gap that closed

Individual knowledge consumers hydrate GetKnowledge, then use existing
StreamEvents/GetStory sequencing for later events. Snapshot seq is a state
cutoff, not acknowledgment of unread narration. Room-reveal replay carries the
original recipient's fixed records, not today's source reconstructed at an old
seq. Sighted refreshes only that observer's latest GetView. Correct handoff,
gap recovery and stale-response handling remain runtime acceptance.

The history below describes the separate reads retained for legacy consumers.

Design rule 11 asked that a cold client be able to learn its own position from
reads alone. Through v0.12.0 it could not: `GetView` reports what a member
perceives and *skips self*, `GetStatus` is encounter-wide, and while `Member`
gained an absolute position at v0.11.0, no read returned a `Member`. A client
knew its own cell only by remembering the last `Move` it made — which holds
right up until the moment it matters: a reconnect, a fresh tab, a second
device, a response it never received.

**`session/v0.13.0` closed it, and `GetWhere` is that read on the wire.** A
cold client's reconnect is now three reads with no replay dependency for
position:

1. `GetWhere` — where am I
2. `GetAtlas` — what does the map look like (cache it; construction truth)
3. `GetStory` — what did I miss, from my last known `seq`

`GetStory` still matters, because story replay is how a client recovers *events*
it missed. What changed is that position is no longer derived from it.

**A second gap of the same shape opened at v0.15.0, and the combat-turn
contract closes it on the wire (SDK pending, rpg-toolkit#1137): a cold client
could not learn who is DOWNED.** `TurnResponse.participants[].standing` and
`Seen.standing` are that read. The rest of this paragraph describes the gap
as it stood. `EventDowned` fires once on the stream, and
nothing readable carries the state afterwards — `Member` is `{id, kind,
position}`, `GetStatus` is `{open, outcome}`, and `Sighting.status`
distinguishes a live sighting from a stale memory, not an upright member from a
fallen one. So the three-read recipe above recovers where everybody is and
nothing about whether they are standing, and a client that reconnects mid-fight
draws the whole party on its feet. Filed as **rpg-toolkit#1137**; it wants the
same treatment `GetWhere` got — a read, not a replay dependency.

**Why there is no roster-of-positions read**, and this is the part worth not "improving"
later: a read returning everybody's positions would hand a client the cells of
members it has never perceived — around a corner, in a room it has not entered,
behind a door it has not opened. That is precisely the fog-of-war leak design
rule 4 exists to prevent. Where somebody *else* is, is `GetView`'s answer, and
`GetView` reports only what the observer actually holds. The singular shape of
`GetWhere` is the design, not a first cut.

## A save is a row of its own

A saving throw that stands alone is a body of `Act`: `SaveResult save = 45`,
the message `ActivateAct.saves` already carries. A save stands alone when a
status asked its holder for it, or when it is a concentration check. `saver`
names who rolled, `source` is what asked (a spell, or a status whose `ref` may
be empty), and `roll` carries the difficulty (`against`) and the verdict
(`beaten`).

**A save has one account.** A save inside a spell being cast stays in
`CastAct.results`, and a save an ability forced stays in `ActivateAct.saves`.
Neither is also sent as a `save` row: two accounts of one roll is how a client
learns to disagree with the table about what was rolled (the same rule the
`Intimidate` section states for a throw and its beat, rpg-api-protos#339).
A save row is not a cast with the saver filled in as the caster: a save is not
a cast, and a client that reads a caster off it prints an actor that does not
exist.

The page lists the body kinds of an `Act` nowhere else, so they are listed here
from `v1alpha2/act.proto` (`Act.body`, tag and what it is):

- `walk = 20` — one mover's steps under one act.
- `attack = 21` — one swing, its outcome inside it.
- `cast = 22` — a cast and each target's result.
- `activate = 23` — an activation, its results and the saves it forced.
- `speak = 24` — a line spoken and its answer; deprecated, superseded by `speech`.
- `death_save = 25` — one death save.
- `loot = 26` — a body looted.
- `hold = 27` — a prop taken in hand.
- `drop = 28` — a prop put down.
- `door = 29` — a door changing.
- `equip = 30` — an item drawn or stowed.
- `stay = 31` — a driven word that did nothing, or a player's wait.
- `sneak = 32` — a sneaker's Stealth roll against one watcher.
- `rest = 33` — a rest.
- `table_answer = 34` — a table roll's answer.
- `state = 35` — a change of standing, under the act that caused it.
- `perception = 36` — what one observer newly perceived.
- `clock = 37` — the table's bookkeeping.
- `barred = 38` — a step refused by a body.
- `speech = 39` — one spoken thing as the recipient perceived it.
- `relocate = 40` — a member set down at a place without walking.
- `arrest = 41` — a party arrested; deprecated, never set.
- `interact = 42` — a thing done to a prop.
- `show = 43` — something shown on the recipient's own screen.
- `table_step = 44` — one step at a game table, carrying the whole table after it.
- `save = 45` — a saving throw that stands alone.

## Known gaps, inherited and stated rather than papered over

- **`Attack` is character-attackers-only.** The SDK's stated scope: a monster's
  action can declare a save gate this seam has no vocabulary for. It arrives
  with the work that calls for it.
- **The combat-turn fields are on the wire before the SDK.** `Participant`,
  `Standing`, `Sighting.name`, full-ref `AttackRef`, `Shortfall`, nested
  declarations/candidates and the typed `Event.body` are contract today and
  projection tomorrow:
  rpg-api leaves them unset until rpg-toolkit#1010/#1137/#866/#941/#1168 tag.
  A client written against them renders what arrives and must not treat an
  unset `body` or an empty `participants` as a defect meanwhile.
- ~~**The economy spends, but nothing reports a budget.**~~ Closed at
  session/v0.21.3 by `Afford` (**rpg-toolkit#1138**, ADR-0042): the budget
  *before* the refusal is now on the wire as `Declaration`s — can-or-cannot per
  gated verb — rather than as remaining currencies, so the client still never
  learns that a swing costs an action. `SLOT_NONE` is a value distinct from
  `SLOT_UNSPECIFIED` because the SDK spells it `""`: a banked Extra Attack
  swing lights no shape, and rpg-api's projection must map that explicitly
  rather than let Go's zero value fall through to proto's 0.
- ~~**A fight is a clock nobody can move on.**~~ Closed by rpg-toolkit#1169
  (encounter #1170, session #1171): the active member of a bubble walks through
  the same `Move` RPC, paying movement for the whole path up front. What a
  non-active bubble member gets is `ErrNotYourTurn`, not the old `ErrInBubble`.
  `Declaration.remaining` is the one `optional` scalar on this seam — the
  pointer-optional law (Outcome/Formed), not the bool law. `optional` on a
  proto3 scalar is what keeps absent and `0` distinct in both generated SDKs;
  the hand-written suite that once re-checked this was removed 2026-08-23
  (generation is the evidence).
- **No door state or locks on the wire.** A doorway is crossable or absent.
  `ErrLocked` exists in the SDK for a door verb this seam does not expose, and a
  walk into a locked door still returns `ErrBadPosition` (rpg-toolkit#1135), so
  a fiction beat and a client bug are currently the same sentinel.
- **No `PlaceNPC` on the wire, and none planned.** Same shape of absence as
  `Spawn`: a placed world NPC (vendor or otherwise) is authored dungeon
  content, seated server-side the same loop `Spawn` already uses, never a
  caller-driven RPC. See "World NPCs" below.
- **`Interact` cannot yet drive a purchase.** `WorldNPCDescriptor.inventory`
  is read-only — display data, no prices, no buy/sell/quote RPC. That's
  rpg-toolkit#1275, still open on the toolkit side.
- **No hostile or disposition-bearing world NPCs.** Every `MEMBER_KIND_WORLD`
  member is structurally non-combatant — excluded from the toolkit's own
  fight-detection code, not merely defaulted that way. rpg-toolkit's own
  design docs note this is deliberately unresolved, not just unbuilt.

## Relationship to the v1alpha2 encounter service

**No runtime service/state path.** `SessionService` still never imports or calls
the old encounter stack, which is why this package mints its own `Position`
rather than importing `dnd5e.api.v1alpha2.encounter.Position`. The one contract-
type edge points the other way: the surviving authenticated-owner
`v1alpha2.encounter.CharacterData` imports the session-owned `LifeState` and
`DeathSaveProgress` definitions so owner and turn projections use identical
vocabulary instead of duplicating life-state semantics. That historical
message's legacy encounter use remains owner-gated and shares no runtime state
with SessionService.

The two stacks coexist until cutover, with server configuration selecting which
one `StartEncounter` creates on — exactly one, never both. At cutover the
v1alpha2 encounter package is removed in place (every consumer moves in the
same swap), per the versioning trigger in `rpg-project/CLAUDE.md`.

## Status

Existing session API and web consumers are live. GetKnowledge, room revelation,
mutable-prop/door testimony and observer-scoped identity are schema-first and
require SDK/API/web adoption. Generation/compilation establish shape, not saved
knowledge, authenticated disclosure or browser recovery. Legacy source and live
reads must not bypass knowledge when providers adopt this surface.
