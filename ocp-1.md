# Common Playback: the Virtual Media Player

**Spec ID:** OVOS-OCP-1 · **Version:** 2 · **Status:** Draft

This specification defines the **Virtual Media Player** — a single
logical media player, scoped to a session, that every media voice command
targets. It is the contract by which an orchestrator turns "play jazz",
"pause", "next", "louder", and "stop the music" into observable playback
state, and by which that state is mirrored to and from the host operating
system over open standards (MPRIS).

OCP stands for **Common Playback**: *common* because one player
arbitrates all media for a session regardless of which application,
provider, or output device ultimately serves a track — the same way the
intent stack gives one utterance one handler.

Dependencies: OVOS-MSG-1 (envelope and the `context.session` carrier),
OVOS-SESSION-1 (session field registry), OVOS-SESSION-2 (session
assignment and mutation boundaries), OVOS-PIPELINE-1 (a pipeline plugin
conformant to OVOS-PIPELINE-1 that classifies playback and control
utterances and dispatches into this surface), OVOS-STOP-1 (global stop
cascade, of which media stop is one subscriber).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY**
are used as in RFC 2119.

---

## 1. Scope

This specification defines: the Virtual Media Player abstraction and its
session scoping; the player and media **state model**; the **bus surface**
that requests playback and transport control and that reports state; the
distinction between **playback requests** (start something) and **control
requests** (act on what is already playing); and the **MPRIS bridge** by
which the virtual player is exported to the host OS and by which
externally-initiated, standards-compliant players become controllable by
voice.

It does **not** define: how candidate media is discovered or ranked (a
provider concern), how a URI is turned into bytes on a speaker (a backend
concern), stream-extraction formats, the GUI rendering of now-playing, the
NLU that classifies an utterance as media (OVOS-PIPELINE-1), or the
on-disk/programming-language shape of any implementation. These are
implementer concerns; this spec fixes only the **observable contract**.

---

## 2. The Virtual Media Player

A conformant orchestrator **MUST** present, per session, exactly one
**Virtual Media Player**: a single addressable target that owns the
session's *now-playing* track, its *playback queue*, and its *transport
state*. "Virtual" because it is not a device and not an application — it is
an arbitration point. Behind it, any number of playback backends, remote
devices, or external OS players may do the actual work; in front of it, all
voice commands and all status consumers see one coherent player.

This mirrors the rest of the platform: as the intent stack gives one
utterance one winning handler (OVOS-PIPELINE-1), the media stack gives one
session one player. A request never names a backend by necessity; it names
*the player*, and the player routes.

Two request classes target the player and **MUST** be distinguished:

- **Playback requests** — "play X", "open X". The player acquires media
  (via the pipeline and providers) and begins playback. §4.2.
- **Control requests** — "pause", "resume", "next", "previous", "stop",
  "shuffle", seek, repeat. The player acts on its existing now-playing /
  queue without acquiring new media. §4.3.

A control request **MUST NOT** require the player to have been started by
the voice OS: if the player is bridged to an external OS source (§6), control
requests act on that source.

---

## 3. State model

The player exposes five orthogonal state axes: `PlayerState` (§3.1),
`MediaState` (§3.2), loop/shuffle (§3.3), track state (§3.4), and
`PlaybackType` (§3.5). Each axis has a fixed enumeration; an
implementation **MUST NOT** report a value outside its axis, and
**SHOULD** treat unknown received values as the axis's neutral member.

### 3.1 Player state

| `PlayerState` | Code | Meaning |
|---|---|---|
| `STOPPED` | `0` | No active playback. |
| `PLAYING` | `1` | A track is advancing. |
| `PAUSED` | `2` | A track is loaded and held at a position. |

Every axis member has a stable numeric **code**; the code, not the
symbolic name, is what travels on the wire (§4.4).

### 3.2 Media state

`MediaState` describes the *loaded media*, independent of whether it is
advancing: at minimum `NO_MEDIA`, `LOADING`, `LOADED`, `BUFFERING`,
`END_OF_MEDIA`, `INVALID_MEDIA`. It is advisory for consumers (e.g. a GUI
spinner) and **MUST NOT** be conflated with `PlayerState`.

### 3.3 Loop / shuffle

The player **MUST** track a loop mode (at minimum `NONE`, `REPEAT`,
`REPEAT_TRACK`) and a boolean shuffle mode. Both are control-request
targets (§4.3).

The player is the **single writer** of its own state. It emits a state
event when state changes (§4.4); it **MUST NOT** derive its authoritative
state by subscribing to its own emitted events.

### 3.4 Track state

