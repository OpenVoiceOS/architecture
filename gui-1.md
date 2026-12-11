# GUI Display Subsystem Specification

**Spec ID:** OVOS-GUI-1 · **Version:** 1 · **Status:** Draft

This specification defines the **GUI display subsystem** — the layer
through which a voice application declares **what** to display, and a
set of render backends decide **how** to display it. It decouples
applications from rendering technology: an application states its
display intent in terms of a fixed vocabulary of semantic templates,
and any number of independently-installed render backends turn those
intents into pixels (or a character grid, or a synthesized face, or
spoken supplementary cues).

The subsystem is a voice-OS peripheral, not the primary interaction
surface. Voice is primary; the display **accompanies** speech and
**never** drives interaction. A conforming application functions with
no display attached.

It builds on three companion specifications:

- **OVOS-MSG-1** — the Message envelope (`type` / `data` / `context`)
  and its `forward` / `reply` / `response` derivations;
- **OVOS-SESSION-1** — the `session` carrier and the reserved
  `session_id` value `"default"`;
- **OVOS-SESSION-2** — session lifecycle and the client-authority
  rule.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
**MAY**, and **RECOMMENDED** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- the **display-decoupling model** (§2) — applications declare display
  intent semantically; render backends are interchangeable;
- the **closed template vocabulary** (§3) — the fixed, curated set of
  `SYSTEM_*` templates and each template's normative session-data
  keys;
- the **wire protocol** (§4) — the `gui.value.set`,
  `gui.value.replace` and `gui.page.show` Message shapes, the
  `gui.page.focus` request a render backend sends, where a GUI
  Message names its namespace, and the namespace lifecycle topics;
- **addressing and routing** (§5) — the rule that a GUI Message is
  routed solely by its `session_id`, and the `ovos.notification.*`
  topics shown outside the templates;
- the **adapter contract** (§6) — how a render backend is discovered,
  what events it receives, its handler and hook obligations, and
  capability-degradation guidance;
- the **interaction path** (§7) — the events a render backend emits
  back to the originating application, as `gui.interaction`;
- **conformance** (§8).

This specification does **not** define:

- the **rendering** of any template — layout, typography, colour,
  animation, the choice of toolkit or markup; these are owned by each
  render backend;
- the **transport, framing, authentication, or encryption** between a
  render backend and its clients — a backend-internal, layer-2
  concern;
- **session lifecycle** — when a session begins, ends, expires, or
  resumes (owned by OVOS-SESSION-2);
- **capability negotiation** as a wire protocol — §6.5 gives
  degradation *guidance*, not a negotiation handshake;
- **media acquisition or playback** — a display template carries only
  the metadata a player UI renders; the audio/video stream itself is
  owned by the media subsystem;
- the **internal API** of any application-side helper — method names,
  argument shapes, and language bindings of a GUI client library are
  non-normative; §9 gives one as an informative example.

---

## 2. Model

### 2.1 What and how are separated

An application declares display intent by naming a **template** from
the closed vocabulary (§3) and supplying that template's
**session data** — a flat key-value map describing the content to
render. The application states *what* (a weather card, a list, a
confirmation); it does not state *how* (no markup, no widget tree, no
layout, no asset bundle for any specific toolkit).

A **render backend** (an *adapter*, §6) receives the template name and
its session data and renders them in whatever technology it embodies.
Multiple adapters render the same intent simultaneously (§6.4):
multi-modal output is the default, not an exception.

The component sitting between the application and the adapters is the
**GUI service**: a state-and-dispatch hub that holds per-session
display state, fans template events out to every installed adapter,
and runs the namespace lifecycle (§4.3). The GUI service performs no
rendering of its own and operates no client transport.

### 2.2 Namespace

Every display intent is owned by a **namespace** — an opaque string
that scopes a stack of display state. By convention the namespace is
the originating application's identifier (its `skill_id`, INTENT-3 §3),
and this specification uses *namespace* and the producing identifier
interchangeably. An adapter receives the namespace with every event so
it can attribute, group, and tear down state per producer.

Within a session, namespaces form a **last-activated-on-top** stack
(§4.3). The top namespace is the one currently presented.

### 2.3 Voice-first invariants

- A render backend is **optional**. When none is installed, the wire
  protocol of §4 is still emitted; it is simply observed by nobody.
  An application **MUST NOT** require a display to function and
  **MUST NOT** block waiting for a GUI-originated event (§7).
- The display **accompanies** a spoken interaction. A template that
  solicits a response is a visual companion to a concurrent spoken
  prompt; the spoken path **MUST** remain sufficient on a client with
  no display. The interactive companions of §3.4 are such templates;
  their GUI reply is a shortcut (§7.2).

---

## 3. The template vocabulary

### 3.1 A closed set, by design

The template vocabulary is a **deliberately fixed, curated set**. It
is closed *on purpose*: a small, stable vocabulary lets a render
backend style each template once and have every application inherit a
single, consistent, glanceable presentation across a heterogeneous and
varying display surface. The same intent looks coherent whether it
lands on an embedded panel, a phone browser, a desktop window, or a
synthesized face.

This is the curated-surface model: the set does not grow to fit
individual applications. A template earns inclusion by **ubiquity** —
it represents a display need reimplemented across voice applications
generally, not a need specific to one. The set is closed against
ad-hoc extension and **grows only by amendment of this
specification**, under the versioning policy this corpus states
(VERSIONING.md). An application **MUST NOT** invent template names; a render
backend **MUST NOT** rely on template names outside this section.

### 3.2 Template name form

A template name is a string beginning with the reserved prefix
`SYSTEM_`. The prefix is reserved by this specification: it is the
discriminator the GUI service uses to recognise a conformant template
intent (§4.3). A page name that does not begin with `SYSTEM_` is **not
a template of this specification**; a conforming GUI service **MUST
NOT** dispatch it as a template (§4.3).

A page name that **does** begin with `SYSTEM_` but names no template
in §3.4's catalogue is not
recognised by any adapter conformant to this version. This is not a
protocol error: it is the ordinary case of an adapter receiving a
template it cannot render, and is handled exactly as §6.5 already
requires — an adapter **MUST NOT** fail on it, and **MUST** treat it as
an undispatchable template (decline as a no-op, or degrade if a
degradation applies). The reserved prefix names the discriminator; it
does not guarantee every `SYSTEM_`-prefixed name is currently defined
or renderable.

A conforming GUI service **MUST** emit an observable diagnostic
naming a `SYSTEM_`-prefixed page name it dispatches that names no
template in §3.4's catalogue,
so that a deployment in which no installed adapter recognises the
template is still diagnosable rather than silently rendering
nothing. This specification defines no wire topic for the diagnostic;
absent one, the GUI service **MUST** log it. The GUI service **MUST**
continue checking the remaining entries of the namespace's
`page_names` (§4.2) after emitting the diagnostic; an unrecognised
entry **MUST NOT** stop the dispatch of the active entry. The held
entries are checked, not dispatched (§4.2).

### 3.3 Session-data typing rules

Each template below lists its session-data keys. Unless stated
otherwise:

