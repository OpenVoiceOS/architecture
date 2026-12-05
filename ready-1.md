# Boot Readiness and the Utterance Lifecycle

**Spec ID:** OVOS-READY-1 · **Version:** 1 · **Status:** Draft

This document defines when the orchestrator is ready, and the one
requirement it places on the utterance lifecycle (OVOS-PIPELINE-1
§6/§9.1): an utterance that arrives before the orchestrator can answer
**MUST NOT** enter the pipeline loop at all.

It builds on OVOS-PIPELINE-1 (the utterance lifecycle and pipeline
plugin abstraction this spec gates), OVOS-MSG-1 (the envelope and the
derivations), OVOS-SESSION-1 (the session carrier) and
OVOS-AUDIO-1 (the instant sound).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**RECOMMENDED** and **MAY** are used as in RFC 2119.

## 1. Scope

This specification defines:

- when the orchestrator is **ready** (§2): every configured pipeline
  is able to match intents, the initial skills have finished loading,
  and what they registered can be matched;
- the **lifecycle gate** (§3): what the orchestrator does with an
  utterance until it is ready.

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
readiness on the readiness query (§4). The orchestrator is one. Each
other component whose initial load the orchestrator waits for is one.
The **skill loader**, the component that loads skills, is the
participant every deployment with skills has: an utterance for a
skill that has not registered is matched to another skill, or to
nothing. A deployment **MAY** name further participants that it needs
to serve a request correctly, such as an audio output service, a
listener or a GUI service.

A participant has a **`component_id`**: an opaque, non-empty string,
unique among the participants of the deployment. The identifier
appears in payloads only, never in a topic (OVOS-MSG-1 §2.1.1).

The **roster** of an orchestrator is the set of `component_id` values
of the participants it waits for. The roster is deployment
configuration. A deployment with no skill loader and no further
participant has an empty roster, and condition 2 is then true.

A participant states its own readiness, and only that. The
orchestrator learns the readiness of a roster member from the answers
of that member to the readiness query, and from no other source. The
orchestrator:

- **MUST** send the query itself, and repeat it until every roster
  member has reported that it is ready. A participant that finished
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
  roster when it evaluates condition 2.

The interval between queries is implementation-defined.

A skill loader is ready when each skill of its initial set has
finished loading or has failed to load. A skill has finished loading
when it has emitted its registrations and its `ovos.skill.loaded`
announcement (OVOS-INTENT-4 §8.6). A skill loader **MUST NOT** report
that it is ready while a skill it hosts is emitting registrations,
the re-emission of OVOS-INTENT-4 §10 included. The initial set is the
set of skills the loader starts with. A skill that the loader
installs, upgrades or reloads later is not part of it.

A pipeline plugin that has received registrations and has not yet
absorbed them is loading (§2), so condition 1 keeps the orchestrator
not ready until the intents of the initial skills can be matched.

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

Readiness is state of the orchestrator process. It is not stored on
the bus (OVOS-SESSION-2 §2.1). An orchestrator that restarts is not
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

When its bound expires, a participant **MUST** do the following:

- **Its own units.** A unit is one thing the participant loads
  itself: a pipeline plugin for the orchestrator, a skill for a skill
  loader. The participant treats each unit that has not finished
  loading as failed to load. It stops waiting for the unit, names the
  unit in `failed` (§4.2), and logs the unit and the bound. For the
  orchestrator, the plugin is then not loaded and condition 1 of §2
  is true for it. For a skill loader, the skill has failed to load
  (§2.1). A unit whose load finishes after the bound **MAY** be put
  in service; the participant then removes it from `failed`.
- **Roster members.** The orchestrator stays not ready while a roster
  member has not reported that it is ready. It does not assume that
  the member finished: only the member can state that. From the
  expiry of the bound the orchestrator answers the readiness query
  with `reason: "timeout"` and names each such member in `pending`,
  and it logs each one. It continues to query, and it becomes ready
  when the last such member reports that it is ready.

A participant that has no roster is therefore ready when its bound
expires, at the latest. An orchestrator with a roster is ready by
then, or it answers `ready: false` with `reason: "timeout"` and the
identifiers it waits for.

The outcome of a load that does not finish is always visible on the
bus. Before the bound, the participant answers the query with
`reason: "loading"`. After the bound, it answers with the unit in
`failed`, or with `reason: "timeout"` and the member in `pending`. A
running participant never answers a query with silence (§4.1). Each
utterance that arrives while the orchestrator is not ready still gets
its end marker with `error` (§3).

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

- run a transformer chain, compose the effective pipeline or call
  `match` (OVOS-PIPELINE-1 §6.1);
- emit `ovos.intent.matched`, `ovos.intent.unmatched`, a dispatch or
  a handler-lifecycle Message (OVOS-PIPELINE-1 §7, §8, §9.2, §9.3):
  none of these events occurred;
- emit `ovos.utterance.speak`: that topic carries the response of a
  dispatched handler (OVOS-PIPELINE-1 §9.6), and no handler was
  dispatched;
- change a field of the session. The Messages of the decline carry
  the session of the entry-topic Message as it arrived;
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
| `reason` | string | when `ready` is `false` | Why the participant is not ready. `"loading"`: its initial load is in progress and its readiness bound has not expired. `"timeout"`: its readiness bound expired and a roster member it waits for has not reported that it is ready (§2.3). |
| `pending` | array of strings | no | The identifiers of what the participant still waits for: a `pipeline_id`, a `skill_id` or a `component_id`. |
| `failed` | array of strings | no | The identifiers of what failed to load and is not in service: a `pipeline_id` or a `skill_id`. |

`reason` **MUST** be present when `ready` is `false` and **MUST** be
absent when `ready` is `true`. A participant that answers with
`reason: "timeout"` **MUST** send `pending` with the identifier of each
roster member it waits for. A participant **MUST** send `failed` while
a unit it abandoned at its readiness bound is not in service (§2.3). An absent
`pending` or `failed` means that the participant does not report the
list. It does not mean that the list is empty; a participant that
reports an empty list sends `[]`. A consumer **MUST NOT** require
either list.

The identity of the answering participant is the payload
`component_id`. A consumer **MUST NOT** take it from `source` or from
another derivation key, which carry no identity for the answering
component (OVOS-MSG-1 §5.2).

A participant reports facts it knows. It **MUST NOT** report `ready:
true` for a load it has not completed, and it **MUST NOT** report the
state of another participant as its own.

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

## 5. Conformance

A conforming orchestrator:

- is not ready while a configured pipeline is loading, while any of
  the initial skills is still loading, or while what they registered
  cannot yet be matched (§2, §2.1);
- once ready, stays ready (§2);
- never runs the pipeline loop while not ready, substituting the
  decline of §3 for every utterance that would enter the lifecycle;
- resumes ordinary matching as soon as it is ready.

A conforming pipeline plugin gives its true state, loading or loaded,
to the orchestrator that hosts it (§2).
