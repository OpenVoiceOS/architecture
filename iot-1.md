# IoT Device Specification

**Spec ID:** OVOS-IOT-1 · **Version:** 1 · **Status:** Draft

This specification defines how a voice assistant knows about devices and
controls them. A device is anything that can be observed or operated from
software: a bulb, a plug, a pump, a thermometer, a phone on the network.
Where the devices are does not matter. A factory, a vehicle, a campsite
and a house use the same contract.

One component, the **device manager**, loads **device providers**. A
provider is a plugin that finds devices and hands a **proxy device** for
each one to the manager. The manager puts the devices on the bus under
`ovos.iot.*`. A consumer reads and controls a device without knowing
which platform or protocol is behind it.

This specification is **prescriptive, not descriptive**. Where an
implementation differs, the implementation is wrong.

It builds on these companion specifications:

- **OVOS-MSG-1**: the Message envelope and the `response` derivation.
- **OVOS-BRIDGE-1**: §3.3, `site_id`, the opaque group identifier.
- **OVOS-SESSION-1**: the session, which carries the `site_id` of a user.
- **OVOS-PIPELINE-1**: the pipeline plugin, which owns the language (§6).
- **OVOS-STOP-1** and **OVOS-SESSION-2**: what "stop" means for a session,
  and where a plugin keeps what it started (§6.2).
- **OVOS-INTENT-2**: the locale resources of the standard names (§7).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be
interpreted as described in RFC 2119 and RFC 8174 when, and only when,
they appear in all capitals.

---

## 1. Scope

This specification defines:

- the **device** (§2): its record, its type and its place.
- **capabilities and state** (§3): what a device can do and report.
- the **bus protocol** (§4): list, get, command, and the notifications.
- the **provider contract** (§5).
- the **language** (§6): what a pipeline plugin must understand.
- the **standard names** of places, devices and colours (§7).
- **conformance** (§9).

It does **not** define:

- the exact sentences a user can say, or the words of an answer.
- the configuration of devices: pairing, credentials, names on a platform,
  and the layout of its areas belong to the provider or its platform.
- automations, history and statistics.
- which media a player plays, which is OVOS-OCP-1's.
- pictures and video streams.
- a user interface.

### 1.1 Who may operate a device

Locks, gates, garage doors and alarms are devices like any other. This
specification does not decide who may operate them. That is the decision of
the deployer. A deployer who worries about a voice through the window can,
for example, accept a wake word only from a known speaker, so that only that
speaker can start an exchange.

A manager or a pipeline plugin **MAY** refuse a command because of a rule of
the deployer. A manager that refuses answers with `not_allowed` (§4.1). How
a rule is written is outside this specification. A result of voice-print
recognition (OVOS-AUDIO-IN-1 §4) is one thing that a rule can use.

---

## 2. The device

### 2.1 Roles

| Role | What it is |
|------|------------|
| **device manager** | The one component that loads the providers, holds the devices and answers `ovos.iot.*`. |
| **device provider** | A plugin that finds devices and supplies their proxies (§5). |
| **consumer** | Any component that reads or controls devices over the bus. |

A bus **MUST** have at most one device manager. Where it has none, nobody
answers, so a consumer **MUST** bound its wait.

### 2.2 The device record