- string-typed keys carry plain text;
- numeric keys carry finite JSON numbers (OVOS-MSG-1 §6);
- an **omitted** optional key means "the render backend supplies its
  own default or omits the element";
- an explicit JSON `null` on a key in `gui.value.set` **removes** that
  key from the namespace's cumulative session data (§4.2). A producer
  that wants a previously set key gone sends it as `null`; a producer
  that has never set a key omits it. The two are not interchangeable
  on the `persist` field of `gui.page.show` (§4.2): it is omitted when
  unset, never sent as `null`;
- an **image-bearing key** is `image`, `icon`, `media_image`, or the
  `image` of any item or entry in an array (for example list and
  grid items, playlist and search-result entries). It carries **either** an
  `http(s)` URL **or** a `data:` URI whose media type is `image/*`
  (§3.5). A producer **MUST NOT** place a
  local filesystem path on the wire; a render backend **MUST NOT** be
  required to read the producer's filesystem (§3.5).

Session data is **cumulative within a namespace**: keys set by earlier
template events persist until the namespace is cleared (§4.3) or its
data is replaced with `gui.value.replace` (§4.2). A
render backend **MUST** treat the session-data map delivered with an
event as the authoritative current state for that namespace and
**MUST NOT** assume a key absent from one event has been deleted
unless the namespace was cleared, its data was replaced, or the key
was removed by an explicit `null` (§4.2). Cumulative state, like the namespace
stack itself, is scoped per `session_id` (§4.3, §5.1) — accumulation
in one session's namespace has no effect on the same namespace name in
another session.

### 3.4 Catalogue

The vocabulary comprises the following templates. "Keys" lists each
template's session-data keys; a key marked *(req)* is required for the
template to render meaningfully, all others are optional.

#### State and feedback

| Template | Keys | Meaning |
|----------|------|---------|
| `SYSTEM_loading` | `label` (string) | An indeterminate progress indication with an optional label. |
| `SYSTEM_status` | `label` (string), `success` (boolean) | A terminal success/failure result. `success` selects the affirmative or negative presentation. |
| `SYSTEM_error` | `label` (string, *req*), `detail` (string) | An error, with a short message and optional detail. |

A session returns to its resting display when its namespace stack
empties, through the idle hook (§4.3, §6.3),
and what that display shows is owned entirely by the render backend
(§6.9).

#### Content primitives

| Template | Keys | Meaning |
|----------|------|---------|
| `SYSTEM_text` | `text` (string, *req*), `title` (string) | A scrollable plain-text view with an optional heading. |
| `SYSTEM_image` | `image` (string, *req*), `caption` (string), `title` (string), `fill` (string: `fit` \| `crop` \| `stretch`), `background_color` (string, hex) | A static image. `fill` is scaling guidance; `image` obeys §3.3 / §3.5. |
| `SYSTEM_animated_image` | same as `SYSTEM_image` | An animated image (e.g. GIF / WebP). Carries identical keys to `SYSTEM_image`. |
| `SYSTEM_list` | `title` (string), `items` (array of `{title (req), subtitle, image}`, *req*) | A scrollable list of labelled items; each item carries an optional thumbnail. |
| `SYSTEM_grid` | `title` (string), `items` (array of `{image (req), title}`, *req*) | An image-primary tile grid; tiles are equal-weight and the backend chooses the column count. |
| `SYSTEM_table` | `title` (string), `columns` (array of string, *req*), `rows` (array of array of cell, *req*) | A columnar table. Each row **MUST** have the same length as `columns`. A cell is a string, a number, a boolean or `null`; `null` is an empty cell. An object or an array is not a valid cell, and a backend shows it as an empty cell. A backend pads a short row with empty cells and truncates a long row to the length of `columns`, and **MAY** report the row. |
| `SYSTEM_html` | `html` (string, *req*), `resource_url` (string) | **Discouraged.** A raw-HTML escape hatch (§3.6). |
| `SYSTEM_url` | `url` (string, *req*) | **Discouraged.** A full web-page escape hatch (§3.6). |

#### Media

| Template | Keys | Meaning |
|----------|------|---------|
| `SYSTEM_audio_player` | `title` (string, *req*), `artist`, `album`, `image`, `position` (number, ms), `duration` (number, ms; `-1` = unknown/live), `playing` (boolean) | A now-playing card for audio. Visual only; the stream is owned by the media subsystem (§7.1). |
| `SYSTEM_video_player` | `uri` (string, *req*), `title` (string), `playing` (boolean) | A video surface; the render backend renders the stream. |
| `SYSTEM_media_player` | `media_title`, `media_artist`, `media_album`, `media_image`, `media_uri`, `media_position` (number, ms), `media_duration` (number, ms; `-1` = unknown/live), `media_playback_state` (string: `playing` \| `paused` \| `stopped` \| `loading` \| `error`), `media_playlist` (array of `{title, artist, image, uri, duration (number, ms)}`), `media_search_results` (array of `{title, artist, image, uri, skill_id, match_confidence (number, 0–1)}`), `media_playlist_position` (number, zero-based index into `media_playlist`) | The unified media-player UI (now-playing, queue, search results). Driven by the media subsystem, not by an ordinary application (§7.1): an ordinary application **MUST NOT** send it. A `media_playback_state` other than `stopped` shows the now-playing view; a backend **MAY** let the user switch to the queue or the search results. With `stopped` or no state, the backend chooses the view. |

The position/duration convention is **uniform across both templates
that carry position and duration**: `SYSTEM_audio_player` and
`SYSTEM_media_player` count in **milliseconds**, with `-1` meaning unknown/live on
`duration` and `media_duration`. An omitted duration also means
unknown. A position is never `-1`; an omitted position means unknown.
Two
templates sharing one screen role must not disagree on units — a
producer targeting both, or an adapter rendering either, would
otherwise need per-template unit tables for what is semantically
the same pair of fields.

This specification does not fix the media subsystem's namespace. A
GUI service that knows it **SHOULD** emit an observable diagnostic
when another namespace sends `SYSTEM_media_player`, and **MUST** still
dispatch the template.

#### Domain cards

These templates are first-class **because they are reimplemented
across voice assistants generally** — ubiquity is the inclusion
criterion (§3.1).

