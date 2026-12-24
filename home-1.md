# Smart Home Bus Contract Specification

**Spec ID:** OVOS-HOME-1 · **Version:** 1 · **Status:** Draft

This specification defines the **home**: the rooms, devices and scenes
of the house a voice assistant stands in, as one model on the bus,
whatever makes of device it is built from. A component that wants the
kitchen lights off, the temperature in the bedroom, or to hear that the
washing machine leaks, asks the home. It does not need to know which
hub or protocol is behind it.

Two contracts meet in one component, the **home manager**. Towards the
bus it speaks the `ovos.home.*` topics, which skills, pipeline plugins,
displays and remote participants use. Towards the devices it loads
**brands**, plugins that each know one kind of hub or device. A new
kind of device is a new brand, and nothing that uses the home changes.

It builds on these companion specifications:

- **OVOS-MSG-1** — the Message envelope and the `response` derivation
  every answer here is built with;
- **OVOS-SESSION-1** and **OVOS-BRIDGE-1** — `site_id`, which says
  where the device that heard the user stands (§2.5).

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**,
and **MAY** are used as in RFC 2119.

---

## 1. Scope

This specification defines:

- **the model** (§2) — ids, rooms, devices, scenes, and the room an
  assistant device stands in;
- **capabilities** (§3) — what a device can do, with one state field
  and one unit for each;
- **reading** (§4) — the whole home, one device or room, and finding
  what the user means by a name;
- **commands** (§5) — setting devices, a room or a kind of device, to a
  value or by an amount, and activating a scene;
- **changes and events** (§6) — what the manager says on its own;
- **administration** (§7) — names, rooms, sites, and connecting a
  brand;
- **the brand contract** (§8) — what a brand plugin does and what the
  manager does for it;
- **who may do what** (§9), the **bus surface** (§10) and
  **conformance** (§11).

It does **not** define:

- **the spoken interaction** — which sentences control the home, colour
  names, and what is said back belong to the skill or pipeline plugin;
- **handing an utterance on** to another system's own agent, when the
  assistant cannot make sense of it;
- **playback** — what a media player plays is OVOS-OCP-1's;
- **automations, history and statistics** — a component can build them
  on the events and commands here;
- **pictures and video streams** from a camera;
- **the device protocols** — how a brand talks to its hub;
- **a user interface** for any of it.

### 1.1 Locks, alarms and garage doors

Opening the house by voice is a security decision. Anyone who can shout
through a window, or reach a satellite, could ask for it. This
specification therefore has no kind and no capability for controlling a
lock, an alarm system, a gate or a garage door, and a brand **MUST
NOT** report one as another kind of device to make it controllable. A
sensor that says whether a door is open (`contact`, §3) is read only
and is allowed.

---

## 2. The model

### 2.1 Roles

| Role | What it is |
|------|------------|
| **home manager** | The one component that holds the home, loads the brands and answers `ovos.home.*`. |
| **brand** | A plugin that knows one kind of hub or device and reports the home it sees to the manager (§8). |
| **consumer** | Any component that reads or controls the home over the bus. |

There **MUST** be at most one home manager on a bus. Where there is
none, nobody answers, and a consumer **MUST** bound its own wait.

### 2.2 Ids

| Thing | Id | Example |
|-------|-----|---------|
| device, scene | `<brand>:<the brand's own id>` | `acme:1a2b3c` |
| room | `home:<name>` | `home:living-room` |

An id **MUST** stay the same across restarts of the brand, its hub and
the manager. A brand's name **MUST NOT** contain `:` and **MUST NOT** be
`home`, so the first `:` splits an id. What follows it is the brand's
own and **MAY** contain more. A consumer **SHOULD** treat an id as
opaque.

Ids travel in `data` and never in a topic (OVOS-MSG-1 §2.1.1).

### 2.3 Rooms

