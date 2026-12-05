# Boot Readiness and the Utterance Lifecycle

**Spec ID:** OVOS-READY-1 · **Version:** 2 · **Status:** Draft

This specification defines **boot readiness**: when an orchestrator is
ready to serve utterances, how each component that takes part reports
its own readiness on the bus, and what the orchestrator does with an
utterance that arrives before it is ready. Such an utterance does not
run the utterance lifecycle; the orchestrator declines it with a
reason.

Dependencies: OVOS-MSG-1 (envelope, topic convention and
derivations), OVOS-PIPELINE-1 (the utterance lifecycle, the pipeline
plugin, the lifecycle identifier and the end marker), OVOS-SESSION-1
(the malformed-carrier rule), OVOS-SESSION-2 (state ownership),
OVOS-INTENT-4 (the skill load announcement), OVOS-TRANSFORM-1 (the
broadcast-query pattern) and OVOS-AUDIO-1 (the instant sound).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**RECOMMENDED** and **MAY** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- when the orchestrator is **ready**, the two states of a pipeline
  plugin, the readiness participant and the roster (§2, §2.1);
- that readiness is latched (§2.2), and the **readiness bound** that
  gives a load that never finishes a defined outcome (§2.3);
- the **lifecycle gate**: how the orchestrator declines an utterance
  until it is ready, and the `error` field of the end marker (§3);
- the **readiness query**, by which any component reads the readiness
  of each participant (§4).

It does **not** define: the interface between a pipeline plugin and
the orchestrator that hosts it, how a deployment configures the
roster or the bound, how a client shows a decline to the user, or the
health of a component after it became ready (§7).

---

## 2. Ready

A pipeline plugin (OVOS-PIPELINE-1 §3) is in one of two states,
**loading** or **loaded**:

- it is **loaded** when it can answer a `match` call (OVOS-PIPELINE-1
  §4) against every registration it has received: its models, its
  indexes and any other state it needs are in place;
- it is **loading** when it cannot answer a `match` call yet, or when
  it holds registrations that it received and has not absorbed.

A pipeline plugin **MUST** make its state available to the
orchestrator that hosts it, and the state it gives **MUST** be true
at the time it gives it. The orchestrator reads the state from the
plugin. It **MUST NOT** derive the state from elapsed time, from the
absence of an error or from any other indirect sign. How the plugin
gives its state to its host is part of the interface between them,
which this specification does not fix.

The state has one use: the readiness conditions below. It places no
limit on `match`. Before the orchestrator is ready, the gate of §3
keeps every `match` call away from the plugin. After the orchestrator
is ready, a plugin that is loading because it absorbs later
registrations answers `match` from the registrations it has absorbed,
and gains the others when it has absorbed them.

The orchestrator is **ready** when both of these conditions are true
at the same time:

1. every pipeline plugin it loads is loaded, or has failed to load;
2. every readiness participant on its roster reports that it is
   ready (§2.1).

A pipeline plugin that fails to load does not hold readiness back.
It cannot match, so the orchestrator treats it as not loaded
(OVOS-PIPELINE-1 §6.1 skips an entry whose plugin is not loaded) and
names it in `failed` in its answer to the readiness query (§4.2).

### 2.1 Readiness participants

A **readiness participant** is a component that reports its own
readiness on the readiness query (§4). The orchestrator is one; when
the orchestrator is split across processes (OVOS-PIPELINE-1 §2), it
is the process that implements the utterance lifecycle. Each other
component whose initial load the orchestrator waits for is one.
The **skill loader**, the component that loads skills, is the
participant every deployment with skills has: an utterance for a
skill that has not registered is matched to another skill, or to
nothing.

A participant has a **`component_id`**: an opaque, non-empty string,
unique among the participants of the deployment. The identifier
appears in payloads only, never in a topic (OVOS-MSG-1 §2.1.1). The
**RECOMMENDED** `component_id` of the skill loader is `skills`. Every
other `component_id` is deployment configuration.

The **roster** of an orchestrator is the set of `component_id` values
of the participants it waits for. The roster is deployment
configuration. A deployment with no skill loader and no further
participant has an empty roster, and condition 2 is then true.

A roster member that never reports that it is ready keeps the
orchestrator from serving any utterance (§2.3). A deployment
**SHOULD** therefore put on the roster only a component without which
no utterance can be served. An audio output service, a listener or a
GUI service belongs on the roster only when the deployment cannot
serve an utterance without it.