| Template | Keys | Meaning |
|----------|------|---------|
| `SYSTEM_clock` | — | A self-updating clock. Requires no session data; the backend derives the time from the device clock. |
| `SYSTEM_timer` | `end_time` (number, Unix seconds, *req*), `label` (string), `count_up` (boolean), `start_time` (number, Unix seconds) | A self-updating timer. `count_up` false counts down to `end_time`; true counts up from it. The backend derives the displayed value from the device clock — no polling by the producer. `start_time` is when a countdown began, so a backend that joins late can draw its progress. A count-up shows zero until `end_time`. A countdown past `end_time` shows the time elapsed since `end_time`, marked as expired. |
| `SYSTEM_weather` | `current_temp` (number, *req*), `min_temp` (number), `max_temp` (number), `unit` (string: `C` \| `F`), `condition` (string, *req*), `condition_code` (string, enumerated below), `icon` (string), `location` (string), `forecast` (array of `{time (number, Unix seconds, req), period_seconds (number), min_temp, max_temp, condition_code}`) | A weather summary card. `unit` applies to every temperature in the card, `forecast` included; when it is omitted the backend assumes the unit of its own locale. `condition` is display text; `condition_code` is the key a backend styles the condition from. `icon` is an optional producer-supplied override image (§3.3). `forecast` lists later periods in time order, each `time` the start of its period in Unix seconds (UTC) and `period_seconds` its length; a backend renders the entries it can show or ignores the key (§6.5). |
| `SYSTEM_map` | `latitude` (number, WGS-84, *req*), `longitude` (number, WGS-84, *req*), `zoom` (number, 1–20), `label` (string) | A geographic location; the backend chooses the map provider. |
| `SYSTEM_face` | `sleeping` (boolean), `expression` (string), `gaze` (string) | An avatar face. `sleeping` true is the resting/closed-eyes state, false the awake state. `expression` and `gaze` take the names and fallbacks of the face cues (§5.5) and hold while the page shows; a face cue may change them for a moment. For backends that render a character rather than a screen layout. |

`condition` is free, localised text and `icon` is an image the
producer chose, so neither lets a backend style a condition once for
every application as §3.1 intends; `condition_code` is a closed set
for that purpose. Its values:

| `condition_code` | Meaning |
|------------------|---------|
| `clear` | Clear sky. |
| `partly_cloudy` | Sun and cloud. |
| `cloudy` | Overcast. |
| `fog` | Fog or mist. |
| `drizzle` | Light, fine rain. |
| `rain` | Rain or showers. |
| `snow` | Snow. |
| `sleet` | Sleet, freezing rain, or hail. |
| `thunder` | Thunderstorm. |
| `wind` | Strong wind with no other significant condition. |

A producer **MUST NOT** send a `condition_code` outside this list; a
backend treats an unlisted value as absent. When `condition_code` is
present a backend **SHOULD** style the condition from it, and
**MAY** show `icon` in place of its own styling.

#### Interactive companions

Each of these templates accompanies a spoken prompt and lets the
user answer it on the display. The spoken path stays authoritative
(§2.3); the GUI reply is a shortcut.

| Template | Keys | Meaning |
|----------|------|---------|
| `SYSTEM_confirm` | `question` (string, *req*), `yes_label` (string), `no_label` (string) | A yes/no companion to a spoken question. The labels override the backend's own wording for the two answers. |
| `SYSTEM_select` | `prompt` (string, *req*), `items` (array of `{label (req), value (req), image}`, *req*) | A choice companion to a spoken set of options. `label` is display text; `value` (string or number) is what the reply carries; `image` obeys §3.3 / §3.5. |
| `SYSTEM_input` | `prompt` (string, *req*), `placeholder` (string), `secret` (boolean) | A free-text companion to a spoken question. `secret` true asks the backend to mask the entered text. |

When the user answers on the display, a render backend **MAY** emit
the template's reply event. It travels as the `event` and `data` of a
`gui.interaction` Message (§7.2):

| Template | Reply event | `data` |
|----------|-------------|--------|
| `SYSTEM_confirm` | `confirm` | `{"answer": true \| false}` |
| `SYSTEM_select` | `select` | `{"value": …}`, the `value` of the chosen item, unchanged |
| `SYSTEM_input` | `input` | `{"text": …}`, the entered text as a string |

A backend that cannot take the answer renders the prompt alone, or
degrades per §6.5; the spoken path covers the interaction on its
own.

### 3.5 Image delivery

An image-bearing key (§3.3) carries one of:

- an `http(s)` URL, used as-is by the render backend; or
- a `data:` URI whose media type is `image/*` (e.g.
  `data:image/png;base64,...`), used as-is.

A producer that holds a **local** asset **MUST** resolve it to a
`data:` URI before emission. A producer **MUST NOT** place a bare
filesystem path on the wire, and a render backend **MUST NOT** be
required to mount or read the producer's filesystem. A render backend
**MUST** refuse a bare filesystem path in an image-bearing key, even
when a file exists at that path, and report it; it treats a `data:` URI
of any other media type the same way. This keeps the
wire self-contained: every adapter receives renderable image content
regardless of where it runs.

### 3.6 Raw-passthrough templates are discouraged

`SYSTEM_html` and `SYSTEM_url` are **escape hatches** that hand a
render backend opaque content (raw markup, or an arbitrary web page)
instead of a semantic intent. They exist for edge cases where no
semantic template fits but are **discouraged**: they defeat the consistency the
closed vocabulary exists to provide (§3.1), they cannot be styled or
degraded uniformly, and a render backend that is not a full web
engine cannot honour them. A producer **SHOULD** prefer a semantic
template over `SYSTEM_html` / `SYSTEM_url` wherever one fits, and
**SHOULD NOT** treat raw passthrough as the default path. A render
backend **MAY** decline to render either and **SHOULD** degrade per
§6.5 when it does.

---

## 4. Wire protocol

GUI Messages are ordinary OVOS-MSG-1 envelopes. This section fixes
their `type`, their `data` and the context's `skill_id` (§4.1); the
rest of the `context` (and therefore the `session` carrier and
routing, §5) follows OVOS-MSG-1 and OVOS-SESSION-1 unchanged.

### 4.1 Producing namespace

The producing namespace (§2.2) of a GUI Message is the `skill_id` of
its Message context, the attribution key OVOS-INTENT-4 §3.1 fixes for
skill-originated traffic. The GUI service reads it from the context,
as it reads the `session` (§5.1), and never from `data`. A GUI Message
whose context names no `skill_id` is a producer error: the GUI service
**MUST** ignore it and **MUST** emit an observable diagnostic naming
its `type`. This specification defines no wire topic for the
diagnostic; absent one, the GUI service **MUST** log it.

A producer **MUST** set the context's `skill_id` to its own
identifier on every GUI Message it emits, and **MUST NOT** set it to a
namespace it does not own. This specification defines no mechanism
that verifies the claim: the GUI service trusts the value as delivered
and acts on it (merging session data into that namespace, clearing
that namespace, §4.2), so a Message with a forged `skill_id` clears or
mutates another producer's namespace.
Enforcing this constraint — verifying that the entity emitting a GUI
Message is who its `skill_id` claims — is a trust-boundary concern for
layer-2 systems built on the Message bus (OVOS-MSG-1 §3.4), not
something the GUI wire protocol itself can arbitrate.

### 4.2 Messages

#### `gui.value.set` — push session data

Emitted by a producer to update its namespace's session data. `data`
is the flat content map; the context's `skill_id` names the namespace
(§4.1).

```json
{
  "type": "gui.value.set",
  "data": {
    "current_temp": 22,
    "condition": "Sunny"
  },
  "context": {
    "skill_id": "weather.example",
    "session": { "session_id": "default" }
  }
}
```

On receipt, the GUI service merges the content keys into the named
namespace's cumulative session data (§3.3): a non-`null` value sets
the key, and a `null` value **removes** the key, so a later state
query (§6.7) does not return it. The service forwards the merged map
to every adapter as a session update (§6.3); the delivered map no
longer contains the removed key.