Track state reports where the now-playing track is in its per-backend
lifecycle. It is reported on `ovos.common_play.track.state` (§4.4) and
recorded on a media entry's `status` field (§4.5) once numeric codes are
assigned (§4.4, Open items).

| `TrackState` member | Meaning |
|---|---|
| `disambiguation` | A result exists (§4.2.1's `disambiguation` set) but is not queued to any backend. |
| `queued` | The track is waiting for a backend to start it. Qualified by backend kind (§3.5): skill-internal, audio, video, web view, external OS player. |
| `playing` | A backend has confirmed playback. Qualified by backend kind (§3.5). A `playing`-family value implies `PlayerState.PLAYING` (§3.1). |

Pausing is a `PlayerState` (§3.1) / `MediaState` (§3.2) concern and
**MUST NOT** be represented as a track-state value.

The lifecycle implied by this axis is `disambiguation` → `queued` →
`playing`. Transitions not listed here are not defined by this version
of the spec; an implementation **MUST NOT** treat them as valid.

### 3.5 Playback type

`PlaybackType` names the backend kind a media entry targets or a
queued/playing track state is qualified by (§3.4, §4.5 `playback`
field):

| `PlaybackType` member | Meaning |
|---|---|
| `skill-internal` | The originating skill renders the media itself (no shared backend). |
| `audio` | An audio backend (OVOS-AUDIO-1-adjacent playback service). |
| `video` | A video-capable backend / display surface. |
| `web view` | An embedded web view renders the media. |
| `external OS player` | An MPRIS-bridged external player (§6) is the target. |

---

## 4. Bus surface

All player traffic is namespaced under **`ovos.common_play.`** and carried
in the OVOS-MSG-1 envelope. Every message **MUST** carry `context.session`
(OVOS-SESSION-1); the player it addresses is the one owning that
`session_id` (§5).

### 4.1 Namespace reservation

The `ovos.common_play.` prefix is **reserved** for the Virtual Media
Player. Components other than the player and its pipeline **MUST NOT**
emit playback-mutating messages under this prefix; they observe state
(§4.4) and issue requests (§4.2, §4.3). Components other than the player
and its pipeline **MAY** emit non-mutating advisory messages under the
prefix — control requests into the player (e.g. duck, cork) and advisory
registration hints (e.g. the §4.3.1 announce) — since the reservation
binds authorship of playback state, which remains the player's alone.

### 4.2 Playback requests

| Message | Meaning |
|---|---|
| `ovos.common_play.play` | Begin playback of a resolved result / queue. Payload in §4.2.1. |
| `ovos.common_play.search` | Acquire candidate media for a phrase (the pipeline's discovery step). Bracketed by the two Messages below. |
| `ovos.common_play.search.start` | The component orchestrating the search **MUST** emit this before querying providers. |
| `ovos.common_play.search.end` | The component orchestrating the search **MUST** emit this after result aggregation completes. |

A playback request **MAY** name a preferred output (a backend alias) in the
utterance; absent that, the player selects an output by its configured
preference order. Output selection is informative here and owned by the
implementation.

#### 4.2.1 `ovos.common_play.play` payload

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `media` | media entry (§4.5) | yes | The track to play now. |
| `playlist` | array of media entries | no | The playback queue. When absent, the queue is `[media]`. |
| `disambiguation` | array of media entries | no | The full candidate result set the queue was chosen from, kept for "play something else" style follow-ups. When absent, defaults to the playlist. |
| `repeat` | boolean | no | When `true`, the player enters loop mode `REPEAT` (§3.3). |

When `playlist` is present, `media` **MUST** be a member of it: the
player locates `media`'s position within `playlist` by matching `uri`
(§4.5). `ovos.common_play.next` and `ovos.common_play.previous` (§4.3)
move relative to that located position, not to an externally supplied
index.

The `ovos.common_play.search` payload and the payloads of its
bracketing Messages (`search.start`, `search.end`) are all
implementation-defined in this version.

#### 4.2.2 `ovos.common_play.seek` payload

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `seekValue` | number (ms) | no | Absolute position within now-playing to move to. Takes precedence when both fields are present. |
| `seconds` | signed number (s) | no | Offset from the current position; negative seeks backward. |

Exactly one of `seekValue`, `seconds` **SHOULD** be present. A relative
`seconds` offset is resolved by the player against its own live
position at the moment the request is handled, atomically with respect
to that position: concurrent seekers cannot interleave a stale read
with a write, because no requester ever reads the position before
computing the offset. A requester that instead computed an absolute
target from a previously read state report (§4.4) would not have that
guarantee — a second request could land between the read and the
write. `seekValue` exists for requesters that own a position UI, such
as a seekbar, and therefore need to address an absolute point rather
than an offset.

### 4.3 Control requests

| Message | Acts on |
|---|---|
| `ovos.common_play.pause` | now-playing → `PAUSED` |
| `ovos.common_play.resume` | now-playing → `PLAYING` |
| `ovos.common_play.stop` | now-playing → `STOPPED` (an OVOS-STOP-1 subscriber, §7) |
| `ovos.common_play.next` | advance the queue |
| `ovos.common_play.previous` | retreat the queue |
| `ovos.common_play.seek` | move the position within now-playing |
| `ovos.common_play.shuffle.set` / `.unset` / `.toggle` | set, clear, or flip the §3.3 shuffle mode |
| `ovos.common_play.repeat.set` / `.unset` / `.toggle` | set, clear, or flip the §3.3 loop mode; `.set` **MAY** carry a `mode` field, `"queue"` (default) or `"track"`, selecting the queue-repeat or repeat-track state of §4.5.2 — an absent `mode` means `"queue"` |
| `ovos.common_play.duck` | now-playing → lower output volume without leaving `PLAYING` |
| `ovos.common_play.unduck` | restore the pre-duck volume; a no-op when not ducked |
| `ovos.common_play.cork` | now-playing → `PAUSED`, remembering that the pause was cork-initiated |
| `ovos.common_play.uncork` | resume playback only when the current pause was cork-initiated |

Control requests are **idempotent with respect to absent media**: issuing
`pause` with nothing playing is a no-op, not an error.

`duck`, `unduck`, `cork`, and `uncork` are the §4.1 advisory control
requests that platform services emit around speech input and output, such
as lowering or pausing playback for the duration of a wake word or a
spoken response. Whether a given service ducks or corks around that
activity is the emitting service's own configuration, not player
behaviour. A pause the user requested directly through `pause` carries no
such memory, and `uncork` **MUST NOT** resume it. Listener and TTS aliases
the player may also expose are not part of this table.

#### 4.3.1 Delegated control of skill-rendered playback

When the now-playing entry's backend kind is skill-internal (§3.5), the
originating skill renders the media and the player does not own the
output. The player remains the single addressee of §4.3 control
requests, and **MUST** forward the verbs it cannot act on itself to the
rendering skill as

`ovos.common_play.{skill_id}.{verb}`, verb ∈ `pause`, `resume`, `next`,
`previous`, `stop`, `seek`

where `{skill_id}` is the identifier the skill registered under.
Skills join the player's roster by emitting a registration announcement
on `ovos.common_play.announce`; its payload is implementation-defined in
this version except for the `can_seek` declaration below.
Delegation messages are emitted by the
player itself, consistent with the §4.1 reservation; a skill subscribes
to its own family and **MUST NOT** emit under it.

The `seek` delegation carries the §4.2.2 payload: `seekValue` and/or
`seconds`.

Seek is the one delegated verb a rendering skill may be unable to
honour. A skill that can reposition its own rendering declares
`can_seek: true` in its registration announcement. Absent that
declaration the player **MUST** treat the skill's rendering as
non-seekable: it does not delegate `seek` to the skill and **MUST NOT**
advertise seekability for that media to OS integrations (§6.1).

### 4.4 State reports

The player **MUST** announce state transitions so that GUIs, satellites,
MPRIS exporters, and the pipeline's per-session tracking stay coherent:

| Message | Carries |
|---|---|
| `ovos.common_play.player.state` | the §3.1 value |
| `ovos.common_play.media.state` | the §3.2 value |
| `ovos.common_play.track.state` | now-playing track transitions |

All three share one payload shape:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `state` | number | yes | The numeric code of the new state on the topic's axis (§3.1 `PlayerState`, §3.2 `MediaState`, or the track axis below). |

Numeric codes are assigned only for `PlayerState` (0/1/2);
`MediaState` and track-state values remain symbolic pending future
assignment (§4.6 Open items).

`ovos.common_play.track.state` reports the §3.4 `TrackState` value.

The state reports are the contract for transitions: a consumer that needs to
follow the player tracks them, and **MUST NOT** poll in their place.

#### 4.4.1 Status query

A consumer that joins late, or that needs a one-shot picture (a UI opening,
an external controller registering the player), **MAY** ask for the current
snapshot with `ovos.common_play.status` (empty payload). Reading state
mutates nothing, so the query is not subject to the session gate that
control requests are (§5); the player answers on
`ovos.common_play.status.response`, as a reply to the query, with one flat
object mirroring the report axes plus a summary of now-playing:

| Field | Type | Meaning |
|-------|------|---------|
| `player_state` | number | §3.1 value |
| `media_state` | number | §3.2 value |
| `loop_state` | number | §3.3 loop value |
| `shuffle` | boolean | §3.3 shuffle flag |
| `playback_type` | number | §3.5 value of now-playing; meaningful only while media is loaded |
| `media_type` | number | media classification of now-playing (§4.5 `media_type`); meaningful only while media is loaded |
| `playlist_position` | number | zero-based index of now-playing in the queue |
| `playlist_size` | number | queue length |
| `title`, `artist`, `image` | string | now-playing summary; empty strings when nothing is loaded |
| `next_track` | media entry (§4.5) or null | the entry the player would select next under its current queue, loop, and merge state, bounded to one entry; null when the player cannot know which entry is next |
| `next_track_hint` | string or null | `"shuffle"` or `"external"` when `next_track` is null for those reasons; null otherwise |

A consumer needs a bounded preview of what plays next, not the full queue;
`next_track` gives it that without exposing `playlist_position` internals.
`next_track` is null when shuffle draws its pick at play time rather than
in advance, or when playback is delegated to a skill renderer (§4.3.1) whose
queue the player does not own; `next_track_hint` names which of those two
reasons applies.

Every field is present in every answer, so a consumer can rely on the shape
rather than on key presence; with nothing loaded, `media_state` reports
`NO_MEDIA` and a consumer **MUST NOT** interpret `playback_type` or
`media_type`. The numeric-code caveat of §4.6 applies to `media_state`
here as it does in the reports. An answer with `STOPPED` means an idle
player; no answer within the consumer's timeout means no player is
listening on the bus.

#### 4.4.2 Candidate and favourites queries

Two further read-only queries expose state the player already holds; like
the status query they mutate nothing and sit outside the session gate,
and each is answered as a reply to the query message.

`ovos.common_play.disambiguation` (empty payload) returns the full
candidate set the current queue was chosen from — the `disambiguation`
list of the last playback request (§4.2.1) — as
`{"entries": [media entry, …]}`. The player re-sorts the answer by
descending `match_confidence` regardless of the order the request
carried; entries without a confidence sort after scored ones, and the
relative order of equal-confidence entries is unspecified. An empty list
means the player has no candidates to offer, whether because no request
has been made or because the last request carried none — the query does
not distinguish the two. A consumer that wants a different candidate
simply issues a normal §4.2.1 playback request with that entry; no
switching verb exists.

`ovos.common_play.like` and `ovos.common_play.unlike` are control requests
(§4.3) carrying `{"uri": string}`; a player **MUST** add the named entry to,
or remove it from, the reserved "liked songs" collection (§4.4.3). When
`uri` is absent, the request acts on now-playing. Both are scoped by the
session gate (§5) like the other control requests.

`ovos.common_play.likes` (empty payload) returns the entries the user has
marked with `ovos.common_play.like`, as `{"entries": [media entry, …]}`.
Entries in both answers use the §4.5 media-entry shape.

#### 4.4.3 Named stored collections

A player **MAY** maintain named stored collections of media entries
beyond the single reserved "liked songs" collection of §4.4.2 —
user-curated groupings (e.g. a playlist a user builds by name) as well
as collections the player derives itself (e.g. an ordering over play
history). "Liked songs" **MUST** remain a reserved collection name,
answered exclusively by `ovos.common_play.likes` (§4.4.2) with its
existing payload shape; it is not additionally exposed through the
query below, which answers that name with an empty `entries` list.

`ovos.common_play.collection` reads a stored collection by name, as
`{"name": string}`, and is answered as a reply to the query message on
`ovos.common_play.collection.response` with
`{"name": string, "entries": [media entry, …]}`, `name` echoing the
request so a consumer with several in-flight queries can match a
response to its request. `entries` is always a flat list; entries use
the §4.5 media-entry shape, and a member of the list **MAY** itself be
a §4.5.1 playlist entry, which is how nesting within a stored
collection is expressed — the response as a whole is never itself a
single playlist-shaped entry in place of the list. An unknown name
**MUST** answer with an empty `entries` list, not an error: the query
does not distinguish an empty collection from a name the player does
not recognize. Like the §4.4.1 status query and the §4.4.2 queries,
this query mutates nothing and sits outside the session gate (§5).

The response shape does not distinguish a curated collection from one
the player derives read-only (e.g. a play-history ordering). A
consumer tells them apart by name, or by the `writable` field of the
§4.4.4 list, never by inspecting this answer.

Three collection names have a fixed meaning. A player that offers one
of these collections **MUST** offer it under this name:

| Name | Collection |
|---|---|
| `liked songs` | The entries marked with `ovos.common_play.like` (§4.4.2). |
| `recently played` | The play history, latest play first. |
| `most played` | The play history, highest play count first. |

These names are wire identifiers, not display text. They are the same
in every language. A component that shows or speaks one translates it,
and a component that hears a translated name sends the identifier. The
last two are derived collections, and a player is not required to
offer them.

A player **MAY** also answer this query for other names of a derived
collection. The §4.4.4 change requests treat each such name as reserved,
and the §4.4.4 list does not show it. A client **MUST NOT** depend on
one.

Two names are the same name when their normalized forms are equal. To
normalize a name, apply these steps in this order:

1. Unicode NFKC normalization.
2. Full Unicode case folding, with no language-specific mapping.
3. Removal of leading and trailing whitespace, and collapse of each
   inner run of whitespace to one space. Whitespace is each character
   with the Unicode `White_Space` property.

A player **MUST** compare names this way in this query and in every
§4.4.4 request.

#### 4.4.4 Changing and listing named collections

A player that keeps user-curated collections (§4.4.3) **MAY** accept
requests that change them. A player that accepts one of the four change
requests **MUST** accept all four, and **MUST** answer the list query:

| Message | Payload | Effect |
|---|---|---|
| `ovos.common_play.collection.add` | `name`, optional `entries` | Append `entries`, an array of media entries (§4.5), in order. When `entries` is absent, append now-playing. Create the collection when no collection has the name. |
| `ovos.common_play.collection.remove` | `name`, optional `uri` | Remove every top-level member with that `uri`. When `uri` is absent, use the `uri` that now-playing was requested with. |
| `ovos.common_play.collection.save` | `name`, optional `replace` (boolean, default `false`) | Store the playback queue as the collection. |
| `ovos.common_play.collection.delete` | `name` | Delete the collection. |
| `ovos.common_play.collection.list` | empty | List the collections. Changes nothing. |

**Scope.** A change request changes stored data. It is neither a playback
request nor a control request (§2). It **MUST NOT** change now-playing,
the queue, or the transport state, so the §4.1 reservation does not
restrict who emits it. The four change requests are scoped by
the session gate (§5) like the §4.3 control requests: a player that the
request's session does not select **MUST NOT** act on it and **MUST NOT**
answer it. The list query sits outside the gate, like the §4.4.3 query.
Which sessions share one store of collections is implementation-defined.
A change request, the list query and the §4.4.3 query **MUST** all use
the store of the session that the message carries.

**Existence.** A user-curated collection exists while it holds at least
one entry. Removal of the last entry deletes the collection.

**Entries.** The `uri` that a player stores **MUST** be the `uri` that
the entry was requested with, never a stream address that the player
resolved from it, because a resolved address can expire. For `add`, the
player **MUST** skip an entry whose `uri` equals the `uri` of a
top-level member, or of an earlier entry in the same request. An entry
with no `uri` is never a repeat.

The player **MUST** store each other §4.5 field that the entry carried,
and return it unchanged in the §4.4.3 answer. Two fields are exceptions,
and the player does not store them: `status`, which is reserved, and
`match_confidence`, which belongs to one search. The player **MAY** drop
a field that §4.5 does not define. The rules for the stored `uri` and the
stored fields also apply to each entry inside a playlist entry. The rule
for repeats does not.

**Nesting.** A playlist entry (§4.5.1) that arrives as one entry, in an
`add` or in the request that put it in the queue, is one top-level
member of the collection. The player **MUST** store it with its
`playlist` nested, whatever the internal organization of its queue
(§4.5.2). The flattening of §4.5.1 does not apply to a stored entry.

**Saving the queue.** `save` keeps repeated entries, and it stores the
queue in its unshuffled order. It does not store the loop mode, the
shuffle mode, or the candidates of the last playback request (§4.2.1
`disambiguation`), even when the player also draws upcoming tracks from
those candidates. When the name is in use, the request fails unless
`replace` is `true`.

**Atomicity.** A change request takes effect completely or not at all. A
player **MUST NOT** truncate a request to make it fit a size limit. It
**MUST** answer `ok: true` only after the change is stored. A change is
stored when it survives a restart of the player.

The player **MUST** answer each change request exactly once, on the
request topic suffixed with `.response` (OVOS-MSG-1 §5.3):

| Field | Type | Present | Meaning |
|-------|------|---------|---------|
| `name` | string | always | The `name` of the request, unchanged. An empty string when the request carried no string. |
| `ok` | boolean | always | `true` when the state that the request asks for holds. |
| `size` | number | on success | The number of top-level members after the request. `0` when no collection has the name. |
| `created` | boolean | on success of `add` and `save` | `true` when no collection had the name before the request. |
| `added` | number | on success of `add` | How many entries were appended. `0` when every entry was a repeat. |
| `removed` | number | on success of `remove` and `delete` | How many top-level members were removed. |
| `error` | string | on failure | One code from the table below. |
| `reason` | string | on failure | A sentence for the log. A consumer **MUST NOT** speak or parse it. |

To remove a `uri` that no member has, or to delete an unknown name, is
not an error. Unless a code below applies, the answer carries `ok: true`
and `removed: 0`.

A failed request **MUST** leave every collection unchanged, and its
`error` **MUST** be one of these codes. When more than one code
applies, the player answers with any one of them.

| `error` | Meaning |
|---|---|
| `invalid_name` | `name` is absent, is not a string, is empty after normalization (§4.4.3), or is longer than the player accepts. A player **MUST** accept a normalized name of up to 64 Unicode code points. |
| `reserved` | The name belongs to a collection that these requests cannot change: a fixed name of §4.4.3, whether or not the player offers it, or another name that the player reserves. |
| `invalid_entry` | The request names an entry that the player cannot use. The cases are below this table. |
| `no_media` | The request needs now-playing or the queue, and the player has none. |
| `exists` | `save` without `replace: true` names a collection that exists. |
| `full` | The result exceeds the player's limit for one collection. |
| `disabled` | Configuration turns stored collections off. |
| `internal` | The player could not store the change, through no fault of the requester. |

The code `invalid_entry` covers these cases:

- `entries` is present and is not a non-empty array of valid media
  entries (§4.5).
- The `uri` of a `remove` is present and is not a non-empty string. The
  player **MUST NOT** read such a value as an absent `uri`.
- An entry cannot be played again from its stored form, such as the
  track of an external OS player (§3.5).
- An entry is nested deeper than the player accepts (§4.5.1).

`ovos.common_play.collection.list` is answered on
`ovos.common_play.collection.list.response` with
`{"collections": [{"name": string, "size": number, "writable": boolean}, …]}`.
The list **MUST** hold each user-curated collection that exists, and each
derived collection that the player offers, also when it is empty. It
holds nothing else, and "liked songs" **MUST NOT** appear in it. The
order of the list is unspecified. In each item:

- `name` is the fixed name of §4.4.3 for a collection that has one, and
  the player's own name for another derived collection. For a
  user-curated collection it is the name as it was written when the
  collection was created. A later request that writes the name in
  another form does not change it.
- `size` is the number of entries that the §4.4.3 query returns.
- `writable` is `true` when a change request from the session of the
  query can act on the collection, and `false` in every other case.

While configuration turns stored collections off, the code `disabled`
applies to every change request. As an exception to the rule above, the
list then holds no user-curated collection, and the §4.4.3 query answers
the name of one with an empty `entries` list. The player answers for its
derived collections as usual.

A missing answer to a change request does not tell whether the change was
made. Either no player accepts the request for that session, or the
player is busy and makes the change later. A consumer that needs to know
reads the collection (§4.4.3).

This specification defines no request that renames a collection, reorders
its members, or removes an entry from inside a playlist entry.

### 4.5 The media entry

Playback requests and state consumers exchange tracks as **media
entry** objects:

| Field | Type | Required | Meaning |
|-------|------|----------|---------|
| `uri` | string | yes\* | Where the media lives; scheme selects the backend/extractor. \*Not required when `playlist` (below) is present and non-empty (§4.5.1). |
| `playlist` | array of media entries | no | Marks this entry as a playlist rather than a playable track; see §4.5.1. |
| `title` | string | no | Display title. |
| `artist` | string | no | Display artist. |
| `image` | string | no | Artwork, delivered per the GUI image rules (OVOS-GUI-1 §3.5). |
| `playback` | number | no | Requested playback kind on the `PlaybackType` axis (§3.5). |
| `status` | *reserved* | no | The entry's current track-state value (§3.4, §4.4). Reserved in this version pending the track-state numeric assignment (§4.6 Open items): producers **SHOULD** omit this field, and consumers **MUST** ignore any value present until numeric `TrackState` codes are assigned. |
| `media_type` | number | no | Content classification (music, radio, podcast, video, …) used for result ranking. |
| `length` | number (ms) | no | Track duration in milliseconds; `-1` = unknown/live. One time convention across the media surface: durations and positions count in milliseconds with `-1` meaning unknown/live (§4.2.2) — the convention OVOS-GUI-1 adopts uniformly for its media templates (OVOS-GUI-1 §3.4). |
| `match_confidence` | number 0–100 | no | Provider's self-reported relevance for the originating query. |
| `skill_id` | string | no | The provider that produced this entry. |

Consumers **MUST** ignore unknown media-entry fields; providers ride
extra metadata on entries freely.

#### 4.5.1 Playlist-as-entry

A media entry **MAY** itself be a playlist: it carries a `playlist`
field, an array of media entries, in place of a playable `uri`. The
`playlist` field's presence with at least one member is the
discriminator — a consumer distinguishes a playlist entry from a
regular entry by checking for a non-empty `playlist` array, not by
`media_type` or any other field. A playlist entry's own `uri`, when
present, is not a playable stream: it is an opaque handle the
producing component uses to expand the playlist lazily, and only that
component is expected to resolve it.

Playlist entries **MAY** nest — a `playlist` member is itself free to
carry a `playlist` field. A consumer that does not understand nesting
**MUST** treat a playlist entry by flattening it depth-first into its
leaves (§4.5.2) before acting on it. Players **MAY** refuse entries
nested deeper than 8 levels; producers **MUST NOT** construct
playlists that reference themselves, directly or through a descendant
(cyclic references are invalid regardless of nesting depth).

#### 4.5.2 Flat projection

A player's internal organization of the queue is
implementation-defined; a tree of nested playlist entries is a legal
internal representation. The queue-state surfaces — the §4.4.1 status
query's `playlist_position` and `playlist_size`, and any queue view
derived from them — report the flat, depth-first traversal of the
queue's leaves in current playback order, never the nested structure;
`playlist_position` indexes into that traversal. Shuffle policy **MAY**
reorder the traversal between one report and the next, so a consumer
**MUST NOT** assume a leaf's position is stable across state reports
once shuffle is active.

The §4.4.2 disambiguation response is not a queue-state surface: it
carries candidate entries in their §4.5 shape, nesting included, since
a candidate that is itself an album or playlist is exactly the case
§4.5.1 exists to represent. A consumer that does not understand
nesting applies the §4.5.1 flattening obligation itself before
presenting or selecting among the candidates.

Repeat-track is a property of the player's cursor, not of any
playlist node: with it active, the player re-plays the current leaf
in place of advancing, and an explicit `next`/`previous` still moves
by leaf as usual (§4.3). A node cycling its own children on
exhaustion is a distinct, node-scoped behavior and does not by itself
imply cursor-level repeat.

### 4.6 Open items

This version of the spec leaves the following unresolved; implementers
**MUST NOT** assume a numeric encoding for them beyond what is stated:

- **`MediaState` numeric codes** (§3.2) — members are named but no
  stable numeric code is assigned yet, unlike `PlayerState` (§3.1).
- **Track-state numeric codes** (§3.4) — the `TrackState` members
  (`disambiguation`, `queued`, `playing`, each qualified by
  `PlaybackType`, §3.5) are named but not yet numbered.

Until these are assigned, `MediaState` and track-state values travel
symbolically; a future version of this spec fixes their numeric codes
the way §3.1 already fixes `PlayerState`'s.

---

## 5. Session scoping

The Virtual Media Player is **per session** (OVOS-SESSION-2). A request's
`context.session.session_id` selects the player instance; co-located
single-user setups use `session_id: "default"`.

An orchestrator serving multiple concurrent sessions (e.g. a hub serving
satellites) **MUST** keep each session's now-playing, queue, and transport
state isolated: a `pause` for session A **MUST NOT** affect session B.
State reports (§4.4) **MUST** carry the originating session so consumers
can demultiplex.

Per-session isolation **MAY** be satisfied by deployment topology rather
than by a single multiplexing daemon: one player process per session
scope — for instance, each satellite embedding its own player — with the
hub-side daemon serving only its local session is an equally conformant
arrangement. A single daemon holding many concurrent sessions is one
implementation of §5, not a requirement of it.

---

## 6. OS integration — the MPRIS bridge

The Virtual Media Player **SHOULD** integrate with the host operating
system through **MPRIS** (the freedesktop `org.mpris.MediaPlayer2`
D-Bus interface). The bridge has two independent roles; an implementation
**MAY** provide either or both, and each **MUST** be separately
configurable.

### 6.1 Role A — export (the player as an MPRIS player)

The virtual player **MAY** publish itself on the session bus as an MPRIS
`MediaPlayer2` (e.g. `org.mpris.MediaPlayer2.OCP`), mapping §3 state and §4
transport onto the MPRIS `PlaybackStatus`, `LoopStatus`, `Metadata`,
`Position`, and the `Play`/`Pause`/`Next`/`Previous`/`Stop`/`Seek` methods.
The MPRIS capability properties (`CanSeek`, `CanPause`, …) **MUST** report
the player's actual ability to honour the verb for the current media — in
particular, `CanSeek` is `false` while the rendering source cannot be
repositioned (§4.3.1).
This makes the virtual player's playback visible to and controllable by
ordinary desktop media keys and applets, with no knowledge of the voice OS.

A Role A exporter **MUST** report only MPRIS-valid strings (e.g.
`PlaybackStatus ∈ {Playing, Paused, Stopped}`, `LoopStatus ∈ {None, Track,
Playlist}`) and **MUST** degrade gracefully — log and continue — when no
session D-Bus is available (headless hosts).

### 6.2 Role B — control external players

The virtual player **MAY** discover and control *other* MPRIS players on
the host (`org.mpris.MediaPlayer2.*`). This is the key consequence of the
common-playback model: **media playback that the virtual player did not
initiate is still controllable by voice**, provided the source speaks an
open standard. "Pause the music" can pause a browser tab or a desktop
player; "next" can skip the system's current player.

Role B is **off by default** and gated by configuration, because it acts on
software the virtual player does not own. When enabled, the player **MUST**
maintain an ignore-list (at minimum its own export name from Role A) and **SHOULD**
scope control to the most recently active external player to avoid
ambiguous broadcast.

### 6.3 Arbitration

When both player-initiated playback and external MPRIS sources are present,
the virtual player is the single arbiter of "the current media" for control
requests (§4.3). The arbitration policy (prefer own playback, prefer most
recently active, etc.) is implementation-defined, but the player **MUST**
present one coherent answer per control request — a control request
**MUST NOT** act on two players at once unless the user explicitly requested
a global action.

---

## 7. Relationship to stop

Media stop is one subscriber to the OVOS-STOP-1 cascade. When the stop
pipeline dispatches to the media player's `…:stop` (the player being an
active handler) or broadcasts a global stop, the player **MUST** transition
now-playing to `STOPPED` (§3.1) and **MUST** scope the effect to the
inbound `session_id` (OVOS-STOP-1 §6). A global stop **MUST NOT** stop
another session's playback.

---

## 8. Conformance

### A Virtual Media Player implementation **MUST**:

- present exactly one player per session (§2, §5) and keep sessions
  isolated (§5);
- distinguish playback requests from control requests, and honour control
  requests against externally-sourced media when bridged (§2, §4.3, §6.2);
- be the single writer of its own state and announce transitions on
  `ovos.common_play.player.state` / `…media.state` / `…track.state` (§3.3,
  §4.4);
- treat control requests as no-ops when no media is present (§4.3);
- forward control verbs for skill-rendered media to the rendering skill
  and honour its declared seek capability (§4.3.1);
- scope a stop to the inbound session (§7);
- reject a `ovos.common_play.play` request whose `media` entry lacks a
  `uri` before dispatching it to any backend (§4.2.1, §4.5);
- on acquisition failure (the resolved media cannot be loaded), announce
  `MediaState` `INVALID_MEDIA` (§3.2, §4.4);
- if the playback backend dies mid-track, announce `PlayerState`
  `STOPPED` (§3.1, §4.4).

### A Virtual Media Player implementation **SHOULD**:

- integrate with the host OS via MPRIS Role A (§6.1);
- degrade gracefully without a session D-Bus (§6.1).

### A Virtual Media Player implementation **MAY**:

- control external MPRIS players via Role B, off by default and gated by
  configuration (§6.2);
- accept a user-named output preference in a playback request (§4.2);
- accept requests that change named stored collections, in which case it
  **MUST** accept all four and answer each one as §4.4.4 defines.

---

## See also

- **OVOS-PIPELINE-1** — a pipeline plugin conformant to OVOS-PIPELINE-1
  that classifies playback vs. control utterances and dispatches into the
  §4 surface.
- **OVOS-STOP-1** — global stop cascade; media stop is a subscriber (§7).
- **OVOS-SESSION-1 / OVOS-SESSION-2** — the `context.session` carrier and
  per-session ownership that scope the player (§5).
- **OVOS-MSG-1** — envelope and session carrier for all §4 traffic.
- **OVOS-AUDIO-1** — audio *output* service (TTS/dialog); distinct from
  media playback, which this spec owns.