A participant states its own readiness, and only that. The
orchestrator learns the readiness of a roster member from the answers
of that member to the readiness query, and from no other source. The
orchestrator:

- **MUST** send the query itself, and repeat it while it is not
  ready. A participant that finished
  its load before the orchestrator started sent no Message the
  orchestrator received, and the query is how the orchestrator learns
  its state;
- **MUST** use the most recent answer it received from each roster
  member since the orchestrator started;
- **MUST NOT** count a roster member as ready when it has no answer
  from that member. No answer means that the state of the member is
  not known. It does not mean that the member is ready, and it does
  not mean that the member is absent;
- **MUST** ignore an answer whose `component_id` is not on its
  roster when it evaluates condition 2. An answer counts for the
  roster only when its `component_id` is on the roster. An answer
  that a bridge relays from a participant of another deployment is
  not a roster answer, whatever `component_id` it carries: the roster
  names the participants of this deployment only. This specification
  gives the orchestrator no means to tell such an answer apart (§7);
  the layer-2 boundary of the deployment is what keeps it off the
  local bus (OVOS-MSG-1 §3.4). A deployment **SHOULD** keep a
  readiness answer of a participant of another deployment off its
  bus, at that boundary.

The interval between queries is implementation-defined.

A skill loader is ready when each skill of its initial set has
finished loading or has failed to load. A skill has finished loading
when it has emitted its registrations and its `ovos.skill.loaded`
announcement (OVOS-INTENT-4 §8.6). A skill loader **MUST NOT** report
that it is ready while a skill it hosts is emitting registrations,
the re-emission of OVOS-INTENT-4 §10 included. The initial set is the
set of skills the loader starts with. A skill that the loader
installs, upgrades or reloads later is not part of it.

**Order at a cold start.** An orchestrator that starts after a skill
loader finished its load has none of the registrations of its skills.
OVOS-INTENT-4 §10 recovers them: the orchestrator sends the cold-start
announcement, and each skill emits its registrations again. The
orchestrator **MUST** send the cold-start announcement before its
first readiness query. A skill loader that implements that
re-emission and observes the cold-start announcement is not ready
from that moment until the re-emission of each skill it hosts has
ended, and it answers the query with `ready: false` during that time.
The re-emission is a **SHOULD** in OVOS-INTENT-4 §10, and this rule
binds a skill loader that implements it.

**What the conditions cover.** A pipeline plugin that has received
registrations and has not yet absorbed them is loading (§2). The two
conditions therefore cover the registrations that the pipeline
plugins have received at the time the orchestrator evaluates them.
They do not cover a registration that is still in transit: the bus
gives no delivery order between the answer of a skill loader and the
registrations of its skills. A registration that arrives after the
orchestrator became ready is absorbed like any later registration
(§2.2), and the recovery of OVOS-INTENT-4 §10 is what brings a
registration that no consumer received.

### 2.2 Readiness is latched

When the orchestrator is ready, it stays ready until its process
stops. None of the following makes it not ready again:

- a pipeline plugin that absorbs later registrations;
- a skill that is installed, upgraded or reloaded;
- a roster member that later reports that it is not ready, or that
  stops answering, for example a skill loader that restarts.

Each participant reports its own current state. A skill loader that
restarts answers the readiness query with `ready: false` until its
load is complete, and the answer of the orchestrator does not change.
A consumer that needs the state of the skill loader reads the answer
of the skill loader.

Readiness is state of the orchestrator process. The bus is stateless
transport (OVOS-SESSION-2 §2.1) and stores no readiness. An
orchestrator that restarts is not
ready, and it reaches readiness again by the two conditions of §2.

### 2.3 The readiness bound

A load that never finishes must not leave the deployment declining
utterances with no explanation. Each readiness participant, the
orchestrator included, **MUST** bound its initial load by a time, the
**readiness bound**, that it counts from its own start. The bound is
deployment configuration, set for each participant. The
**RECOMMENDED** default is **300 s**. A deployment **SHOULD** set the
bound of the orchestrator at or above the bound of each roster
member, so that a roster member reaches its own bound first.

When its bound expires, a participant **MUST** do the following, and
it **SHOULD** log each unit and each roster member that the expiry
concerns, with the bound:

- **Its own units.** A unit is one thing the participant loads
  itself: a pipeline plugin for the orchestrator, a skill for a skill
  loader. The participant treats each unit that has not finished
  loading as failed to load. It stops waiting for the unit and names
  the unit in `failed` (§4.2). For the
  orchestrator, the plugin is then not loaded and condition 1 of §2
  is true for it. For a skill loader, the skill has failed to load
  (§2.1). A unit whose load finishes after the bound **MAY** be put
  in service; the participant then removes it from `failed`.
- **Roster members.** The orchestrator stays not ready while a roster
  member has not reported that it is ready. It does not assume that
  the member finished: only the member can state that. From the
  expiry of the bound the orchestrator answers the readiness query
  with `reason: "timeout"` and names each such member in `pending`.
  It continues to query, and it becomes ready
  when the last such member reports that it is ready.

A participant that has no roster is therefore ready when its bound
expires, at the latest, except while a skill it hosts emits
registrations (§2.1). An orchestrator with a roster is ready by
then, or it answers `ready: false` with `reason: "timeout"` and the
identifiers it waits for.

The outcome of a load that does not finish is always visible on the
bus. Before the bound, the participant answers the query with
`reason: "loading"`. After the bound, it answers with the unit in
`failed`, or with `reason: "timeout"` and the member in `pending`. A
running participant never answers a query with silence (§4.1). Each
utterance that arrives while the orchestrator is not ready still gets
its end marker with `error` (§3).

---

## 3. Gating the utterance lifecycle

Until the orchestrator is ready (§2), it **MUST** decline each
utterance that arrives on `ovos.utterance.handle` (OVOS-PIPELINE-1
§9.1). A declined utterance enters the lifecycle and leaves it at
once: it gets a lifecycle identifier and exactly one end marker, and
nothing between them runs.

For each such Message the orchestrator **MUST** do the following, in
this order:

1. Apply the malformed-carrier rule of OVOS-SESSION-1 §2.5. A Message
   dropped under that rule is dropped whether the orchestrator is
   ready or not. It never enters the lifecycle, and it gets no sound
   and no end marker.
2. Stamp `context.utterance_id` (OVOS-PIPELINE-1 §9.1.1). From this
   point the utterance has entered the lifecycle, and the orchestrator
   owes it exactly one end marker (OVOS-PIPELINE-1 §9.5).
3. Emit `ovos.utterance.handled` (OVOS-PIPELINE-1 §9.5) exactly once,
   with `error` set to `"not_ready"` in its payload (§3.1).

Between steps 2 and 3 the orchestrator **SHOULD** request an instant
sound on `ovos.audio.play_sound` (OVOS-AUDIO-1 §4.2), so that the user
of a voice client hears that the utterance was not served. Which sound
it requests is deployment configuration.

For a declined utterance the orchestrator **MUST NOT**:

- run the utterance or metadata transformer chain or the typed-slots
  stage, compose the effective pipeline, or call `match`
  (OVOS-PIPELINE-1 §6.1);
- emit `ovos.intent.matched`, `ovos.intent.unmatched`, a dispatch or
  a handler-lifecycle Message (OVOS-PIPELINE-1 §7, §8, §9.2, §9.3):
  none of these events occurred;
- emit `ovos.utterance.speak`: that topic carries the response of a
  dispatched handler (OVOS-PIPELINE-1 §9.6), and no handler was
  dispatched;
- change a field of the session. For a named session, the Messages
  of the decline carry the session of the entry-topic Message as it
  arrived. For the default session, they carry the session as the
  default-session store holds it, and the orchestrator does not merge
  the inbound carrier into the store (OVOS-SESSION-2 §5.1): that
  merge is part of the lifecycle of a served utterance;
- keep the utterance to run it later. A client that wants the
  utterance served sends it again.

**Derivation.** The orchestrator **MUST** derive the sound request
and the end marker from the entry-topic Message through `reply`
(OVOS-MSG-1 §5.2), after the stamp of step 2. This is the same flip
that the dispatch makes for an utterance the orchestrator serves
(OVOS-PIPELINE-1 §7.1). The `destination` of each Message is
therefore the component that emitted the utterance, and a bridge
routes the decline to a remote participant as it routes every other
answer (OVOS-BRIDGE-1 §4.2.3). The derivation also carries
`context.session` and `context.utterance_id`, so a client matches the
end marker with its utterance by `utterance_id` and adds no
correlation field of its own.