#### `gui.value.replace` — replace session data

Emitted by a producer to replace its namespace's whole session data
in one step. `data` is the new content map; the context's `skill_id`
names the namespace (§4.1).

```json
{
  "type": "gui.value.replace",
  "data": { "text": "Done", "title": "Timer" },
  "context": {
    "skill_id": "weather.example",
    "session": { "session_id": "default" }
  }
}
```

On receipt, the GUI service discards the namespace's cumulative
session data in that session and stores the new map in its place; a
`null` value in the new map is not stored. The namespace stack,
activation and the active entry are unchanged. The service delivers
one session update (§6.3) with the new map.
This exists because a producer that moves to another template has no
other way to drop the earlier template's keys except a clear, which
empties the stack and shows the resting display between the two
templates.

#### `gui.page.show` — request a template

Emitted by a producer to present a template. The first entry of
`page_names` **MUST** be a template name (§3.2).

```json
{
  "type": "gui.page.show",
  "data": {
    "page_names": ["SYSTEM_weather"],
    "index": 0,
    "persist": 30
  },
  "context": {
    "skill_id": "weather.example",
    "session": { "session_id": "default" }
  }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `page_names` | array of string | Templates to present; entry `0` (or the entry at `index`) is the active one. The first entry **MUST** be a `SYSTEM_*` template name. |
| `index` | number | Which entry of `page_names` is the active template. Out-of-range values are clamped to the last entry. |
| `persist` | boolean \| number \| omitted | Namespace persistence (§4.3). |

A `gui.page.show` whose first `page_names` entry is **not** a
`SYSTEM_*` template is not a template intent under this specification.
A conforming GUI service **MUST NOT** dispatch it to adapters as a
template; it MAY reject it or route it to a deployment-specific legacy
path outside this specification's scope.

When `page_names` carries more than one entry, all entries belong to
**one namespace** — they are not independent activations. Only the
entry at `index` is the active template (§4.3 activation applies to it
alone); the other entries are **held**, not rendered, until the active
entry changes. Only a producer changes the active entry through
`gui.page.show`: it re-emits the Message with the same (or an updated)
`page_names` and the new `index`. A render backend **MAY** ask for
another held entry with `gui.page.focus` (below), for example when the
user swipes. This specification does not define what the non-active
entries are *for* beyond this holding behaviour — e.g. a paged or
swipeable presentation is an adapter-side choice, not a normative one.

#### `gui.page.focus` — ask for another held entry, or touch the page

Emitted on the Message bus by an adapter (§6.2) on behalf of a render
backend whose user asked to see another entry of a namespace's
`page_names`. The context carries the `session_id` of the client that
asked (§5.1).

```json
{
  "type": "gui.page.focus",
  "data": { "namespace": "weather.example", "page_number": 1 },
  "context": { "session": { "session_id": "default" } }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `namespace` | string | The namespace whose active entry changes. |
| `page_number` | number | The zero-based entry of that namespace's `page_names` to make active. |

On receipt, the GUI service **MUST**
set that namespace's active entry to `page_number` in that session and
dispatch the newly active entry to every adapter (§6.4) through the
path this section selects for the namespace, whether its entries are
templates or not, so every client of the session stays in step. The
request does not reorder the stack. The GUI service ignores the
request, and emits an observable diagnostic, when `page_number` is out
of range or when the namespace is not on top of that session's stack.
The producer **MAY** observe the Message; its next `gui.page.show`
sets the active entry again.

A render backend learns which entry is active, and how many there
are, from the `index` and `page_count` of each template event (§6.3).
After a valid request the GUI service dispatches the newly active
entry with its new `index`; that dispatch is how a backend learns the
request took effect. A render backend that has not received both
values for a namespace **MUST NOT** send `gui.page.focus` for it.

Every valid `gui.page.focus` also restarts the namespace's removal
timer (§4.3). A request that names the current active entry changes
nothing else and dispatches nothing: it is how a render backend
reports that the user touched the page, so that a namespace the user
is reading does not time out.

#### `gui.clear.namespace` — clear a namespace

Emitted by a producer when it is done displaying. `data` is empty;
the context's `skill_id` names the namespace (§4.1). The GUI service
removes the namespace from the session's active stack (§4.3) and
notifies adapters of deactivation (§6.3).

### 4.3 Namespace lifecycle

For each session (§5) the GUI service maintains an ordered stack of
active namespaces.

- **Activate.** On a `gui.page.show` whose active template is valid,
  the GUI service ensures the producing namespace exists, dispatches
  the template to every adapter (§6.4), and — if the namespace is not
  already on top — moves it to the top of that session's stack,
  invoking the activation hook on every adapter (§6.3).
- **Persist.** `persist` controls how long the activated namespace
  stays on the stack before automatic removal:

  | `persist` | Behaviour |
  |-----------|-----------|
  | `true` | Persistent — stays until cleared. |
  | `false` | Not persistent — the GUI service treats it as omitted. |
  | a number *N* | Visible for *N* seconds, then auto-removed. |
  | omitted / absent | A deployment default applies. RECOMMENDED default: `30` (auto-remove after 30 seconds). |

  A namespace persisted with `persist: true` stays on the stack until
  an explicit `gui.clear.namespace`, even if its producer terminates or
  crashes without emitting one — this specification defines no
  liveness check on producers, so a vanished producer's persistent
  namespace is not reclaimed by any mechanism here. This is a
  deliberate simplicity trade-off: the GUI service does not track
  producer liveness, and cleanup of such an orphaned namespace is left
  to deployer policy (e.g. a supervisor that clears a skill's
  namespaces on process exit).
- **Supersede.** When another namespace moves to the top, each
  non-persistent namespace below it is removed (below). A persistent
  namespace stays on the stack, below the new top. When the
  namespaces above it are removed, it is on top again, and the
  activation hook is invoked for it on every adapter (§6.3).
- **Deactivate / clear.** On `gui.clear.namespace`, on auto-removal by
  the `persist` timer, or when it is superseded while not persistent,
  the namespace is removed from the session's active stack and the
  deactivation hook is invoked on every adapter (§6.3). When the stack
  becomes empty the session returns to its idle presentation, and the
  idle hook is invoked on every adapter with that `session_id` (§6.3).

The lifecycle is **per session**: each `session_id` owns an
independent stack (§5). A namespace activation in one session does not
affect another.

---

## 5. Addressing and routing

### 5.1 `session_id` is the sole routing key

A GUI Message is routed by **one** identifier: the `session_id` in its
`context.session` (OVOS-SESSION-1 §3.1). There is no separate site,
room, location, or audience dimension in this specification. The GUI
service reads the `session_id`, defaulting an absent or empty session
to the reserved value `"default"` per OVOS-SESSION-1 §3.1, and:

- maintains an independent namespace stack per `session_id` (§4.3);
- carries the `session_id` to every adapter on every per-session event
  (§6.3) so the adapter can deliver to the matching client(s).

A render backend's clients each declare the `session_id` they belong
to when they connect (by whatever backend-internal handshake the
backend defines). The backend delivers a per-session event only to the
clients whose declared `session_id` equals the event's `session_id`.
The reserved value `"default"` is **not** a wildcard: a client on
`"default"` receives only `"default"` events.

### 5.2 Shared and multi-room screens

A shared display — several physical screens that should show the same
thing, e.g. a multi-room setup — is expressed entirely at the client
layer: the participating clients **connect with the same
`session_id`**. They then receive the same per-session events and
render identically. This specification needs no group, site, or
location concept; sharing a `session_id` *is* the grouping mechanism.

The common arrangements:

| Arrangement | `session_id` |
|-------------|--------------|
| On-device display (the device's own screen) | `"default"` |
| Shared / multi-room screen group | one shared identifier, used by every screen in the group |
| Standalone remote display (e.g. a phone against a remote server) | that client's own session identifier |

### 5.3 System-wide signals

Signals about the assistant's state reach adapters as **status
events** (§6.3), whatever their session. Each topic below has a
scope:

- **device-wide** — it concerns the device as a whole (the wake word
  and recording on the device's microphone, sleep). A render backend
  **SHOULD**
  broadcast it to all of its connected clients regardless of
  `session_id`; the `session_id` that accompanies it is informational.
- **per-session** — it concerns one session's interaction (thinking,
  speaking), and its `session_id` names that
  session. A render backend **MAY** deliver it only to the clients of
  that `session_id`, so that a reply in one room does not animate the
  screens of another; otherwise it broadcasts it.

A further topic, delivered under the **MAY** below the table, is
device-wide unless its defining specification says otherwise.

A conforming GUI service **MUST** deliver each topic below to every
adapter as a status event, with `event_name` set to the topic and
`data` set to the Message's `data` unchanged. A render backend that
draws listening, thinking or speaking feedback (a face, a light ring,
an indicator) is written against this set.

| Renderer use | Topic | Scope | Defined in |
|--------------|-------|-------|------------|
| listening began | `ovos.listener.wakeword` | device-wide | OVOS-AUDIO-IN-1 §6.5 |
| listening began | `ovos.listener.record.started` | device-wide | OVOS-AUDIO-IN-1 §6.1 |
| listening ended | `ovos.listener.record.ended` | device-wide | OVOS-AUDIO-IN-1 §6.2 |
| listening failed | `ovos.stt.failed` | per-session | OVOS-AUDIO-IN-1 §5 |
| thinking began | `ovos.utterance.handle` | per-session | OVOS-PIPELINE-1 §9.1 |
| thinking began | `ovos.intent.handler.start` | per-session | OVOS-PIPELINE-1 §8 |
| thinking ended | `ovos.intent.handler.complete` | per-session | OVOS-PIPELINE-1 §8 |
| thinking ended | `ovos.intent.handler.error` | per-session | OVOS-PIPELINE-1 §8 |
| thinking ended | `ovos.intent.unmatched` | per-session | OVOS-PIPELINE-1 §9.3 |
| thinking ended | `ovos.utterance.handled` | per-session | OVOS-PIPELINE-1 §9.5 |
| a response is ready | `ovos.utterance.speak` | per-session | OVOS-PIPELINE-1 §9.6 |
| mouth shapes for speech | `ovos.audio.output.visemes` | per-session | OVOS-AUDIO-1 §5.4 |
| speaking began | `ovos.audio.output.started` | per-session | OVOS-AUDIO-1 §5.1 |
| speaking ended | `ovos.audio.output.ended` | per-session | OVOS-AUDIO-1 §5.2 |
| sleep | `ovos.listener.sleep` | device-wide | OVOS-AUDIO-IN-1 §6.3 |
| awoken | `ovos.listener.awoken` | device-wide | OVOS-AUDIO-IN-1 §6.4 |

The GUI service **MAY** deliver further topics as status events. An
adapter **MUST NOT** fail on a status event it does not recognise; it
ignores it.

### 5.4 Notifications

A notification is a short message shown outside the templates: it
does not activate a namespace, never enters a namespace stack (§4.3),
and does not replace what a session shows. Any component **MAY** emit
the topics below. A GUI service **SHOULD** deliver each one to every
adapter as a status event, with `event_name` set to the topic and
`data` unchanged (§5.3). Notifications are device-wide.

| Topic | `data` | Meaning |
|-------|--------|---------|
| `ovos.notification.set` | the fields below | Show a notification, or replace the one with the same `id`. |
| `ovos.notification.clear` | `id` (string, *req*) | Remove the notification with this `id`. An unknown `id` is ignored. |

`ovos.notification.set` carries:

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string, *req* | Identifies the notification for replacement and removal. |
| `text` | string, *req* | The notification text. |
| `sender` | string | The namespace (§2.2) of the component that sent it. Required when `action` is present. |
| `type` | string: `transient` \| `sticky` | `transient` (the default) goes away by itself; `sticky` stays until cleared. |
| `style` | string: `info` \| `warning` \| `error` | The presentation class; `info` is the default. |
| `action` | string | The interaction event to emit when the user taps the notification. |
| `duration_ms` | number, ms | How long a transient notification shows; the backend's default when omitted. |

The render backend owns the presentation: position, grouping, sound,
whether it keeps a list, and how many it shows at once. A backend
**MAY** ignore notifications. When the user taps a notification that
carries `action`, the backend **MAY** emit an interaction event with
namespace `sender`, event `action` and data `{"id": …}`, from the
client that was tapped; its adapter emits it as a `gui.interaction`
Message (§7.2). The notification topics are status topics, not GUI
Messages, so §4.1 does not apply to them: the context need not name
a `skill_id`.

### 5.5 Face cues

A face cue asks a face to show a feeling, make a short move, or look
somewhere. It is for a render backend that draws a face: the
listening, thinking and speaking face of §5.3, or `SYSTEM_face`
(§3.4). Like a notification, a cue does not activate a namespace and
does not replace what a session shows, so an application can make the
face react while its own page is on the screen. Any component **MAY**
emit the topic below. A GUI service **SHOULD** deliver it to every
adapter as a status event, with `event_name` set to the topic and
`data` unchanged (§5.3). A face cue is per-session: a render backend
**MAY** deliver it only to the clients of its `session_id`.

| Topic | `data` | Meaning |
|-------|--------|---------|
| `ovos.face.cue` | the fields below | Show an expression, make a gesture, or look in a direction. |

| Field | Type | Meaning |
|-------|------|---------|
| `expression` | string, or array of strings | The expression to hold, from the vocabulary below. An array lists the producer's own alternatives in order of preference; the backend shows the first it can draw. |
| `gesture` | string | A move made once, from the vocabulary below. |
| `side` | string: `left` \| `right` | Which eye, for `wink`. `left` is the default. |
| `gaze` | string: `centre` \| `left` \| `right` \| `up` \| `down` \| `up_left` \| `up_right` \| `down_left` \| `down_right` | Where the eyes look. Directions are the face's own: `left` is the viewer's left. |
| `duration_ms` | number, ms | How long `expression` and `gaze` hold before the face returns to `neutral` and `centre`. When omitted they hold until the next cue changes them. |

A cue carries at least one of `expression`, `gesture` and `gaze`.
Fields it omits leave that part of the face as it is. An expression
of `neutral` and a gaze of `centre` end a held cue.

#### Expressions

An expression is a feeling the face holds. Each name has a fallback:
a backend that shows face cues and cannot draw an expression **MUST**
show its fallback, and that one's fallback in turn, down to
`neutral`. A face with few expressions still reacts in the right
direction, and a producer can use the whole vocabulary without
knowing which backend draws it.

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
counts as one it cannot draw. A backend **MUST NOT** fail on an
unknown name.

#### Gestures

A gesture is a move made once; the face then returns to the
expression and gaze it held. A gesture has a fallback like an
expression; a gesture with no fallback is skipped.

| Gesture | Meaning | Fallback |
|---------|---------|----------|
| `blink` | Both eyes close and open. | — |
| `wink` | One eye, named by `side`, closes and opens. | `blink` |
| `roll_eyes` | The eyes roll up and round. | a short `gaze` of `up` |
| `cross_eyed` | The eyes turn in towards each other. | — |

A gaze a backend cannot draw falls back to its horizontal part
(`up_left` to `left`), then to `centre`.

#### Precedence

Speech comes first: while the face speaks, the mouth follows the
mouth-shape signal (§5.3) and an expression shapes the eyes only,
where the backend can separate them. The attention states of §5.3
otherwise combine with a cue as the backend chooses. A backend under
reduced motion **MAY** show a gesture as a still or skip it. A
backend **MAY** ignore face cues; one that draws no face does.

---

## 6. The adapter contract

A **render backend** is an *adapter*: an additive plugin that turns
template intents into a concrete presentation. Adapters are the only
components that render; the GUI service never does.

### 6.1 Discovery

Adapters are discovered through a named **entry-point group**. The GUI
service enumerates every installed adapter in that group at startup and
instantiates each one. The group name and packaging mechanism are
fixed by the platform's plugin-discovery convention and are not
restated normatively here; what this specification fixes is the
behaviour (§6.2–§6.5), not the registration syntax (see §9 for an
informative example).

Adapters are **additive**: installing one adds a render backend
without removing or reconfiguring others. A deployment with **zero**
adapters installed is valid and runs **headless** — the wire protocol
of §4 is still emitted and the GUI service still tracks per-session
state, but dispatch reaches no backend and is a silent no-op. The GUI
service **MUST NOT** fail or refuse to start because no adapter is
installed, and instantiating one adapter **MUST NOT** be able to
prevent others from loading: an adapter that raises during
construction **MUST** be skipped and logged, not allowed to abort
startup.

### 6.2 Construction

An adapter is constructed with its own configuration section and a
handle to the shared Message bus. Construction **MUST** be fast and
non-blocking: adapters are built during GUI-service startup, so a slow
constructor delays the whole subsystem. An adapter that runs a server
or render loop **MUST** start it on a background thread and return
from construction promptly.

### 6.3 Events received

The GUI service delivers events to **every** installed adapter. Each
event is one of:

**Template events** (per-session). Carry `(skill_id, data,
session_id, index, page_count)` where `skill_id` is the producing
namespace, `data` is the namespace's full current session data,
`session_id` is the routing key (§5), `index` is the zero-based
position of the active entry in the namespace's `page_names`, and
`page_count` is the length of `page_names` (§4.2). One template
event is delivered per active template named in a `gui.page.show`,
and per active entry a `gui.page.focus` makes active.

**Session-data updates** (per-session). Carry `(skill_id, data,
session_id)` on every `gui.value.set` after the namespace data is
merged, and on every `gui.value.replace` after it is replaced (§4.2).

**Lifecycle hooks.** Invoked as the namespace stack changes:

| Hook | When | Routing |
|------|------|---------|
| namespace-activated | a namespace moves to the top of a session's stack | per-session (`skill_id`, `session_id`) |
| namespace-deactivated | a namespace leaves the active stack | per-session (`skill_id`, `session_id`) |
| idle (`on_idle(session_id)`) | a session's stack becomes empty (§4.3) | per-session (`session_id`) |
| session-update | a `gui.value.set` was applied | per-session (`skill_id`, `data`, `session_id`) |
| status-event | a status signal occurred (§5.3) | by the topic's scope (§5.3): broadcast, or per-session (`event_name`, `data`, `session_id`) |

§5.3 lists the status events every GUI service delivers.

An adapter **MUST** treat per-session events as addressed to the
clients on the carried `session_id` (§5.1) and **SHOULD** deliver
status events by the scope §5.3 gives each topic. Idle is a
per-session event: a client on another session, whose stack is not
empty, does not return to its resting display.

### 6.4 Multi-modal fan-out

Every installed adapter receives every event. There is no "active
adapter" and no arbitration between adapters: a screen-panel backend,
a browser backend, a character-face backend, and a terminal renderer
installed together all receive the same template event and each
renders it in its own medium. Fan-out is the default behaviour; an application cannot and
need not target a particular adapter.

Because fan-out is unconditional, an adapter **MUST** be isolated from
its peers: a handler or hook **MUST NOT** raise out of the adapter
(§6.6), and an adapter **MUST NOT** mutate shared GUI-service state.
The GUI service wraps every dispatch defensively, but an adapter
**MUST NOT** rely on that wrapping for its own correctness.

### 6.5 Capability and graceful degradation

Adapters are heterogeneous: a two-line character display cannot render
`SYSTEM_video_player`; a face cannot render `SYSTEM_table`; a
terminal cannot render `SYSTEM_map`. Because every adapter receives
every template, each adapter is responsible for handling — or
gracefully declining — every template.

- An adapter **MUST NOT** fail when it receives a template it cannot
  render; it either renders it or degrades (below). Declining is a
  no-op return, never an error.
- An adapter that cannot render a template **SHOULD degrade** to the
  nearest presentation it *can* render, preferring a degraded view
  over showing nothing. RECOMMENDED degradations:

  | Requested | Suggested degradation |
  |-----------|-----------------------|
  | `SYSTEM_video_player` | the title as text |
  | `SYSTEM_media_player` / `SYSTEM_audio_player` | track title + artist as text |
  | `SYSTEM_table` | the rows rendered as a list |
  | `SYSTEM_grid` | the items rendered as a list |
  | `SYSTEM_map` | the `label`, or the coordinates, as text |
  | `SYSTEM_weather` | a one-line text summary |
  | `SYSTEM_html` / `SYSTEM_url` (§3.6) | a text or "content unavailable" placeholder |

- An adapter that supports a template only partially **SHOULD** render
  the keys it understands and ignore the rest, rather than refuse the
  template.

This guidance is degradation behaviour, not a wire negotiation:
nothing in §4 reports an adapter's capabilities back to the producer,
and a producer **MUST NOT** assume any template was actually rendered.

### 6.6 Exception safety and non-blocking

- **Exception-safe.** An adapter **MUST NOT** let an exception escape
  a handler or a hook. It catches and logs internally. An escaping
  exception must never reach the GUI service's dispatch or affect
  another adapter (§6.4).
- **Non-blocking.** Handlers and hooks are invoked on the GUI
  service's dispatch path. An adapter **MUST NOT** perform blocking
  work (network round-trips, disk I/O, sleeps, waiting on a client) on
  that path; it offloads such work to its own background thread or
  queue and returns promptly.
- **No shared-state mutation.** An adapter keeps only its own
  per-`session_id` / per-namespace state and **MUST** release that
  state on namespace-deactivated. It **MUST NOT** mutate GUI-service
  state, and **SHOULD NOT** cache the `data` map across events — it
  re-reads current state from the GUI service's read-only query
  surface (§6.7), where the service offers one, when it needs state
  later.

### 6.7 State query (recovery)

The GUI service **MAY** expose a read-only query surface for an
adapter that must reconstruct current state — for example a client
that connects after a template was already shown. Such queries return
**copies** of current per-session namespace state, and of the kept
ambient data (§6.9.1), and **MUST NOT** mutate it. An adapter using
them **MUST** tolerate a `None`/empty result, since the queried
namespace may have been removed between query and use. An adapter
that rebuilds a late client's state (a snapshot) includes the kept
ambient data with the namespace stack. The exact query surface is
backend-facing and non-normative.

### 6.8 Connection status

An adapter **SHOULD** report whether it currently has at least one
connected client. The GUI service aggregates these reports to answer a
connectivity query: the subsystem reports "a display is connected" if
**any** installed adapter reports a connected client. An adapter that
does not implement the report is treated as having no connected
client. A producer **MAY** consult this aggregate to decide whether to
bother composing a display, but **MUST NOT** condition correctness on
it (§2.3).

### 6.9 Idle / resting display ownership

The resting display — what is shown when no application is actively
presenting (a clock, wallpaper, now-playing summary, an avatar, or
nothing at all) — is owned **entirely by the render backend**. It is a
property of the surface, not of any application.

- An application **MUST NOT** provide, register, or render a resting /
  home screen, and **MUST NOT** assume one exists. No template
  requests the resting state (§3.4): a session returns to it when its
  stack empties (§4.3), and no caller dictates what it looks like.
- A render backend **MAY** present any resting display it chooses, or
  none. Two backends driven by the same subsystem **MAY** show entirely
  different idle surfaces.
- The resting display is per session. A backend shows it to the
  clients of a session when that session's stack empties (the idle
  hook, §6.3), and only to them. Idle is never device-wide.
- There is no subsystem-level "home screen" concept, no home-screen
  registry, and no home-screen application type. A backend that wants a
  configurable or app-like resting surface implements that **privately**,
  behind its own boundary; it is never exposed as an application contract.

This keeps applications free of display ownership: they declare intents
(§2), and the surface decides how to rest.

### 6.9.1 Ambient data

A resting display commonly shows the time, the weather, and a count
of pending notifications. The time needs no producer: a backend reads
the device clock, as for `SYSTEM_clock` (§3.4). Weather and the
notification count do. So that every adapter draws the same resting
state from the same data, and no application owns it, the GUI service
**SHOULD** keep the most recent Message on each topic below and
deliver it to every adapter as a status event (§5.3) when it arrives.

| Topic | `data` | Meaning |
|-------|--------|---------|
| `gui.ambient.weather` | the `SYSTEM_weather` keys (§3.4) | Current conditions for the device's location. |
| `gui.ambient.notifications` | `count` (number, *req*) | The number of pending notifications; `0` means none. |

The ambient topics belong to no namespace, so §4.1 does not apply to
them: the context need not name a `skill_id`, and the GUI service
delivers the `data` as the status event's payload unchanged. Ambient
data has no expiry. A
backend keeps the last value on each topic for the life of its
process and replaces it only with a later Message on the same topic.
A backend ignores an ambient payload that lacks a required key, as it
ignores an unknown status event (§5.3), and emits an observable
diagnostic.

Any component that holds the data **MAY** emit these topics — a
weather application on its own schedule, a notification service when
its count changes. Ambient data is not a template and not a namespace:
it activates nothing, never enters a namespace stack (§4.3), and gives
its producer no part in what the resting display looks like (§6.9). A
backend **MAY** show it or ignore it. An adapter that needs the kept
values later reads them from the state query surface (§6.7).

---

## 7. Interaction (render backend → application)

The subsystem is output-primary; the input path is deliberately
narrow. A render backend emits an event back to the originating
application only as a **shortcut** for a path the spoken interaction
already covers (§2.3).

### 7.1 Media transport

`SYSTEM_audio_player`, `SYSTEM_video_player`, and `SYSTEM_media_player`
are visual surfaces over a stream owned by the media subsystem. A
render backend's transport controls (play / pause / next / seek) act
on the **media subsystem**, not on the producing application; the
template's session data is a reflection of media state, not a command
channel. The media-control wire surface is owned by the media
subsystem and is out of scope here.

### 7.2 Interaction events

A render backend **MAY** emit an interaction event: the interactive
companions' reply events (§3.4), or any other event a namespace
expects from its display. The adapter **MUST** emit each one as one
Message of type `gui.interaction` on the Message bus, with the bus
handle it is constructed with (§6.2):

| Field | Type | Meaning |
|-------|------|---------|
| `namespace` | string | The namespace the event answers (§2.2). |
| `event` | string | The event name, e.g. a reply event of §3.4. |
| `data` | object | The event's payload. |

The context carries the `session_id` of the client the event came
from (§5.1). The Message is not a producer Message (§4.2), so §4.1
does not apply to it and its context names no `skill_id`. A client
with no Message-bus access of its own, such
as a web client, reaches the bus through its adapter: it sends the
event over the adapter's own transport, and the adapter emits it.

```json
{
  "type": "gui.interaction",
  "data": {
    "namespace": "weather.example",
    "event": "confirm",
    "data": { "answer": true }
  },
  "context": { "session": { "session_id": "kitchen" } }
}
```

An application subscribes to `gui.interaction`, keeps the Messages
whose `namespace` is its own, and attributes the answer to the session
it asked in. The application **MUST** treat the event as a
*shortcut*: it handles the spoken response independently and **MUST
NOT** block waiting for the GUI event (§2.3).

An application trusts `namespace` as delivered: any client can emit
any event into any namespace. Verifying who emitted it is the same
layer-2 trust-boundary concern as the producing namespace (§4.1).

---

## 8. Conformance

### 8.1 A conforming producer (application-side interface) MUST

- name only templates from the closed vocabulary (§3); never invent
  template names;
- provide, register or render no resting or home screen (§6.9);
- send every `SYSTEM_table` row with the length of `columns`, and no
  `condition_code` outside the list in §3.4;
- emit `gui.page.show` with a `SYSTEM_*` template as the first
  `page_names` entry (§4.2);
- emit every GUI Message with its own identifier as the context's
  `skill_id` (§4.1);
- deliver image content as an `http(s)` URL or a `data:image/*` URI,
  never a bare filesystem path (§3.5);
- not send `SYSTEM_media_player` unless it is the media subsystem
  (§3.4, §7.1);
- carry the `session_id` of the interaction in the Message context so
  routing (§5) works;
- omit optional keys it never set, and send an explicit `null` only
  to remove a key it set earlier (§3.3, §4.2);
- function with no display attached and never block on a GUI event
  (§2.3).

### 8.2 A conforming producer SHOULD

- prefer a semantic template over the `SYSTEM_html` / `SYSTEM_url`
  escape hatches (§3.6);
- batch related session-data changes into a single `gui.value.set`
  rather than one Message per key;
- when it moves to another template, replace its session data with
  `gui.value.replace` rather than clear its namespace first (§4.2);
- clear its namespace (`gui.clear.namespace`) when done displaying
  (§4.2).

### 8.3 A conforming GUI service MUST

- recognise a template intent by the `SYSTEM_` prefix and dispatch
  only `SYSTEM_*` page names as templates (§3.2, §4.2);
- ignore, with an observable diagnostic, a GUI Message whose context
  names no `skill_id` (§4.1);
- dispatch `SYSTEM_media_player` whichever namespace sends it (§3.4);
- remove a session-data key whose `gui.value.set` value is `null`
  rather than store the `null` (§3.3, §4.2);
- on `gui.value.replace`, replace the namespace's session data in one
  step, leave the stack unchanged, and deliver one session update
  (§4.2);
- route by `session_id` alone, defaulting an absent/empty session to
  `"default"` (§5.1), and maintain an independent namespace stack per
  `session_id` (§4.3);
- log a diagnostic for a `SYSTEM_` name outside the catalogue, and
  still dispatch the namespace's active entry (§3.2);
- deliver every template event, session-data update, and lifecycle
  hook to **every** installed adapter (§6.3, §6.4);
- invoke the idle hook with the `session_id` of the session whose
  stack became empty, and only then (§4.3, §6.3);
- deliver every topic in §5.3's status-event table to every adapter
  as a status event, with `data` unchanged (§5.3);
- deliver every template event with the active entry's `index` and
  the namespace's `page_count` (§6.3); on a valid `gui.page.focus`,
  change that namespace's active entry in that session, dispatch the
  new entry, with its new `index`, to every adapter, and restart the
  namespace's removal timer (§4.2);
- start and operate with zero adapters installed (headless no-op) and
  skip-and-log any adapter that fails to construct, without aborting
  startup (§6.1);
- run no client transport and perform no rendering of its own (§2.1).

### 8.3a A conforming GUI service SHOULD

- emit an observable diagnostic when a namespace it does not know as
  the media subsystem's sends `SYSTEM_media_player` (§3.4);
- keep the most recent Message on each ambient topic and deliver it
  to every adapter as a status event (§6.9.1);
- deliver `ovos.notification.set` and `ovos.notification.clear` to
  every adapter as status events (§5.4);
- deliver `ovos.face.cue` to every adapter as a status event (§5.5).

### 8.4 A conforming adapter MUST

- be discoverable via the adapter entry-point group (§6.1);
- construct quickly and non-blocking, starting any server/render loop
  on a background thread (§6.2);
- never let an exception escape a handler or hook (§6.6);
- never block the dispatch path and never mutate GUI-service state
  (§6.6);
- treat the session-data map delivered with an event as the namespace's
  authoritative current state (§3.3), not rely on the GUI service's
  defensive wrapping (§6.4), and tolerate a `None`/empty result from
  the query surface (§6.7);
- treat per-session events as addressed to the clients on the carried
  `session_id`, with `"default"` not a wildcard (§5.1);
- never fail on a template it cannot render — render or decline as a
  no-op (§6.5);
- send `gui.page.focus` for a namespace only after it has received
  that namespace's `index` and `page_count` (§4.2, §6.3);
- never fail on a status event it does not recognise (§5.3);
- release per-namespace state on namespace-deactivated (§6.6);
- emit each interaction event as one `gui.interaction` Message with
  `namespace`, `event` and `data`, and the originating `session_id`
  in the context; a companion's reply uses the `event` name and
  payload §3.4 defines for it (§7.2);
- refuse a bare filesystem path, or a `data:` URI whose media type is
  not `image/*`, in an image-bearing key (§3.3), and report it
  (§3.5).

### 8.5 A conforming adapter SHOULD

- degrade an unrenderable template to the nearest renderable
  presentation rather than show nothing (§6.5);
- broadcast device-wide status events to all clients regardless of
  `session_id` (§5.3), and deliver idle only to the clients of its
  session (§6.9);
- report connection status so the connectivity aggregate is accurate
  (§6.8);
- re-read state from the GUI service's query surface, where the
  service offers one, rather than cache the `data` map (§6.6, §6.7);
- style a weather condition from `condition_code` when it is present
  (§3.4);
- where it draws a face, show a face cue's expression, gesture and
  gaze, and the fallback of each it cannot draw (§5.5).

### 8.6 Non-goals

The following are explicitly outside this specification and **MUST
NOT** be inferred from it: the rendering of any template; the
transport, framing, authentication, or encryption between a render
backend and its clients; capability negotiation as a wire handshake;
session lifecycle (OVOS-SESSION-2); media acquisition and the
media-control wire surface; and the internal API, method names, and
language bindings of any application-side GUI helper.

---

## 9. Informative example (non-normative)

The following sketches one application-side helper and one minimal
adapter. Names and language are illustrative; nothing here is
normative.

A producer showing a weather card:

```python
gui["current_temp"] = 22          # emits gui.value.set {current_temp}
gui.show_weather(                 # sets keys, then emits gui.page.show
    current_temp=22, min_temp=14, max_temp=24,
    condition="Sunny", location="Lisbon",
)                                 # page_names=["SYSTEM_weather"]
# ... later
gui.release()                     # emits gui.clear.namespace
```

A minimal terminal adapter that renders two templates and degrades the
rest by ignoring them:

```python
class TerminalAdapter(AbstractGUIAdapter):
    def handle_show_text(self, skill_id, data, session_id="default"):
        print(f"[{skill_id}@{session_id}] "
              f"{data.get('title', '')}: {data.get('text', '')}")

    def handle_show_weather(self, skill_id, data, session_id="default"):
        # degrade the weather card to one line of text
        print(f"[{skill_id}@{session_id}] "
              f"{data.get('location', '')}: "
              f"{data['current_temp']}° {data['condition']}")

    def on_status_event(self, event_name, data, session_id="default"):
        print(f"[status] {event_name}")   # broadcast; ignore session_id

    def any_client_connected(self) -> bool:
        return True
```

Registration via the adapter entry-point group (illustrative):

```toml
[project.entry-points."opm.gui_adapter"]
"my-terminal" = "my_package:TerminalAdapter"
```

---

## See also

- **OVOS-MSG-1** — the Message envelope and the `forward` / `reply` /
  `response` derivations that carry `context.session`.
- **OVOS-SESSION-1** — the `session` carrier, `session_id`, and the
  reserved `"default"` value used as the routing key (§5).
- **OVOS-SESSION-2** — session lifecycle and the client-authority
  rule a remote display relies on.
- **OVOS-INTENT-3** — the `skill_id` an application uses as its
  namespace (§2.2).
- **OVOS-INTENT-4** — `context.skill_id` as the attribution key a GUI
  Message carries its namespace in (§4.1).
