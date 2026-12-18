# Face Subsystem Specification

**Spec ID:** OVOS-FACE-1 · **Version:** 1 · **Status:** Draft

This specification defines the **face** — the assistant's face as an
output of its own, next to its voice. A face listens, thinks and
speaks along with the assistant, sleeps when it sleeps, and shows a
feeling, makes a short move or looks somewhere when a component asks
it to. What draws it is open: a screen, a character grid, an LED
matrix, a robot's motors, several of them at once.

A face is not part of the display. A screen is one place a face can
be, and a display's render backend (OVOS-GUI-1) is one kind of face
backend; a robot with no screen has a face as well, and so does a
faceplate of LEDs. This specification fixes what a face follows and
what it can be asked to show, so that a producer uses one vocabulary
without knowing what draws the face, and a face backend draws it
without knowing which component asked.

It builds on these companion specifications:

- **OVOS-MSG-1** — the Message envelope and the session carrier
  every Message defined here travels in;
- **OVOS-SESSION-1** — the `session_id` that names whose interaction
  a signal concerns;
- **OVOS-AUDIO-IN-1**, **OVOS-PIPELINE-1** and **OVOS-AUDIO-1** — the
  topics that say the assistant is listening, thinking and speaking,
  and the mouth shapes of its speech;
- **OVOS-GUI-1** — the display subsystem, whose render backends may
  be face backends (§3.2).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
and **MAY** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **the face model** (§2) — the face as an output, the bus as its
  contract, and any number of face backends;
- **face backends** (§3) — what a face backend is, and the two ways it
  hears the bus;
- **what a face follows** (§4) — the assistant's states and the mouth
  shapes of its speech, from topics other specifications define;
- **face cues** (§5) — the topic a component emits to make the face
  react: expressions, gestures and gaze, each with a fallback;
- **precedence** (§6) — how speech, the assistant's states and cues
  share one face;
- **sessions** (§7) — which interactions a face follows;
- **what a face can show** (§8) — an optional question a producer
  may ask the face backends;
- **bus surface** (§9) and **conformance** (§10).

It does **not** define:

- **how a face looks or moves** — its drawing, animation, colours,
  motors and timing are each backend's own;
- **a face service** — no process is required between producers and
  face backends; the topics are the contract;
- **the display** — pages, templates and the display's resting state
  are OVOS-GUI-1's; a display may show a face as one of them;
- **hardware access** — how a backend drives a screen, LEDs or
  motors is a deployment concern;
- **emotion recognition or inference** — which feeling fits a moment
  is the producer's decision; this specification only carries it.

---

## 2. The face model

### 2.1 An output, like speech

The assistant's face is an output in the way its voice is. Producers
say what the face should express; face backends decide how. A
producer **MUST NOT** address a particular backend, and a backend
**MUST NOT** depend on which component emitted a signal.

### 2.2 The bus is the contract

Every signal a face follows is a Message on the bus. There is no face
service: producers emit, and every face backend that hears a signal
acts on it. A deployment **MAY** run a component that relays or
filters these topics (a bridge, OVOS-BRIDGE-1); it adds nothing to
the contract.

### 2.3 Any number of faces

A device **MAY** have no face, one face or several: a screen and a
robot's head, a screen in each of two rooms. Each face backend acts on
the signals independently. A producer cannot tell how many faces
showed a cue, and **MUST NOT** need to: a face is a peripheral, voice
is primary, and an application functions with no face at all.

---

## 3. Face backends

### 3.1 What a face backend is

A **face backend** is a component that draws a face from the signals
of this specification: it follows the assistant's states (§4), shows
face cues (§5) and their fallbacks, and keeps the precedence of §6.
How it is built, loaded and configured is its own. A backend **MUST
NOT** fail on a signal, field or name it does not recognise; it
ignores it.

### 3.2 Two ways to hear the bus

A face backend hears the signals in one of two ways:

- **On the bus.** A backend connected to the bus — a hardware plugin
  driving a faceplate, LEDs or motors, or any client of the bus —
  subscribes to the topics of §9 itself.
- **Through the display.** A render backend of OVOS-GUI-1 that draws a
  face receives the same topics as status events from the GUI service
  (OVOS-GUI-1 §5.3, §5.5), with `event_name` the topic and `data`
  unchanged. It is a face backend for the face it draws, usually its
  resting display (OVOS-GUI-1 §6.9). No GUI template shows a face: the
  face is not a page an application shows.

Both are face backends in full: this specification makes no
difference between them.

---

## 4. What a face follows

### 4.1 The assistant's states

A face backend **SHOULD** follow the assistant's states from the
topics below, which other specifications define. They are the same
set OVOS-GUI-1 §5.3 delivers to render backends.

