# Boot Readiness and the Utterance Lifecycle

**Spec ID:** OVOS-READY-1 · **Version:** 1 · **Status:** Draft

This document defines when the orchestrator is ready, and the one
requirement it places on the utterance lifecycle (OVOS-PIPELINE-1
§6/§9.1): an utterance that arrives before the orchestrator can answer
**MUST NOT** enter the pipeline loop at all.

It builds on OVOS-PIPELINE-1 (the utterance lifecycle and pipeline
plugin abstraction this spec gates), OVOS-MSG-1 (the envelope and the
derivations), OVOS-SESSION-1 (the response language) and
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

Until the orchestrator is ready (§2), it **MUST NOT** run the pipeline
loop (OVOS-PIPELINE-1 §6) for an incoming `ovos.utterance.handle`
(§9.1) that would otherwise enter the lifecycle. A Message dropped for
a malformed `session` carrier (OVOS-SESSION-1 §2.5) is dropped first,
ready or not: it gets no response and no end marker. For every other
utterance the orchestrator **MUST** instead:

1. respond with either a short "still starting" dialog on
   `ovos.utterance.speak` (§9.6) or a non-verbal error sound on
   `ovos.audio.play_sound` (OVOS-AUDIO-1 §4.2); the choice is
   implementation-defined. A spoken dialog **MUST** be
   rendered in the language OVOS-SESSION-1 §3.2.3 gives for
   responses: `output_lang` when the session sets it, otherwise the
   utterance language resolved at intake (§3.2.7). An implementation
   with no localization for that language **MUST** play the error
   sound instead, never a dialog in some other language;
2. set `error` to `"not_ready"` in the payload of the end marker of
   step 3 (§3.1), so a listener can tell this decline apart from an
   ordinary end of an utterance and knows why it happened;
3. emit `ovos.utterance.handled` (§9.5) exactly once: the decline is
   a terminal path like any other, so a caller does not wait on an
   end marker that never arrives;
4. produce none of the pipeline-loop side effects (§8's
   handler-lifecycle trio, `ovos.intent.matched` / `.unmatched`): none
   of them ran.

The response of step 1 and the end marker of step 3 are derived from
the entry-topic Message (OVOS-MSG-1 §5), so they carry its
`context.session`. No handler was dispatched: the dialog is the one
`ovos.utterance.speak` that does not derive from a dispatch
(OVOS-PIPELINE-1 §9.6). The orchestrator is its author, not a skill,
so it sets no `context.skill_id` and **MUST** remove one inherited
from the entry-topic Message; otherwise the output layer would
attribute the decline to that skill.

An error sound reaches nobody in a deployment with no audio output
(OVOS-PIPELINE-1 §9.6). There the `error` on the end marker is what a
client has to go on; how it shows the user that the assistant is
still starting is the client's choice.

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