A deployment with no audio output gets no sound. There the `error` on
the end marker is the only signal, and how a client shows the user
that the assistant is still starting is the choice of the client.

When the orchestrator becomes ready it **MUST** serve the next
utterance through the full lifecycle of OVOS-PIPELINE-1 §6.

### 3.1 `error` on the end marker

On a decline, the payload of `ovos.utterance.handled`
(OVOS-PIPELINE-1 §9.5) carries one field:

```json
{ "error": "not_ready" }
```

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `error` | string | on a decline | `"not_ready"`: the orchestrator declined the utterance because it was not ready (§2). Absent on every other terminal path. |

Only the end marker of the declined utterance carries the field. The
field is payload, and the payload of a Message belongs to its topic
(OVOS-MSG-1 §2.3): a Message derived from the end marker has its own
payload and does not inherit `error`. A `context` key is different.
Each derivation carries every `context` key onto the derived Message
(OVOS-MSG-1 §5.1, §5.2), so a decline reason in `context` would stay
on the next utterance of a client that derives it from the end
marker. The orchestrator **MUST NOT** put the decline reason in
`context`.

This version defines one value. A consumer that reads a value it does
not know **MUST** still treat the Message as the end marker of its
utterance. The absence of `error` says only that the orchestrator did
not decline the utterance; it does not say that a handler ran.

---

## 4. The readiness query

Readiness is read with a query. The query follows the broadcast-query
and scatter-response pattern of OVOS-TRANSFORM-1 §6: a requester
broadcasts one question, and each readiness participant answers for
itself. No participant holds the state of another, and no topic
pushes readiness at a consumer.

### 4.1 Topics

| Topic | Direction | Carries |
|-------|-----------|---------|
| `ovos.ready.query` | requester → broadcast | empty payload |
| `ovos.ready.query.response` | participant → requester | the readiness of the answering participant (§4.2) |

Both are static topics (OVOS-MSG-1 §2.1.1). The answering participant
is named in the payload.

A readiness participant **MUST** subscribe to `ovos.ready.query` and
**MUST** answer each query it receives, whatever its state. A
participant that is not ready answers that it is not ready. It does
not stay silent: silence is how a consumer detects a participant that
is not running.

The participant **MUST** derive the answer from the query through
the `response` derivation (OVOS-MSG-1 §5.3). The answer then travels
back to the requester through any layer-2 transport, on the topic and
with the routing that every other query answer of this family uses.
An answer that says "not ready" uses the same topic and the same
derivation as an answer that says "ready".

The answer does not depend on the session of the query. Readiness is
not session state, and a participant gives the same answer to every
requester.

### 4.2 Response payload

```json
{
  "component_id": "skills",
  "ready": false,
  "reason": "loading",
  "pending": ["music.skill", "weather.skill"]
}
```

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `component_id` | string | yes | The participant that answers (§2.1). |
| `ready` | boolean | yes | `true` when the participant is ready, `false` when it is not. For the orchestrator, `true` means that it serves utterances and `false` means that it declines them (§3). |
| `reason` | string | when `ready` is `false` | Why the participant is not ready. `"loading"`: the participant is loading or emitting registrations. `"timeout"`: its readiness bound expired and a roster member it waits for has not reported that it is ready (§2.3). |
| `pending` | array of strings | no | The identifiers of what the participant still waits for: a `pipeline_id`, a `skill_id` or a `component_id`. |
| `failed` | array of strings | no | The identifiers of what failed to load and is not in service: a `pipeline_id` or a `skill_id`. |

`reason` **MUST** be present when `ready` is `false` and **MUST** be
absent when `ready` is `true`. A participant that answers with
`reason: "timeout"` **MUST** send `pending` with the identifier of each
roster member it waits for. A participant **MUST** send `failed` while
a unit it abandoned at its readiness bound is not in service (§2.3).

This version defines two values of `reason`. A consumer that reads a
`reason` it does not know **MUST** treat the participant as not
ready.

An absent `pending` or `failed` means that the participant does not
report the list. It does not mean that the list is empty; a
participant that reports an empty list sends `[]`. A consumer **MUST
NOT** require either list.

The identity of the answering participant is the payload
`component_id`. A consumer **MUST NOT** take it from `source` or from
another derivation key, which carry no identity for the answering
component (OVOS-MSG-1 §5.2).