| Face state | Begins with | Ends with | Scope |
|------------|-------------|-----------|-------|
| listening | `ovos.listener.wakeword`, `ovos.listener.record.started` (OVOS-AUDIO-IN-1 §6.5, §6.1) | `ovos.listener.record.ended` (§6.2), `ovos.stt.failed` (§5) | device-wide |
| thinking | `ovos.utterance.handle` (OVOS-PIPELINE-1 §9.1), `ovos.intent.handler.start` (§8) | `ovos.intent.handler.complete`, `ovos.intent.handler.error` (§8), `ovos.intent.unmatched` (§9.3), `ovos.utterance.handled` (§9.5) | per-session |
| speaking | `ovos.audio.output.started` (OVOS-AUDIO-1 §5.1) | `ovos.audio.output.ended` (§5.2) | per-session |
| asleep | `ovos.listener.sleep` (OVOS-AUDIO-IN-1 §6.3) | `ovos.listener.awoken` (§6.4) | device-wide |

How a face shows each state is the backend's own. A face with no way
to show a state **MAY** leave it out.

### 4.2 The mouth

While the assistant speaks, a face backend that draws a mouth
**SHOULD** move it with the mouth shapes of the speech,
`ovos.audio.output.visemes` (OVOS-AUDIO-1 §5.4), timed against
`ovos.audio.output.started`. A backend without a mouth, or without
viseme data for an utterance, **MAY** move a mouth by its own timing
or not at all.

---

## 5. Face cues

### 5.1 The topic

A face cue asks the face to show a feeling, make a short move, or
look somewhere. It does not start or end an interaction, and it does
not change what the display shows: an application can make the face
react while its own page is on the screen. Any component **MAY** emit
it.

| Topic | `data` | Meaning |
|-------|--------|---------|
| `ovos.face.cue` | the fields below | Show an expression, make a gesture, or look in a direction. |

| Field | Type | Meaning |
|-------|------|---------|
| `expression` | string, or array of strings | The expression to hold, from §5.2. An array lists the producer's own alternatives in order of preference; the backend shows the first it can draw. |
| `gesture` | string | A move made once, from §5.3. |
| `side` | string: `left` \| `right` | Which eye, for `wink`. `left` is the default. |
| `gaze` | string: `centre` \| `left` \| `right` \| `up` \| `down` \| `up_left` \| `up_right` \| `down_left` \| `down_right` | Where the eyes look (§5.4). |
| `duration_ms` | number, ms | How long `expression` and `gaze` hold before the face returns to `neutral` and `centre`. When omitted they hold until a later cue changes them. |

A cue carries at least one of `expression`, `gesture` and `gaze`.
Fields it omits leave that part of the face as it is. An expression
of `neutral` and a gaze of `centre` end a held cue.

### 5.2 Expressions

An expression is a feeling the face holds. Each name has a fallback:
a backend that cannot draw an expression **MUST** show its fallback,
and that one's fallback in turn, down to `neutral`. A face with few
expressions still reacts in the right direction, and a producer can
use the whole vocabulary without knowing which backend draws it.

| Expression | Meaning | Fallback |
|------------|---------|----------|
| `neutral` | The face at rest. | — |
| `happy` | Pleased, glad. | `neutral` |
| `sad` | Disappointed, sorry. | `neutral` |
| `surprised` | Eyes wide; something unexpected. | `neutral` |
| `sleepy` | Eyes half closed. | `neutral` |
| `thinking` | Working out an answer. | `neutral` |
| `pondering` | Thoughtful, considering; calmer than `thinking`. | `thinking` |
| `confused` | Did not understand. | `thinking` |
| `skeptical` | Doubtful, unconvinced. | `confused` |
| `waiting` | Waiting for the user, attentive. | `neutral` |
| `working` | Busy with a longer task. | `thinking` |

An array in `expression` is tried first, in order, and the fallback
chain of its last entry after it. A name a backend does not recognise
counts as one it cannot draw.

### 5.3 Gestures

A gesture is a move made once; the face then returns to the
expression and gaze it held. A gesture has a fallback like an
expression; a gesture with no fallback is skipped.

| Gesture | Meaning | Fallback |
|---------|---------|----------|
| `blink` | Both eyes close and open. | — |
| `wink` | One eye, named by `side`, closes and opens. | `blink` |
| `roll_eyes` | The eyes roll up and round. | a short `gaze` of `up` |
| `cross_eyed` | The eyes turn in towards each other. | — |

### 5.4 Gaze

Directions are the face's own as the person in front of it sees them:
`left` is the viewer's left. A gaze a backend cannot draw falls back
to its horizontal part (`up_left` to `left`), then to `centre`. A
backend that turns a head rather than eyes **MAY** turn the head.

---