```json
{
  "id": "home:living-room",
  "name": "Living room",
  "aliases": ["lounge"],
  "sources": ["acme:room-1", "zenith:9"]
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string, *req* | §2.2. |
| `name` | string, *req* | What the user calls the room, in the user's language. |
| `aliases` | array of strings, *req* | Other names for it. May be empty. |
| `sources` | array of strings, *req* | The brands' own rooms that make up this one, as `<brand>:<id>`. Empty for a room the user made. |

A house has one living room, also when two brands each report one. The
manager **SHOULD** merge rooms of the same name into one, and **MUST**
let an administrator split them again (§7.1).

The manager **MUST NOT** translate a name, here or anywhere else in the
home.

### 2.4 Devices

```json
{
  "id": "acme:1a2b3c",
  "brand": "acme",
  "name": "Ceiling lamp",
  "aliases": ["the lamp over the table"],
  "room": "home:living-room",
  "kind": "light",
  "capabilities": {
    "on_off": {},
    "brightness": {},
    "color_temp": {"min": 2200, "max": 4000}
  },
  "state": {"on": true, "brightness": 60, "color_temp": 2700},
  "available": true
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `id` | string, *req* | §2.2. |
| `brand` | string, *req* | The brand it comes from. |
| `name` | string, *req* | What the user calls it. |
| `aliases` | array of strings, *req* | Other names, from the brand and from the user. May be empty. |
| `room` | string or `null`, *req* | The id of its room, or `null` when it has none. |
| `kind` | string, *req* | What it is (below). |
| `capabilities` | object, *req* | What it can do (§3): capability name to its parameters, `{}` when it has none. |
| `state` | object, *req* | The state fields of its capabilities (§3). A field whose value is not known is left out. |
| `available` | boolean, *req* | Whether it can be reached now. `state` is the last known when it is `false`. |

**`kind`** is for grouping: "turn off all the lights", "how many
blinds are open".

| Kind | What it is |
|------|------------|
| `light` | A lamp, or a group its hub shows as one lamp. |
| `outlet` | A plug or wall outlet. |
| `switch` | Anything else that is on or off. |
| `blind` | A blind, curtain, shutter or awning. |
| `climate` | A thermostat, radiator valve, heater or air conditioner. |
| `fan` | A fan or a vent. |
| `air_purifier` | An air purifier. |
| `humidifier` | A humidifier or dehumidifier. |
| `vacuum` | A robot vacuum. `on` is cleaning, and off sends it back to its dock. |
| `media_player` | A TV, radio or speaker. Here it is a device that is on or off; what it plays is OVOS-OCP-1's. |
| `camera` | A camera or doorbell. Its sensors and button are here; its picture is not (§1). |
| `sensor` | A device that only measures or notices. |
| `button` | A remote control or button (§6.3). |
| `plant` | A plant with a sensor in its pot. Read only. |
| `weather` | The weather outside, as a hub or weather service tells it. Read only. |
| `other` | Anything else. |

A consumer **MUST** go by a device's capabilities, not its kind, to
decide what it can do, and **MUST** treat a kind it does not know as
`other`. That is what lets a later version add a kind without breaking
anyone.

### 2.5 Sites: the room the assistant stands in

"Turn off the light", said in the kitchen, means the kitchen. A
**site** is the `site_id` of the session (OVOS-SESSION-1 §3.3), and the
manager keeps which room each site is in, as an administrator set it
(§7.1).

The manager **MUST** look a `site_id` up by string equality and
**MUST NOT** read a room name out of it: it is opaque (OVOS-BRIDGE-1
§3.3). A site with no room set, and a session with no `site_id`, have
no room. The manager **MUST NOT** guess one.

### 2.6 Scenes

```json
{"id": "acme:scene-5", "brand": "acme", "name": "Good night", "aliases": [], "room": null}
```

A scene is a set of states a brand already knows by a name. Its fields
mean what they mean on a device. This version has no scenes across
brands.

---

## 3. Capabilities, state and units

Each capability has one state field, and each field one unit. A brand
converts to these units, and a consumer converts from them when it
speaks or shows a value.

### 3.1 Settable

| Capability | State field | Value | Parameters |
|------------|-------------|-------|------------|
| `on_off` | `on` | boolean | — |
| `brightness` | `brightness` | integer, 0–100 % | — |
| `color_temp` | `color_temp` | integer, kelvin | `min`, `max` |
| `color` | `color` | `{"h": 0–360, "s": 0–100}` | — |
| `position` | `position` | integer, 0 (closed) – 100 (open) % | — |
| `mode` | `mode` | string, one of `modes` | `modes`: array of strings |
| `target_temperature` | `target_temperature` | number, °C | `min`, `max`, `step` |
| `heating` | `heating` | string, one of `modes` | `modes`: from `heat`, `off`, `auto` |

Colour has one form, hue and saturation. Colour names are language, so
turning "red" into numbers is the consumer's job.

### 3.2 Read only

| Capability | State field | Value |
|------------|-------------|-------|
| `temperature` | `temperature` | number, °C |
| `humidity` | `humidity` | number, % |
| `pm25` | `pm25` | number, µg/m³ |
| `co2` | `co2` | number, ppm |
| `voc` | `voc` | number, index 0–500 |
| `illuminance` | `illuminance` | number, lux |
| `contact` | `open` | boolean |
| `motion` | `motion` | boolean |
| `leak` | `leak` | boolean |
| `smoke` | `smoke` | boolean |
| `battery` | `battery` | number, % |
| `charging` | `charging` | boolean, a battery is being charged now |
| `plugged` | `plugged` | boolean, the charging cable is in |
| `range` | `range` | number, km left on what is in the vehicle |
| `power` | `power` | number, W |
| `energy` | `energy` | number, kWh in total |
| `price` | `price` | number, the price of one kWh now; parameter `currency` is an ISO 4217 code |
| `soil_moisture` | `soil_moisture` | number, % |
| `thirsty` | `thirsty` | boolean, the plant needs water |
| `condition` | `condition` | string: `clear`, `partly_cloudy`, `cloudy`, `fog`, `rain`, `snow`, `storm` or `wind` |
| `button` | — | events only (§6.3) |

### 3.3 What is not in the tables

A new capability is added to these tables by a new revision of this
specification. A brand **MUST NOT** report a capability or a state
field that is not in them, with one exception: it **MAY** put data of
its own under `state.extra`, an object no consumer may rely on. A
consumer **MUST** ignore a capability or state field it does not know.

---

## 4. Reading the home

### 4.1 Answers and errors

Every request in §4, §5 and §7 is answered exactly once, with the
`response` derivation of OVOS-MSG-1 §5.3. Every answer carries `ok`
(boolean). When a request fails, `ok` is `false` and the answer carries
`error`, one of the codes below, and `reason`, a sentence for the log.
A `reason` is not meant to be spoken.

| `error` | Meaning |
|---------|---------|
| `bad_request` | A field is missing, has the wrong type, or cannot be set or changed. |
| `unknown_device`, `unknown_room`, `unknown_scene`, `unknown_brand` | No such id. |
| `no_match` | The target of a command holds no device that can do what was asked (§5.2). |
| `not_supported` | The device or brand cannot do it. |
| `unavailable` | The device or its brand cannot be reached. |
| `brand_error` | The brand failed, or did not answer in time. |
| `exists` | There is already a room of that name. |
| `internal` | The manager failed. |

### 4.2 The requests

| Topic | Request `data` | Answer, besides `ok` |
|-------|----------------|----------------------|
| `ovos.home.get` | none | `contract`, `rooms`, `devices`, `scenes`, `brands` |
| `ovos.home.device.get` | `id` | `device` (§2.4) |
| `ovos.home.room.get` | `id` | `room` (§2.3) and `devices`, those in it |
| `ovos.home.site.get` | `site_id`, optional | `site_id`, `room_id` and `room` (its name), both `null` when the site has no room, and `announce` (§6.4) |
| `ovos.home.find` | §4.3 | §4.3 |

`contract` is the integer `Version` of this specification that the
manager speaks. `brands` is the list of §7.2.

Without `site_id`, `ovos.home.site.get` answers for the site of the
request's session.

A consumer that keeps a copy of the home **SHOULD** read it once and
follow §6, not ask again on a timer.

### 4.3 Finding what the user means

`ovos.home.find` turns a name, as the user said it, into an id. With
the matching in one place, a skill, a display and every satellite find
"the lamp over the table" the same way.

| Request field | Type | Meaning |
|---------------|------|---------|
| `text` | string, *req* | The name as it was said, without the words around it. May be empty when `kind` is given. |
| `kind` | string | Only devices of this kind, or `scene` for scenes only. |
| `site_id` | string | Where it was said. Default: the site of the request's session. |

```json
{"ok": true, "match": "acme:1a2b3c", "type": "device", "candidates": []}
```

```json
{
  "ok": true, "match": null, "type": null,
  "candidates": [
    {"id": "acme:1a2b3c", "type": "device", "name": "Ceiling lamp", "room": "home:kitchen"},
    {"id": "zenith:44", "type": "device", "name": "Floor lamp", "room": "home:kitchen"}
  ]
}
```

`type` is `device`, `room` or `scene`. `match` is the id when one thing
fits, otherwise `null`. `candidates` holds the things that fit about
equally well, and is empty when nothing does. Finding nothing is an
answer, not an error.

The manager:

- **MUST** match on the names and aliases of devices, rooms and scenes;
- **MUST** prefer the room that was named, and when none was named, the
  room of the site (§2.5);
- **MUST** answer with the room when only a room was named, or when
  only a `kind` was given and the site has a room: "the light", said in
  the kitchen, is the lights in the kitchen;
- **MUST NOT** choose between candidates that fit about equally well.
  It returns them, and the consumer asks the user which one.

How well a name fits, and how near "about equally" is, is the
manager's own. The words around the name ("turn on", "in the",
"please") are language, and the consumer removes them first.

