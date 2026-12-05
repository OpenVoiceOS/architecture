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

A pipeline is either **loading** or **loaded**. It is loaded when it
is able to match intents against what is registered with it: its
models, indexes and any other state it needs to answer a `match`
(OVOS-PIPELINE-1 §4) call are in place. It does not stop being loaded
because more intents are registered later; it keeps serving what it
had and gains the new intents when it has absorbed them.

The orchestrator is **ready** once every configured pipeline is
loaded and the skills it routes to have been registered (§2.1).
Readiness is reached once and is not lost: a pipeline gaining intents
or a skill being installed later does not make the orchestrator
unready.

A pipeline that fails to load does not hold readiness back for ever.
It cannot match, so the orchestrator treats it as not configured and
reports the failure the way it reports any other error; nothing more
needs to be specified here, and no further signal is defined.

An implementation **MAY** consider itself not ready until other
subsystems it depends on to serve a request correctly (audio output,
a listener, a GUI surface) are ready too.

### 2.1 Skills

An utterance that belongs to a skill that has not registered yet is
matched to whatever else is registered, or to nothing. The orchestrator
therefore **MUST NOT** be ready until every skill the component that
loads skills started with has finished loading. How the orchestrator
learns this is implementation-defined, but it **MUST** be able to
learn it when it starts after that load already finished, rather than
wait for a notification sent before it was listening.

A skill that has finished loading has registered its intents, but a
pipeline can still be absorbing them (§2): until it has, an utterance
for that skill is matched as if the skill were absent. The
orchestrator therefore **MUST NOT** be ready until the intents the
initial skills registered are available for matching in every
pipeline they were registered with. How the orchestrator learns this
is implementation-defined.

Both conditions apply to the initial set of skills only, and only to
reaching readiness the first time. A skill installed, upgraded or
reloaded afterwards **MUST NOT** make the orchestrator unready, and
neither does a pipeline absorbing what that skill registers.

A deployment with no component that loads skills has nothing to wait
for here.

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

## 4. Conformance

A conforming orchestrator:

- is not ready while a configured pipeline is loading, while any of
  the initial skills is still loading, or while what they registered
  cannot yet be matched (§2, §2.1);
- once ready, stays ready (§2);
- never runs the pipeline loop while not ready, substituting the
  decline of §3 for every utterance that would enter the lifecycle;
- resumes ordinary matching as soon as it is ready.

A conforming pipeline does not answer a `match` call with partial
state while it is loading.