```json
{
  "device_id": "acme:1a2b3c",
  "device_type": "bulb",
  "name": "Ceiling lamp",
  "site_id": "kitchen",
  "site_aliases": ["Kitchen", "Cozinha"],
  "host": "192.0.2.17",
  "online": true,
  "capabilities": ["turn_on", "turn_off", "change_brightness"],
  "state": {"on": true, "brightness": 60}
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `device_id` | string, *required* | §2.3. |
| `device_type` | string, *required* | What the device is (§2.4). |
| `name` | string, *required* | The name for people, from the provider or the deployer (§5.3). |
| `aliases` | array of strings | Other names that people use for the device (§2.8). |
| `online` | boolean, *required* | Whether the device can be reached. |
| `capabilities` | array of strings, *required* | The actions the device accepts (§3.1). May be empty. |
| `state` | object, *required* | The last known state (§3.2). May be empty. |
| `site_id` | string | The area of the device (§2.5). |
| `site_aliases` | array of strings | What people call that area (§2.5). |
| `host` | string | The network or hardware address of the device. Never the address of a bridge or a gateway in front of it. |
| `members` | array of strings | The `device_id` values of the devices in a group (§2.6). Present only on a group. |
| `same_as` | array of strings | Other `device_id` values for the same physical device (§2.7). |

A field whose value is not known is omitted. A producer **MUST NOT** emit
`null` in a device record. A consumer **MUST** ignore a field it does not
know.

Every device is at least a presence sensor: `online` alone is useful. A
phone that a network scan finds is a device with no capabilities.

### 2.3 `device_id`

The manager forms `device_id` as `<provider>:<id>`, from the name of the
provider and the identifier the provider uses for the device. A provider's
name **MUST NOT** contain `:`, and two loaded providers **MUST NOT** have
the same name. A provider **MUST** use the same identifier for the same
device after a restart.

A consumer **MUST** treat `device_id` as opaque. A `device_id` travels in
`data` and never in a topic.

### 2.4 `device_type`

| `device_type` | Builds on | What it is |
|---------------|-----------|------------|
| `sensor` | none | A device that only reports. |
| `camera` | `sensor` | A camera. |
| `switch` | `sensor` | A device that is on or off. |
| `plug` | `switch` | A socket that other equipment is plugged into. |
| `bulb` | `switch` | A light. |
| `fan` | `switch` | A fan. |
| `vent` | `switch` | A vent. |
| `heater` | `switch` | A heater or a thermostat. |
| `ac` | `switch` | An air conditioner. |
| `humidifier` | `switch` | A device that adds moisture to the air. |
| `dehumidifier` | `switch` | A device that takes moisture from the air. |
| `vacuum` | `switch` | A cleaning robot. |
| `media_player` | `switch` | A device that plays media. |
| `tv` | `media_player` | A television. |
| `radio` | `media_player` | A radio. |
| `cover` | `sensor` | A blind, a curtain or a shutter. |
| `gate` | `cover` | A gate. |
| `garage_door` | `cover` | A garage door. |
| `lock` | `sensor` | A lock. |
| `alarm_system` | `sensor` | A burglar alarm or another alarm system. Not an alarm clock. |
| `scene` | `sensor` | A set of states that a platform applies as one. |

"Builds on" says that a type is a special case of another one. A requirement
below holds only for the types that it names:

- A `switch`, a `plug` and a `bulb` **MUST** have `turn_on` and `turn_off`.
- A `cover` **MUST** have `change_position`.
- A `scene` **MUST** have `turn_on` and **MUST NOT** have `turn_off`.
- A `sensor` **MUST NOT** have any capability.
- A `gate` or a `garage_door` lists `change_position`, a `lock` lists `lock`
  and `unlock`, and an `alarm_system` lists `arm` and `disarm`, each only
  when the platform accepts it. One that can only be read lists none.

Every other capability is present only when the device has it: a `bulb` that
can change colour lists `change_color`, and a speaker without a power switch
does not list `turn_on`.

A provider **MUST** report the most specific type that fits. When none
fits, it reports a device that accepts `turn_on` and `turn_off` as a
`switch`, and any other device as a `sensor`. A motor is a `switch`, and a
pressure gauge is a `sensor`.

A consumer **MUST** decide what a device can do from `capabilities` and
**MUST NOT** decide it from `device_type`. It **MUST** accept a record whose
`device_type` it does not know.

### 2.5 `site_id`

`site_id` is the identifier that OVOS-BRIDGE-1 §3.3 defines, applied to a
device. It is an opaque string. It can stand for a physical area, or for a
virtual one that exists only to group devices.

A provider **MUST** report a `site_id` in lowercase and without whitespace.
A provider that makes the value from a name writes `_` for each run of
whitespace. A device with no known area has no `site_id`, and a component
**MUST NOT** infer one. A device **MUST NOT** have more than one.

A device whose `site_id` equals the `site_id` of a session is in the same
area as the participant of that session. Equality is the only comparison: a
consumer **MUST NOT** parse the value. The deployer gives a participant and
the devices around it the same value.

`site_aliases` lists the names that people use for the area. It lets a
consumer find the `site_id` that a user means by "the kitchen". An alias is
not an identifier:

- An alias in one record is a name of that `site_id` in every record.
- When several `site_id` values have the name that the user said, the
  consumer uses the one of the session if it is among them, and otherwise
  all of them.
- A record without a `site_id` **MUST NOT** have `site_aliases`.

### 2.6 Groups

A platform can have a group of devices that it operates as one, such as
"reading lights". A provider **MAY** report the group as a device of its
own, with the type and the capabilities of the group. The record **MUST**
list the devices of the group in `members`. Each member keeps its own
record and its own `site_id`. The group has a `site_id` only when all its
members have the same one.

A consumer **MUST NOT** count a group together with its members, and
**MUST NOT** command both for one request.

### 2.7 One physical device, several providers

Two providers can find the same physical device. A network scan sees a
host, and a vendor's provider sees the bulb at that host. The manager
**MUST NOT** merge the two records, because each has its own capabilities.
When the manager knows that records of different providers are one device,
for example because `host` is equal and present in both, it **MUST** list
each `device_id` in the `same_as` of the other. It **MUST NOT** use `host`
for this when one provider reports several devices with that `host`, such as
the sockets of a power strip.

A consumer **MUST** treat linked records as one device when it counts,
commands or offers a choice.

### 2.8 Names and languages

`name`, `aliases` and `site_aliases` are the names that people gave. They
can be in any language, and one list can mix languages. Each entry **MUST**
be a string that is not empty.

A provider or a manager **MUST NOT** translate a name, and **MUST NOT**
guess its language. A pipeline plugin **MUST** compare what the user said
with every entry, whatever the language of the session is. §7 connects the
common names of different languages.

---

## 3. Capabilities and state

### 3.1 Capabilities

A capability is an action with a fixed name and a fixed type of value. The
set is closed: there is no capability that carries the name of a platform's
own function.

| Capability | `value` | State field |
|------------|---------|-------------|
| `turn_on`, `turn_off` | none | `on`: boolean |
| `change_brightness` | integer, 0 to 100, percent | `brightness` |
| `change_color` | `[red, green, blue]`, each an integer from 0 to 255 | `color` |
| `change_color_temperature` | integer, kelvin | `color_temperature` |
| `change_position` | integer, 0 (closed) to 100 (open), percent | `position` |
| `change_speed` | integer, 0 to 100, percent | `speed` |
| `change_temperature` | number, degrees Celsius | `target_temperature` |
| `change_volume` | integer, 0 to 100, percent | `volume` |
| `mute`, `unmute` | none | `muted`: boolean |
| `lock`, `unlock` | none | `locked`: boolean |
| `arm`, `disarm` | none | `armed`: boolean |
| `stop` | none | `active`: boolean |
| `pause_playback`, `resume_playback` | none | `playback`: `playing`, `paused` or `stopped` |
| `next_playback`, `previous_playback` | none | none |

A state field has the type and the unit of the `value` in its row, unless
the row gives another type. Only a revision of this specification can add a
capability. A provider **MUST NOT** report a capability that is not in the
table, and a consumer **MUST** ignore one that it does not know.

For a device that has `turn_on`, `change_brightness` above 0, `change_color`
and `change_color_temperature` also turn the device on. A brightness of 0
turns it off. A negative `change` (§4.2) leaves a device that is off as it
is. For a `vacuum`, `turn_on` starts the work, and `turn_off` ends it and
sends the vacuum to its dock.

`stop` ends the movement or the work of a device and leaves the device where
it is. A blind that is closing stays half closed, a vacuum stands still, and
a player stops playing. `active` is `true` while there is something to stop.

- A provider **MUST** list `stop` for a `cover`, a `gate`, a `garage_door`, a
  `vacuum`, a `media_player`, a `tv` or a `radio` that it can stop, and
  **SHOULD** report `active` for it.
- It **MAY** list `stop` for a `switch` or a `plug` that runs a machine, such
  as a pump. `stop` then turns it off.
- It **MUST NOT** list `stop` for any other type. A lamp has no `stop`, so
  "stop" does not turn off the light.
- `stop` for a device that is not active **MUST** have no effect. Some gates
  have one button that starts and stops them. A provider that cannot tell
  the two apart **MUST NOT** list `stop`.

The playback capabilities act on the player inside the named device. A
request that names no device, such as "pause", belongs to OVOS-OCP-1.

### 3.2 State

`state` holds the state fields of §3.1 and `readings`, the quantities that
the device measures:

```json
{
  "readings": {
    "temperature": {"value": 21.4, "unit": "Cel"},
    "pressure": {"value": 6.2, "unit": "bar"},
    "contact": {"value": true}
  }
}
```

A key of `readings` is the name of a quantity, in lowercase with `_`
between words. `value` is a number, a boolean or a string. A number that
has a unit **MUST** carry `unit`, a case-sensitive code of the Unified
Code for Units of Measure (UCUM).

These quantities have a fixed name and unit, so that providers agree:

| Quantity | `value` | `unit` |
|----------|---------|--------|
| `temperature` | number | `Cel` |
| `humidity` | number, relative | `%` |
| `illuminance` | number | `lx` |
| `power` | number | `W` |
| `energy` | number, total | `kW.h` |
| `battery` | number, charge left | `%` |
| `co2` | number | `[ppm]` |
| `pm2_5` | number | `ug/m3` |
| `contact` | boolean, `true` when open | none |
| `leak`, `smoke` | boolean, `true` when detected | none |
| `motion` | boolean, `true` when detected | none |

A provider **MAY** report any other quantity.

---

## 4. Bus protocol

### 4.1 Requests

The manager **MUST** answer each request exactly once, with the `response`
derivation of OVOS-MSG-1 §5.3.

| Topic | Request `data` | Answer `data` |
|-------|----------------|---------------|
| `ovos.iot.device.list` | `site_id` and `device_type`, both optional | `devices`: array of records |
| `ovos.iot.device.get` | `device_id` | `device`: the record |
| `ovos.iot.device.command` | §4.2 | §4.2 |

`ovos.iot.device.list` returns the devices whose fields equal every field
given, and all devices when none is given. The type `switch` does not match
a `bulb`. No device is an empty array, not an error. The manager answers
`list` and `get` from the state it holds.

A request that the manager cannot serve is answered with `error` in place
of the fields above:

| `error` | Meaning |
|---------|---------|
| `bad_request` | A required field is missing, or a field has a wrong type or a value that is not allowed. |
| `unknown_device` | No device has this `device_id`. |
| `not_supported` | The device does not have the capability, or its current value is not known (§4.2). |
| `offline` | The device cannot be reached. |
| `not_allowed` | A rule of the deployer refuses the command (§1.1). |
| `cancelled` | A later `stop` for the device cancelled the command (§4.2). |
| `provider_error` | The provider failed, or did not answer in time. |
| `internal` | The manager failed. |

### 4.2 Command

```json
{
  "type": "ovos.iot.device.command",
  "data": {
    "device_ids": ["acme:1a2b3c", "zenith:44"],
    "capability": "change_brightness",
    "value": 40
  }
}
```

`device_ids` **MUST** have at least one entry. An entry that is repeated
counts once.

A capability that has a value in §3.1 **MUST** be sent with exactly one of
these fields, and any other capability with neither:

- `value`, the absolute value.
- `change`, a number that the manager adds to the current value of each
  device. It is allowed when the value is a single number. A result outside
  the range becomes the nearest end of the range. "Brighter", said about ten
  lamps, is one command, and their differences stay.

```json
{
  "results": [
    {"device_id": "acme:1a2b3c", "ok": true},
    {"device_id": "zenith:44", "ok": false, "error": "offline"}
  ]
}
```

A command that breaks a rule of this section, or that names a capability
that is not in §3.1, is answered with `error` set to `bad_request`, and no
device acts. Any other command is answered with `results`, which **MUST**
have one entry for each device. An error of one device is in its entry, and
the failure of one device **MUST NOT** stop the command for the others. A
`change` for a device whose current value is not known is `not_supported`.

`ok` means that the device or its platform accepted the command. The state
that follows arrives as a notification (§4.3).

The manager **MUST** pass the commands for one device to its provider in the
order in which they arrive, except `stop`. A `stop` **MUST NOT** wait for an
earlier command to end, and it cancels the commands that still wait for that
device. Each of them is answered with `cancelled`.

A device that cannot take the exact value **MUST** use the nearest value it
can take. Its entry in `results` then carries `value`, the value used.

### 4.3 Notifications

| Topic | `data` | When |
|-------|--------|------|
| `ovos.iot.ready` | none | The manager started, and each provider made its first report or used up its time. |
| `ovos.iot.device.found` | `device` | A provider reports a device that the manager does not hold. |
| `ovos.iot.device.changed` | `device` | A field of the record changed, whatever caused it. |
| `ovos.iot.device.lost` | `device` | The device is gone. The manager no longer holds it. |

`device` is the full record. In `ovos.iot.device.lost`, it is the last one
known, with `online` set to `false`. The manager **MAY** combine changes
that affect only `readings`, and send the last values.

A notification reports a device, not a conversation. The manager originates
it and derives it from no request, so it emits it with no `session` and no
`destination`. A consumer **MUST NOT** conclude from its context who caused
the change or where. The place is the `site_id` of the device.

A consumer that keeps a copy subscribes to the notifications, and then
reads `ovos.iot.device.list` once. On `ovos.iot.ready` it discards its copy
and reads the list again.

### 4.4 Remote participants

The bus is not an authorization boundary (OVOS-MSG-1 §3.3). A layer-2
system decides which remote participant may use which topic. Reading and
control are on different topics, so it can grant
`ovos.iot.device.list`, `ovos.iot.device.get` and the notifications without
`ovos.iot.device.command`.

---

## 5. The provider contract

### 5.1 What a provider is

Two forms are usual:

- a **proxy for a platform** that already manages devices. The platform
  stays in charge: the provider mirrors its devices and passes commands on.
- a **native provider**, which finds and drives devices itself, for
  example with a network scan, a radio or a vendor's local protocol.

Providers are found through a named entry-point group. The name of the
group and the packaging follow the plugin convention of the assistant.

### 5.2 What the provider does

| The provider | When |
|--------------|------|
| reports a device as **found**, with its proxy | It sees a device that it has not reported, or that it last reported as lost. |
| reports a device as **changed** | Its state, its `online` or another field changed. |
| reports a device as **lost** | It does not see the device any more. |
| carries out a **command** on a proxy | The manager asks, with one capability and its absolute value. The provider reports the result: accepted, with the value used when it differs, or offline, or failed. |

A provider that scans decides how long a device can be silent before it is
lost. A provider that knows a device without seeing it, from a platform or
from its configuration, reports a silent device as changed, with `online`
set to `false`.

A provider:

- **MUST NOT** define a bus topic for its devices. Its devices are
  reached only through the manager.
- **MUST** convert to the types, names and units of §2 and §3.
- **MUST** accept `stop` while another command for the device runs.
- **MUST NOT** change the configuration of the platform it proxies. It
  operates the devices, and nothing more.
- **MUST NOT** put a password, a key or a token in a device record.

### 5.3 What the manager does

The manager:

- **MUST** start, and answer, with no provider installed.
- **MUST** keep working when a provider fails to load, raises an error or
  does not answer, and **MUST** bound its wait for a provider.
- **MUST** set `online` to `false` for the devices of a provider that
  stopped working.
- **MUST** emit `ovos.iot.ready` after it starts (§4.3).
- **MUST** check a command against the capabilities of the device, and
  the value against §3.1, before it asks the provider.
- **MUST** emit the notifications of §4.3 for the reports of a provider.
- **MAY** replace `name`, `aliases`, `site_id` and `site_aliases` with
  values that the deployer configured. A scan knows no area, so this is how
  a scanned device gets one.

---

## 6. The boundary with language

The manager and the providers know no language. They **MUST NOT** match a
spoken name to a device, turn the name of a colour into a value, or send
text to be spoken.

A pipeline plugin (OVOS-PIPELINE-1) does that work. It decides which
`device_id` values the user means. One matcher then gives the same
experience over every provider. The plugin:

- **MUST** decline an utterance when no device fits it, so that the next
  plugin can match.
- **MUST NOT** send a command during `match`.
- **MUST** derive a command with `forward` (OVOS-MSG-1 §5.1), so that a rule
  of the deployer can read the session and the speaker.
- **MUST NOT** activate a `scene` that the user did not name.

When the user names a place, the plugin compares the words with
`site_aliases` (§2.8, §7). A user who says "turn off the light" without a
place means the light nearby. When the session has a `site_id`, the plugin
**SHOULD** then look first at the devices with an equal `site_id`.

Of the devices that fit the words, the plugin **MUST** consider only those
that have the capability or the field that the user asked for. When none has
it, the plugin says so (§6.1). It **MUST NOT** send another capability in its
place, except `turn_off` for `stop` (§6.2). "Open the front door" does not
send `unlock` to a lock.

When several devices fit equally well and the user asked for one, the plugin
**SHOULD** ask which one.

### 6.1 What the plugin must understand

The set of capabilities is closed (§3.1) so that a plugin can know the
language for all of it. A pipeline plugin that controls devices **MUST**
understand the requests of this section, in every language that it supports.
How it matches them is its own choice. The plugin understands a request when
the usual phrases for it give a match with the intent name below. It supports
a language when it declares an intent in that language (OVOS-PIPELINE-1 §10).
A language that lacks a request is a defect of the plugin.

**Operating.** The plugin **MUST** understand a request for each capability:

| Capability | What a user can ask |
|------------|---------------------|
| `turn_on`, `turn_off` | "turn on the lamp", "activate movie time" for a `scene` |
| `change_brightness` | "set the lamp to 40 percent", "dim the lights", "full brightness" |
| `change_color` | "make the lamp blue" |
| `change_color_temperature` | "make the light warmer", "set it to 3000 kelvin" |
| `change_position` | "open the blinds", "close the gate", "blinds halfway" |
| `change_speed` | "fan to 50 percent", "faster" |
| `change_temperature` | "set the heater to 21 degrees", "two degrees warmer" |
| `change_volume` | "TV volume to 30", "turn the radio down" |
| `mute`, `unmute` | "mute the TV" |
| `lock`, `unlock` | "lock the front door" |
| `arm`, `disarm` | "arm the alarm system" |
| `stop` | §6.2 |
| `pause_playback`, `resume_playback` | "pause the TV" |
| `next_playback`, `previous_playback` | "next song on the radio" |

A capability whose value is a number **MUST** be understood as an exact value
and as more or less. One whose value is a percentage **MUST** also be
understood as the least and the most. The plugin converts a value that the
user gives in another unit.

**Asking.** The plugin **MUST** also understand these questions:

| Question | Example |
|----------|---------|
| the value of each state field of §3.1 | "how bright is the lamp?" |
| whether a state field has a given value | "is the front door locked?" |
| each quantity of the table in §3.2 | "what is the temperature in the bedroom?", "is the window open?" |
| how many devices have a given state or reading, and which | "how many lights are on?", "which windows are open?" |
| whether a device can be reached | "is the printer online?" |
| where a device is | "where is the desk lamp?" |

The plugin **SHOULD** answer for any other quantity that it has words for.

**Naming the devices.** Each request **MUST** work for one device by its
name, for the devices of a type or a standard name in a place, for those near
the user when the session has a `site_id`, and for all of them. A `scene` is
activated only by its name.

An operation that names no device, type or place, such as "a bit brighter",
is for the devices of the last command in the session. The plugin **MUST**
decline when there are none, or when they do not have the capability. It
**MUST** also decline these, because they belong to others:

- a question that names no device, type or place, such as "what is the
  temperature?".
- a request about playback, volume or muting that names no device.
- a request to turn off or stop an alarm, when only an `alarm_system` fits and
  the user did not use the words for one. It is about an alarm clock.

**Answering.** The plugin **MUST** tell the user when the device cannot do what
was asked, and when a command failed or got no answer for some or all of the
devices. It **SHOULD** give the reason of §4.1 in its own words. `cancelled`
is not a failure. When the value that the user asks for is not known, or the
device is not `online`, the plugin **MUST** say so, and **MUST NOT** give the
last value as the present one. When no device fits, it declines the utterance.

**Intent names.** The `skill_id` of a match **MUST** be the `pipeline_id` of
the plugin. The `intent_name` for an operation **MUST** be the name of the
capability, except that `stop` for a named device is `stop_device`. For a
question it **MUST** be `report_state`, `report_reading`, `count_devices`,
`list_devices` or `report_place`. A plugin that chooses the operation in its
handler, such as one that uses a language model, **MAY** use another name.

**Denying an operation.** A deployer denies an operation to a session with the
entry `<pipeline_id>:<capability>` in `session.blacklisted_intents`
(OVOS-PIPELINE-1 §5.4), once for each plugin that controls devices. For the
stop of a named device, the entry has `stop_device`. So that the denial holds:

- The plugin **MUST** check the entry for each capability before it sends it,
  also when the match had another name, and tell the user when it is denied.
- A brightness of 0 counts as `turn_off`.
- When the operation that the user asked for is denied, the plugin **MUST
  NOT** do another one in its place.

The list does not see what a `scene` does, does not tell one device from
another, and binds no other consumer. A rule that needs this belongs in the
manager (§1.1).

### 6.2 Stopping a device

A user can stop a device in three ways. The plugin **MUST** support each one
for the devices that have `stop`.

**The user names the device**: "stop the blinds", "stop all the machines".
The plugin sends `stop`, whoever started the device. When the user gave the
name of one device, and it has no `stop` but has `turn_off`, the plugin sends
`turn_off`. When a group has no `stop`, the plugin sends it to each member
that has it.

The match for a named device is `stop_device` (§6.1), because OVOS-STOP-1 §2
reserves `stop`. A deployment **SHOULD** place a stop stage that matches more
than "stop" and "stop everything" after this plugin, so that "stop the
vacuum" reaches it.

**The user says only "stop"**. The stop plugin of OVOS-STOP-1 decides what
the user means. A dispatch to this plugin makes it an active handler of the
session (OVOS-PIPELINE-1 §7.1), so it takes part in that decision:

- It answers `ovos.stop.ping` with `can_handle: true` when a device is still
  started by its last command in the session that started one, and with
  `false` otherwise.
- On `<pipeline_id>:stop` it sends `stop` to the devices of that command that
  are still started. When there is none, it sends nothing.

"Close the blinds" and then "stop" leaves the blinds half closed. A vacuum
that started an hour before goes on.

**The user says "stop everything"**. On `ovos.stop` the plugin sends `stop`
to every device that the session started and that is still started.

A device that has `stop` is **started** from the moment that it accepts a
`turn_on`, a `change_position`, a `change_speed` or a `resume_playback` from
the session. It is started no longer when it reports `active` as `false` afterwards, when
another session commands it, or when a time that the deployer sets is over.
The plugin keeps the started devices as OVOS-SESSION-2 §2.4 describes. A
device that a scene or a schedule moved was not started by the session.

The last two ways **MUST NOT** stop a device that the session did not start.
The manager and the providers do not act on `ovos.stop`, because the component
that sent the command does (OVOS-STOP-1 §5.3).

A spoken "stop" is not a safety function. A machine that can hurt a person
needs an emergency stop of its own.

---

## 7. Standard names

People give the same names to most places, devices and colours. This section
fixes a list of them, so that a common name works in every language that the
assistant speaks, also when the provider knows it in one language only.

### 7.1 The names

A standard name is an identifier, not a word that is spoken.

| Kind | Standard names |
|------|----------------|
| places | `attic`, `balcony`, `basement`, `bathroom`, `bedroom`, `childrens_room`, `closet`, `dining_room`, `entrance`, `factory_floor`, `garage`, `garden`, `hallway`, `kitchen`, `laundry_room`, `living_room`, `meeting_room`, `office`, `outside`, `stairs`, `storage_room`, `tent`, `terrace`, `vehicle`, `warehouse`, `workshop` |
| devices | each `device_type` of §2.4, and `bedside_lamp`, `ceiling_lamp`, `coffee_machine`, `desk_lamp`, `dishwasher`, `door`, `floor_lamp`, `fridge`, `lamp`, `motor`, `oven`, `phone`, `pump`, `speaker`, `thermometer`, `thermostat`, `valve`, `washing_machine`, `window` |
| quantities | each quantity in the table of §3.2 |
| colours | `blue`, `green`, `orange`, `pink`, `purple`, `red`, `turquoise`, `white`, `yellow` |

A standard name never appears as a value on the bus, except where §2.4 uses
it as a `device_type`. A `site_id` that looks like one is still opaque.

### 7.2 The words

A pipeline plugin that controls devices **MUST** have, for each standard name
and in every language that it supports, two resources of OVOS-INTENT-2 whose
base name is the standard name:

- a `.voc` with the words that a user can say, plural and inflected forms
  included;
- a `.dialog` with the words that are spoken.

The layout and parity rules of OVOS-INTENT-2 §2 apply to them, with the
plugin in the place of the skill. A language that lacks a name is a defect of
the plugin. The files **MAY** be core resources (OVOS-INTENT-2 §2.1), so that
several plugins share one set. A plugin that does not match with word lists
needs only the `.dialog`.

`kitchen.voc` holds "kitchen" in English and "cozinha" in Portuguese. The
words of `alarm_system` **MUST NOT** include a word that also means an alarm
clock.

### 7.3 Matching and speaking

The plugin compares names after the normalization of OVOS-INTENT-1 §2.
It compares places only with places, devices only with devices, and the same
for the other kinds.

1. The words of the user, in the language given to `match`, fit a name that
   people gave (§2.8), or stand for one or more standard names.
2. A place or a device has a standard name when one of its own names is a word
   for it in any language that the plugin supports. A device also has the
   standard name of its `device_type`, and the one that a name of it contains
   as whole words: "Kitchen window" is a `window`. The longest such word
   counts, and a name that contains two standard names gives neither.

A user who says "cozinha" then finds the place that the provider calls
"Kitchen". For a device, a name that people gave comes before a standard name.

The plugin speaks the word that the user said. When the user said none, and
one whole name of the place or device is a word for a standard name, the
plugin **SHOULD** speak the `.dialog` of that name. Otherwise it speaks the
name as it is.

The plugin **MUST NOT** offer a choice between two equal words. It adds the
place of each device. When that does not separate them, it says that it cannot
tell them apart, and sends no command.

---

## 8. Example (non-normative)

"Turn off the lights", said to a participant whose session has `site_id`
`kitchen`:

1. The pipeline plugin holds a copy of the devices (§4.3). It finds two of
   type `bulb` with `site_id` `kitchen`, and matches the utterance with the
   intent name `turn_off`.
2. Its handler sends `ovos.iot.device.command` with both `device_id` values
   and `turn_off`.
3. The answer has two results. The handler speaks.
4. The manager emits `ovos.iot.device.changed` for each lamp that was on.

A provider, with illustrative names:

```python
class AcmeProvider(DeviceProvider):
    def run(self):
        for lamp in self.scan():
            self.found(AcmeBulb(lamp))