A participant reports facts it knows. It **MUST NOT** report `ready:
true` while a unit of its initial load is neither finished nor failed
(§2, §2.3), and it **MUST NOT** report the state of another
participant as its own.

### 4.3 Pull-query is the source of truth

A consumer that needs the readiness of a participant **MUST** send
the query. It **MUST NOT** assume that an earlier Message reached it:
the bus has no catch-up channel, and a consumer that starts after a
participant became ready received nothing.

A consumer reads the answers that arrive on
`ovos.ready.query.response` within a window of its own choice. There
is no completeness signal. No answer from a participant means that
its state is not known: a consumer **MUST NOT** read a missing answer
as "ready", and a consumer that needs every participant keeps its own
roster and times out the ones that do not answer (OVOS-TRANSFORM-1
§6).

When its `ready` value changes, a participant **MAY** emit one
`ovos.ready.query.response` Message that no query asked for, with the
payload of §4.2. A consumer that is already subscribed then learns the
change without a new query. A consumer **MUST NOT** rely on that
Message, and a participant that never emits it is conformant.

---

## 5. Bus surface

| Topic | Direction | Purpose |
|-------|-----------|---------|
| `ovos.ready.query` | requester → all | Readiness query (broadcast, §4.1) |
| `ovos.ready.query.response` | participant → requester | Readiness of one participant (§4.2) |

This specification defines no other topic. It adds the payload field
`error` to `ovos.utterance.handled`, a topic of OVOS-PIPELINE-1 §9.5
(§3.1), and it uses `ovos.audio.play_sound` as OVOS-AUDIO-1 §4.2
defines it.

---

## 6. Conformance

### An **orchestrator** **MUST**:

- read the state of each pipeline plugin from the plugin, and infer
  it from nothing else (§2);
- be ready only when each pipeline plugin it loads is loaded or has
  failed to load, and each roster member reports that it is ready
  (§2);
- send the cold-start announcement of OVOS-INTENT-4 §10 before its
  first readiness query (§2.1);
- send the readiness query, repeat it while it is not ready, and use
  the most recent answer of each member since its own start (§2.1);
- count no roster member as ready without an answer from that member
  (§2.1);
- ignore an answer whose `component_id` is not on its roster when it
  evaluates its own readiness (§2.1);
- stay ready, when it is ready, until its process stops (§2.2);
- bound its initial load by a readiness bound, and at expiry treat
  each pipeline plugin that has not finished loading as failed to
  load (§2.3);
- stay not ready after the bound while a roster member has not
  reported that it is ready, and answer the query with `reason:
  "timeout"` and the member in `pending` (§2.3);
- while it is not ready, decline each utterance: apply the
  OVOS-SESSION-1 §2.5 drop, stamp `context.utterance_id`, and emit
  `ovos.utterance.handled` exactly once with `error` set to
  `"not_ready"` (§3);
- for a declined utterance, run no transformer chain and no `match`
  call, emit no match, dispatch, handler-lifecycle or
  `ovos.utterance.speak` Message, change no session field, merge no
  inbound carrier into the default-session store, and keep no
  utterance to run later (§3);
- derive each Message of a decline from the entry-topic Message
  through `reply`, after the `utterance_id` stamp (§3);
- put the decline reason in the payload of the end marker and never
  in `context` (§3.1);
- serve the next utterance through the full lifecycle when it
  becomes ready (§3);
- meet every obligation of a readiness participant below.

### An **orchestrator** **SHOULD**:

- request an instant sound on `ovos.audio.play_sound` for a declined
  utterance (§3).

### A **readiness participant** **MUST**:

- have a `component_id` that is unique among the participants of the
  deployment (§2.1);
- subscribe to `ovos.ready.query` and answer each query it receives,
  whatever its state (§4.1);
- derive the answer through the `response` derivation (§4.1);
- send `component_id` and `ready` in each answer, `reason` exactly
  when `ready` is `false`, `pending` with a `"timeout"` reason, and
  `failed` while a unit it abandoned is not in service (§4.2);
- report `ready: true` only when each unit of its initial load is
  finished or failed, and never report the state of another
  participant as its own (§4.2);
- bound its initial load by a readiness bound, and at expiry treat
  each unit that has not finished loading as failed to load, and
  name it in `failed` (§2.3).

### A **readiness participant** **SHOULD**:

- log each unit it fails at its readiness bound, and each roster
  member it still waits for at that time (§2.3).

### A **readiness participant** **MAY**:

- emit an unrequested `ovos.ready.query.response` when its `ready`
  value changes (§4.3);
- put in service a unit whose load finishes after the readiness
  bound, and then remove it from `failed` (§2.3).

### A **skill loader** **MUST**:

- meet every obligation of a readiness participant;
- report that it is ready only when each skill of its initial set
  has finished loading or has failed to load, and no skill it hosts
  is emitting registrations (§2.1);
- when it implements the re-emission of OVOS-INTENT-4 §10, report
  that it is not ready from the moment it observes the cold-start
  announcement until that re-emission has ended (§2.1).

### A **pipeline plugin** **MUST**:

- give its true state, loading or loaded, to the orchestrator that
  hosts it (§2).

### A **consumer** of readiness **MUST**:

- send the query to learn the readiness of a participant, and not
  rely on an earlier or unrequested Message (§4.3);
- take the identity of an answering participant from the payload
  `component_id` (§4.2);
- read no answer as "not known", never as "ready" (§4.3);
- not require `pending` or `failed` (§4.2);
- treat a participant that answers with a `reason` it does not know
  as not ready (§4.2);
- treat an `ovos.utterance.handled` Message with an `error` value it
  does not know as the end marker of its utterance (§3.1).

### A **deployment** **SHOULD**:

- set the readiness bound of the orchestrator at or above the bound
  of each roster member (§2.3);
- put on the roster only a component without which no utterance can
  be served (§2.1);
- keep a readiness answer of a participant of another deployment off
  its bus, at its layer-2 boundary (§2.1, §7);
- give the skill loader the `component_id` `skills` (§2.1).

---

## 7. Non-goals

- **Health after readiness.** This specification covers the initial
  load. Whether a component that became ready still works, and what
  restarts it when it does not, is process supervision and is out of
  scope. The readiness query reports the current state of each
  participant and no history.
- **The plugin-host interface.** How a pipeline plugin gives its
  state to the orchestrator that hosts it, and how a skill loader
  learns that a skill finished loading, are internal interfaces.
- **Configuration.** The roster, the `component_id` values, the
  readiness bound and the decline sound are deployment configuration.
  This specification fixes no key and no file for them.
- **Presentation of a decline.** What a client shows or plays when
  its utterance is declined, and whether it sends the utterance
  again, is the choice of the client.
- **The cold-start announcement.** The broadcast by which an
  orchestrator signals that it consumes registrations (OVOS-INTENT-4
  §10) is a different signal. This specification does not define its
  topic or its payload.
- **The state of one skill.** Which skills are loaded is served by
  `ovos.skills.list` (OVOS-INTENT-4 §10.3). The readiness query
  reports a participant, and names a skill only in `pending` or
  `failed`.
- **Authentication of an answer.** This specification does not
  authenticate a readiness answer. The bus is not an authorization
  boundary (OVOS-MSG-1 §3.3), so any component on the bus can emit an
  answer with any `component_id`. A deployment that admits components
  it does not trust, or that joins another deployment through a
  bridge, protects the readiness topics at its layer-2 boundary
  (OVOS-MSG-1 §3.4).
- **Liveness.** A component that is running and has not finished
  loading answers the query with `ready: false`. This specification
  defines no separate "is alive" query.

---

## See also

- **OVOS-PIPELINE-1** — the utterance lifecycle (§6), the lifecycle
  identifier (§9.1.1) and the end marker (§9.5) that the decline
  uses; the pipeline plugin (§3).
- **OVOS-MSG-1** — the topic convention (§2.1.1) and the `reply` and
  `response` derivations (§5.2, §5.3).
- **OVOS-TRANSFORM-1** — the broadcast-query and scatter-response
  pattern (§6) that the readiness query follows.
- **OVOS-INTENT-4** — the `ovos.skill.loaded` announcement (§8.6),
  the cold-start recovery (§10) and `ovos.skills.list` (§10.3).
- **OVOS-SESSION-1** — the malformed-carrier rule (§2.5).
- **OVOS-SESSION-2** — the bus as stateless transport (§2.1) and
  the default-session store (§5.1).
- **OVOS-AUDIO-1** — instant sounds (§4.2).
- **OVOS-BRIDGE-1** — routing of an answer to a remote participant
  (§4.2.3).