A consumer **MAY** do its own matching on the names in `ovos.home.get`
instead, as a pipeline plugin with its own understanding of the
sentence does. It **SHOULD** then keep the last three rules above, so
the same sentence means the same thing whoever answers it.

---

## 5. Commands

### 5.1 Setting devices

```json
{
  "type": "ovos.home.set",
  "data": {
    "target": {"rooms": ["home:living-room"], "kind": "light"},
    "set": {"on": true, "color_temp": 2700},
    "change": {"brightness": -20},
    "transition_ms": 400
  }
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `target` | object, *req* | Exactly one of `devices` (array of ids), `rooms` (array of ids) and `all` (`true`). `rooms` and `all` **MAY** be narrowed with `kind`. |
| `set` | object | State fields of §3.1 and the values they shall have. |
| `change` | object | State fields and how much to add, negative for less: "turn it down". Only `brightness`, `position`, `color_temp` and `target_temperature`. |
| `transition_ms` | number, ms | How long the change should take. A brand that cannot do it ignores it. |

At least one of `set` and `change` is present. A field in both is
taken from `set`.

### 5.2 What the manager does with it

The manager works out the values for each device before it asks a brand:

- **Relative to absolute.** It adds a `change` to the device's current
  state. A device whose current value is not known cannot take a
  relative change, and is treated as one that does not support it.
- **Within range.** It keeps a number inside its range (§3.1), or the
  capability's `min` and `max`. Turning down a lamp that is at its
  lowest is not an error.
- **Light means on.** A device with `on_off` that is asked for
  `brightness`, `color` or `color_temp`, and not told `on`, is turned
  on. A `brightness` that ends at 0 is off.
- **Only what fits.** A device is set only when it has the capability
  for every field asked. When the target names `devices`, one that
  cannot is answered with `not_supported`. When the target is `rooms`
  or `all`, it is left out in silence: "turn off the kitchen" is not a
  complaint about the thermometer.

### 5.3 The answer

```json
{
  "ok": false,
  "results": [
    {"id": "acme:1a2b3c", "ok": true},
    {"id": "zenith:44", "ok": false, "error": "unavailable"}
  ]
}
```

`results` has one entry for each device that was asked, with an
`error` code of §4.1 when it failed. One device failing **MUST NOT**
keep the others from being set. The answer's own `ok` is `true` when
every device's is, and when some are not, the codes are in `results`
and the answer carries no `error` of its own.

When the target holds no device that fits, `results` is empty, `ok` is
`false` and `error` is `no_match`, so the consumer can say that there
is no light in the hall.

`ok` means the brand took the command. The state a device ends in comes
as `ovos.home.changed` (§6.1).

### 5.4 Scenes

`ovos.home.scene.activate` carries the scene's `id`. The answer carries
`ok`, and `error` when it failed.

---

## 6. Changes and events

The manager emits these on its own. They concern the house and not one
conversation, so a consumer **MUST NOT** read anything into the session
they carry.

### 6.1 `ovos.home.changed`

A device's state or availability changed:

```json
{"devices": [{"id": "acme:1a2b3c", "state": {"brightness": 40}}, {"id": "zenith:44", "available": false}]}
```

Each entry carries only what changed. The manager **MUST** emit it for
every change a brand reports, whoever caused it: a voice command, a
switch on the wall, another app.

### 6.2 `ovos.home.updated`

Devices, rooms, scenes, names or sites came, went or were changed. It
**MAY** carry `brand`, the brand it happened in. A consumer that keeps
a copy of the home reads `ovos.home.get` again. The manager also emits
it when it has read a brand's home for the first time, so a consumer
that started first is not left with an empty house.

### 6.3 `ovos.home.event`

Something happened that a state alone does not say:

```json
{
  "type": "leak.detected",
  "device": "acme:9f9f",
  "room": "home:bathroom",
  "severity": "alarm",
  "announce": true,
  "quiet_sites": [],
  "data": {}
}
```

| `type` | `severity` | `data` |
|--------|------------|--------|
| `contact.opened`, `contact.closed` | `info` | — |
| `motion.detected`, `motion.cleared` | `info` | — |
| `leak.detected` | `alarm` | — |
| `leak.cleared` | `info` | — |
| `smoke.detected` | `alarm` | — |
| `smoke.cleared` | `info` | — |
| `button.pressed` | `info` | `button` (string, which one) and `action`: `press`, `double`, `long` or `release` |
| `battery.low` | `notice` | `battery`, % |
| `device.unavailable`, `device.available` | `notice` | — |

`device` and `room` are ids, or `null` when there is none. A consumer
**MUST** ignore an event type it does not know.

### 6.4 Which events are said aloud

A house with five assistants should agree on what is worth saying, so
the manager decides and the consumers speak.

- `announce` says whether the event is to be said. It **MUST** be
  `true` for `alarm`. For everything else it follows the
  administrator's choice for that event type (§7.1), and is `false`
  until one is made.
- `quiet_sites` lists the sites where it is not to be said, those an
  administrator turned off. It **MUST** be empty for `alarm`.

A consumer that speaks events **MUST NOT** say one whose `announce` is
`false`, or say it at a site in `quiet_sites`. The words are the
consumer's, in the user's language: the manager sends no spoken text.

---

## 7. Administration

These topics change how the home is set up. §9 says who should reach
them.

### 7.1 Names, rooms and sites

| Topic | Request `data` | What it does |
|-------|----------------|--------------|
| `ovos.home.device.update` | `id`, and any of `name`, `aliases`, `room` (`null` for none), or `add_alias` | Changes a device. `add_alias` adds one name: the answer to "which one?" can be kept, so it is not asked again. |
| `ovos.home.room.update` | `id`, and any of `name`, `aliases`, `merge_with` (a room id), `split` (`true`); or `name` without `id` | Changes, merges or splits a room, or makes a new one. The answer carries its `id`. |
| `ovos.home.site.update` | `site_id`, and any of `room` (`null` for none), `announce` (boolean) | Puts a site in a room (§2.5), and sets whether events are said there (§6.4). |
| `ovos.home.announce.update` | `rules`: event type to boolean | Sets which events are said (§6.4). |

A name the user gave **MUST** win over the brand's, and **MUST**
survive a restart. The manager emits `ovos.home.updated` after each of
these changes. None of them changes anything on the brand's hub.

### 7.2 Brands

| Topic | Request `data` | Answer, besides `ok` |
|-------|----------------|----------------------|
| `ovos.home.brands.get` | none | `brands` |
| `ovos.home.brand.discover` | `brand` | `hubs`: array of `{id, name, host, paired}` found on the network |
| `ovos.home.brand.pair` | `brand`, `hub` | nothing more: pairing has started |
| `ovos.home.brand.unpair` | `brand`, `hub` | nothing more: the hub and its key are forgotten |

Each entry of `brands`:

| Field | Type | Meaning |
|-------|------|---------|
| `name` | string | The `<brand>` of its ids. |
| `display_name` | string | What to show the user. |
| `status` | string | `starting`, `ok`, `not_paired` or `error`. |
| `pairs`, `paired` | boolean | Whether it pairs with a hub, and whether it has. |
| `needs_internet` | boolean | Whether it works only with the internet (§8.4). |
| `hosts` | array of strings | The hosts it talks to. |

Pairing waits for a person to press a button on a hub, so its progress
comes as `ovos.home.brand.pair.status` with `brand`, `hub` and
`status`: `press_button`, then `paired`, or `failed` with an `error`
code of §4.1.

A key, token or password **MUST NOT** appear in any answer or event of
this specification.

---

## 8. The brand contract

### 8.1 Discovery

Brands are plugins found through a named **entry-point group**. The
group name and packaging are fixed by the platform's plugin convention
and not restated normatively here (§12 has an example).

A house with no brand installed is valid: the home is empty, and the
manager answers. A brand that fails to load or start **MUST** be logged
and get the status `error`, and **MUST NOT** keep the manager or
another brand from working.

### 8.2 What the manager asks of a brand

| Operation | What the brand does |
|-----------|---------------------|
| start, stop | Connects to its hub or devices and follows their changes, and disconnects. |
| get home | Returns the rooms, devices and scenes it sees, as in §2 and §3, with its own ids. |
| set | Sets devices, from a map of its own device id to values, with an optional transition. Returns a result for each device. |
| activate scene | Activates one of its scenes and returns the result. |
| discover, pair, unpair | Only for a brand that pairs with a hub (§7.2). |

`set` gets absolute values that the manager has already worked out and
checked (§5.2). A brand has no relative changes to handle, no ranges to
check and no rooms to look up.

The manager **MUST** bound how long it waits for a brand, and answer
`brand_error` for its devices when the time is up.

### 8.3 What a brand tells the manager

| Report | When |
|--------|------|
| device changed | A device's state or availability changed: the device and only what changed. |
| event | Something of §6.3 happened: its type, device and data. |
| home changed | Devices, rooms or scenes came or went. The manager gets the home again. |

A brand **SHOULD** follow its hub's own events where it has them, and
poll only where it does not. A brand without a hub, one that finds
devices by scanning the network, is an ordinary brand: it reports
"home changed" when it finds one, and `available` as `false` when one
stops answering.

The manager does the rest: it adds the `<brand>:` prefix to ids, merges
rooms, puts the user's names in, and adds `room`, `severity`,
`announce` and `quiet_sites` to events.

### 8.4 Network and secrets

- A brand **SHOULD** talk to devices and hubs on the local network. One
  that needs the internet to work **MUST** say so (`needs_internet`),
  and **MUST** list the hosts it talks to, so the user can see what
  leaves the house.
- A brand's keys and tokens **MUST** be stored where only the assistant
  can read them, and not in the shared configuration.

---

## 9. Who may do what

The bus is not an authorization boundary (OVOS-MSG-1 §3.3), and this
specification adds none. What a remote participant may reach is decided
by a layer-2 system (OVOS-MSG-1 §3.4). So that such systems can offer
the same choice, the topics fall into three groups:

| Group | Topics |
|-------|--------|
| **read** | §4, `ovos.home.brands.get`, and the topics of §6 |
| **control** | `ovos.home.set`, `ovos.home.scene.activate` |
| **admin** | the rest of §7 |

A layer-2 system **SHOULD** be able to grant each group on its own, and
**SHOULD NOT** grant **admin** to a remote participant unless the
deployer asked for it.

---

## 10. Bus surface

| Topic | Direction | Defined in |
|-------|-----------|------------|
| `ovos.home.get` | consumer → manager | §4.2 |
| `ovos.home.device.get` | consumer → manager | §4.2 |
| `ovos.home.room.get` | consumer → manager | §4.2 |
| `ovos.home.site.get` | consumer → manager | §4.2 |
| `ovos.home.find` | consumer → manager | §4.3 |
| `ovos.home.set` | consumer → manager | §5.1 |
| `ovos.home.scene.activate` | consumer → manager | §5.4 |
| `ovos.home.changed` | manager → bus | §6.1 |
| `ovos.home.updated` | manager → bus | §6.2 |
| `ovos.home.event` | manager → bus | §6.3 |
| `ovos.home.device.update` | consumer → manager | §7.1 |
| `ovos.home.room.update` | consumer → manager | §7.1 |
| `ovos.home.site.update` | consumer → manager | §7.1 |
| `ovos.home.announce.update` | consumer → manager | §7.1 |
| `ovos.home.brands.get` | consumer → manager | §7.2 |
| `ovos.home.brand.discover` | consumer → manager | §7.2 |
| `ovos.home.brand.pair` | consumer → manager | §7.2 |
| `ovos.home.brand.unpair` | consumer → manager | §7.2 |
| `ovos.home.brand.pair.status` | manager → bus | §7.2 |

Each consumer → manager topic is answered on the same topic with
`.response` (§4.1).

---

## 11. Conformance

### 11.1 A conforming home manager MUST

- answer every request of §10 exactly once, with `ok`, and on failure
  an `error` of §4.1 and a `reason`;
- keep ids stable (§2.2) and names as they were given (§2.3, §7.1);
- report devices only with the kinds, capabilities, fields and units of
  §2.4 and §3;
- look a `site_id` up by equality, and never guess a room (§2.5);
- return candidates instead of choosing when a name is not clear
  (§4.3);
- work out relative changes and ranges, and set the devices that can be
  set when others cannot (§5.2, §5.3);
- emit `ovos.home.changed`, `.updated` and `.event` as §6 says, with
  alarms always announced;
- start and answer with no brand installed, and keep working when one
  fails or does not answer (§8.1, §8.2);
- never put a secret in a Message (§7.2).

### 11.2 A conforming brand MUST

- report the home in the shapes and units of §2 and §3, with ids that
  are stable (§2.2);
- report no lock, alarm system, gate or garage door as something that
  can be controlled (§1.1);
- return a result for every device it was asked to set (§8.2);
- report the changes it learns of, also those it did not cause (§8.3);
- say when it needs the internet, and which hosts it talks to (§8.4).

### 11.3 A conforming consumer MUST

- go by capabilities, not by kind (§2.4);
- ignore kinds, capabilities, fields and event types it does not know
  (§2.4, §3.3, §6.3);
- bound its wait for an answer (§2.1);
- keep to `announce` and `quiet_sites` when it speaks events (§6.4).

### 11.4 Testing

A conformance suite drives a manager over a real bus with one test
brand that has a device of every capability in §3, two rooms, a scene
and a site. It asserts at least that:

- each request gets one answer of the stated shape;
- `ovos.home.set` on a room with a light, an unavailable light and a
  sensor sets the first, reports the second and leaves out the third;
- a `change` past either end stops at the end, and `brightness` 0 is
  off;
- `ovos.home.find` prefers the site's room, and returns both candidates
  for two lamps of similar names;
- a change made at the test brand comes out as `ovos.home.changed`;
- a brand that raises, or never answers, leaves the other brands
  working.

A brand is tested on its own against a real or simulated hub: every
device it reports is valid under §2.4 and §3, and each capability in
§3.1 can be set and read back.

### 11.5 Non-goals

The following are outside this specification and **MUST NOT** be
inferred from it: what the user can say; a control panel or other user
interface; automations and history; playback, pictures and streams; the
control of locks, alarms and garage doors; and any authorization on the
bus.

---

## 12. Informative examples (non-normative)

**A pipeline plugin or skill on top.** What a sentence needs from the
home, once it is understood:

| The user says | The consumer uses |
|---------------|-------------------|
| "turn on the bed light" | `ovos.home.find`, then `ovos.home.set` with `{"on": true}` |
| "turn off all the lights" | `ovos.home.set` with `{"all": true, "kind": "light"}` |
| "turn it down a bit in here" | `ovos.home.site.get`, then `ovos.home.set` on that room with `change` |
| "what is the temperature outside" | `state.temperature` of the device |
| "is the front door open" | `state.open` of the device |
| "where is the bed light" | the device's `room` |

**A brand.** Names and language are illustrative:

```python
class AcmeBrand(HomeBrand):
    name = "acme"
    display_name = "Acme Home"
    needs_internet = False

    async def start(self):
        self.hub = await connect(self.config["host"], self.on_hub_event)

    async def get_home(self):
        return BrandHome(
            rooms=[Room(id="room-1", name="Kitchen")],
            devices=[Device(id="1a2b3c", name="Ceiling lamp", kind="light",
                            room="room-1",
                            capabilities={"on_off": {}, "brightness": {}},
                            state={"on": True, "brightness": 60})])

    async def set(self, changes, transition_ms=None):
        # {"1a2b3c": {"on": True, "brightness": 40}}
        return [await self.hub.apply(i, v) for i, v in changes.items()]

    def on_hub_event(self, device_id, state):
        self.update(device_id, state=state)   # becomes ovos.home.changed
```

Registration through the entry-point group:

```toml
[project.entry-points."opm.home"]
"my-acme-brand" = "my_package:AcmeBrand"
```

---

## See also

- [OVOS-MSG-1](msg-1.md) — the envelope, the `response` derivation, and
  why ids are in `data` and not in topics (§2.1.1).
- [OVOS-SESSION-1](session-1.md) §3.3 and [OVOS-BRIDGE-1](bridge-1.md)
  §3.3 — `site_id`.
- [OVOS-OCP-1](ocp-1.md) — playback.
- [appendix/divergences.md](appendix/divergences.md) §5.9 — the
  reference implementation, and the topics that came before.