class AcmeBulb(Bulb):
    capabilities = Bulb.capabilities + ["change_brightness"]

    def change_brightness(self, value):
        self.lamp.dim(value)
```

---

## 9. Conformance

### 9.1 A conforming device manager MUST

- answer each request exactly once, and keep to the two forms of a command
  answer (§4.1, §4.2).
- check a command before it asks a provider, and work out a `change` (§4.2,
  §5.3).
- keep the order of commands for a device, and let a `stop` pass the others
  (§4.2).
- give one result for each device, and carry the command out on the others
  when one fails (§4.2).
- emit `ovos.iot.ready` and the notifications of §4.3, with no `session` and
  no `destination`.
- keep the records of a device that several providers report, and link them
  when it knows they are one (§2.7).
- start and answer with no provider, bound its wait for a provider, and keep
  working when one fails (§5.3).
- set the devices of a provider that stopped to `online: false` (§5.3).
- never emit `null` in a record, translate a name or match one (§2.2, §2.8,
  §6).

### 9.2 A conforming device provider MUST

- have a name without `:`, and keep its identifiers stable (§2.3).
- report the most specific type, with the capabilities that the type
  requires and no capability outside §3.1 (§2.4, §3.1).
- convert to the units of §3, and give the `unit` of a number that has one
  (§3.2).
- report a `site_id` in lowercase and without whitespace, and never infer
  one (§2.5).
- list the members of a group (§2.6).
- list `stop` for a device that it can stop, and never for one that only has
  a state (§3.1).
- report found, changed and lost devices, and the result of each command
  with the value used (§4.2, §5.2).
- define no bus topic for its devices, and leave the configuration of its
  platform unchanged (§5.2).
- keep secrets out of a device record (§5.2).
- never emit `null`, translate a name or match one (§2.2, §2.8, §6).

### 9.3 A conforming consumer MUST

- decide from `capabilities`, and accept a `device_type` it does not know
  (§2.4).
- send exactly one of `value` and `change` when the capability has a value
  (§4.2).
- treat `device_id` and `site_id` as opaque, and never infer a `site_id`
  (§2.3, §2.5).
- treat linked records as one device, and never count or command a group
  together with its members (§2.6, §2.7).
- ignore fields and capabilities it does not know (§2.2, §3.1).
- take no cause and no place from the context of a notification (§4.3).
- bound its wait for an answer (§2.1).

### 9.4 A conforming pipeline plugin that controls devices MUST also

- understand a request for every capability and every question of §6.1, for
  each way to name the devices, in every language it supports.
- decline what belongs to others, and an utterance that no device fits (§6,
  §6.1).
- use the intent names of §6.1, check a denied operation before it sends a
  command, and do no other in its place (§6.1).
- send only the capability that the user asked for (§6).
- never give a last known value as the present one (§6.1).
- offer no choice between equal words (§7.3).
- tell the user when a device cannot do what was asked, or a command failed
  (§6.1).
- compare a spoken name with every name and alias, in any language (§2.8).
- have the resources of §7.2 for every standard name in every language it
  supports.
- send no command during `match`, and derive each one with `forward` (§6).
- activate a scene only when the user named it (§6).
- stop a device that the user names, and take part in the two ways to stop of
  OVOS-STOP-1 for the devices that the session started (§6.2).

---

## See also

- [OVOS-MSG-1](msg-1.md) §5.3: the `response` derivation.
- [OVOS-BRIDGE-1](bridge-1.md) §3.3: `site_id`.
- [OVOS-SESSION-1](session-1.md) §3.3: `site_id` in a session.
- [OVOS-PIPELINE-1](pipeline-1.md) §4: `match` and the handler.
- [OVOS-STOP-1](stop-1.md) §4, §5: the two ways to stop without a name.
- [OVOS-SESSION-2](session-2.md) §2.4: state that a plugin keeps.
- [OVOS-INTENT-2](intent-2.md) §2.3, §4.3: resource parity and `.voc`.
- [OVOS-OCP-1](ocp-1.md): playback.
- [appendix/divergences.md](appendix/divergences.md) §5.9: the mapping to
  implementations.