## 6. Precedence

One face shows the assistant's states, its speech and the cues of any
number of producers. A face backend keeps this order:

1. **Speech keeps the mouth.** While the face speaks (§4.1), the mouth
   follows the mouth shapes (§4.2); an expression shapes the eyes
   only, where the backend can separate them.
2. **Asleep keeps the face.** While asleep, a backend **MAY** ignore
   expressions and gaze; a `blink` or `sleepy` **MAY** still show.
3. **The latest cue wins**, field by field: a later `expression`
   replaces a held one, a later `gaze` a held gaze, and a cue that
   omits a field leaves it as it is. Gestures are played in the order
   they arrive, or the later one is played in place of the earlier.
4. **The assistant's states combine with a cue as the backend
   chooses**: a `thinking` face and a held `happy` expression may
   blend, or one may wait for the other.

A backend under reduced motion **MAY** show a gesture as a still or
skip it.

---

## 7. Sessions

The states of §4.1 marked per-session, and face cues, concern one
session's interaction, named by the `session_id` of the Message's
session (OVOS-SESSION-1). A face backend **MAY** follow only the
sessions it serves — a face in the kitchen shows the kitchen's
interactions, not a reply on a phone — and otherwise follows all.
`"default"` is a session like any other, not a wildcard. Device-wide
states concern the device the face belongs to, whatever their
session.

---

## 8. What a face can show

A producer never needs to know what the faces can draw: the fallbacks
of §5 make every cue safe. A producer that wants to choose — a game
that only winks where a wink shows — **MAY** ask.

| Topic | Direction | `data` |
|-------|-----------|--------|
| `ovos.face.capabilities.get` | producer → face backends | `{}` |
| `ovos.face.capabilities` | each face backend → the asker | the fields below |

A face backend **SHOULD** answer `ovos.face.capabilities.get` with one
`ovos.face.capabilities` Message, the response derivation of the
request (OVOS-MSG-1), carrying:

| Field | Type | Meaning |
|-------|------|---------|
| `face` | string | A name for this face, stable across restarts (`"kitchen-screen"`, `"mark1-faceplate"`). |
| `expressions` | array of strings | The expressions of §5.2 it draws itself, without a fallback. |
| `gestures` | array of strings | The gestures of §5.3 it draws itself. |
| `gaze` | boolean | Whether it shows gaze. |
| `mouth` | boolean | Whether it moves a mouth with speech (§4.2). |

Several faces answer separately; no answer means no face, or none
that answers. A producer **MUST NOT** wait for an answer before it
emits a cue.

---

## 9. Bus surface

| Topic | Direction | Defined in |
|-------|-----------|------------|
| `ovos.face.cue` | any component → face backends | §5 |
| `ovos.face.capabilities.get` | producer → face backends | §8 |
| `ovos.face.capabilities` | face backend → producer | §8 |
| the assistant's states | their services → face backends | §4.1 (defined elsewhere) |
| `ovos.audio.output.visemes` | audio output → face backends | §4.2 (OVOS-AUDIO-1 §5.4) |

---

## 10. Conformance

### 10.1 A conforming producer MUST

- emit a cue with at least one of `expression`, `gesture` and `gaze`
  (§5.1), with names from §5.2–§5.4 or, in an `expression` array, its
  own alternatives before them;
- not address a particular face backend (§2.1), and not wait for an
  answer to `ovos.face.capabilities.get` before it emits a cue (§8);
- function with no face backend present (§2.3).

### 10.2 A conforming face backend MUST

- never fail on a topic, field or name it does not recognise (§3.1);
- show the fallback of an expression, gesture or gaze it cannot draw,
  down to `neutral`, `centre`, or skipping a gesture with none (§5);
- let speech keep the mouth where it draws one (§6).

### 10.3 A conforming face backend SHOULD

- follow the assistant's states (§4.1) and move a mouth with the
  visemes where it draws one (§4.2);
- keep the precedence of §6;
- answer `ovos.face.capabilities.get` (§8).

### 10.4 Non-goals

The following are outside this specification and **MUST NOT** be
inferred from it: how a face looks, moves or sounds; a face service
or a plugin entry point for face backends; which expression fits a
moment; and the display's pages and resting state (OVOS-GUI-1).

---

## See also

- [OVOS-GUI-1](gui-1.md) — the display; a render backend that draws a
  face is a face backend (§3.2).
- [OVOS-AUDIO-1](audio-out.md) — speech output and its mouth shapes.
- [OVOS-AUDIO-IN-1](audio-in.md) — listening, sleep and wake.
- [appendix/divergences.md](appendix/divergences.md) §5.7 — the Mark 1
  `enclosure.eyes.*` and `enclosure.mouth.*` topics and their
  successors.
