[← APPENDIX.md](../APPENDIX.md) · Non-normative

## 12. OVOS-GUI-1 — consumers and contract inventory

This section lists the components that produce, serve or render the
`gui.*` Messages of [OVOS-GUI-1](../gui-1.md), and the GUI topics in use
that GUI-1 does not define. It is the consumer list to read before a
change to a GUI-1 wire contract. Nothing here binds a spec's conformance
criteria. Product names are permitted here.

Method: `git grep` for the GUI topic strings, `GUIInterface`,
`GUIExtension` and `self.gui` in the source files of each repo of the
OpenVoiceOS and TigreGotico organizations that is not archived, at
`origin/dev`, or at the default branch where a repo has no `dev`. Tests,
examples and documentation do not count as use. The OS image, kernel and
dataset repos were not searched. An archived repo is in the list only
when a maintained component replaces it or still speaks its protocol,
and it is marked "archived". The list is not a proof that no consumer
exists outside these two organizations.

### 12.1 Roles

| Role (GUI-1) | Component | Repo | Contract surface it touches |
|---|---|---|---|
| Producer library | `GUIInterface` | `ovos-bus-client` (`apis/gui.py`) | Emits `gui.page.show`, `gui.value.set`, `gui.clear.namespace`, and the topics outside GUI-1 `gui.page.delete`, `gui.page.delete.all`, `gui.event.send`, `mycroft.gui.screen.close`, `ovos.notification.api.*`. The `gui.*` topics carry the namespace as `context.skill_id` and as the predecessor `data.__from`, and `gui.page.show` carries the persistence as `persist` and as the predecessor `__idle`. |
| Producer library | API client | `ovos-gui-api-client` | A second producer implementation. Emits the same page, value and event topics, but `ovos.gui.screen.close` where `GUIInterface` emits `mycroft.gui.screen.close`. |
| Producer binding | `OVOSSkill.gui`, `OVOSAbstractApplication` | `ovos-workshop` | Builds a `GUIInterface` per skill. A change to the interface reaches every skill. |
| Producer | OVOS Common Playback (OCP) audio plugin | `ovos-ocp-audio-plugin` (`ocp/gui.py`) | Uses `GUIInterface` for the player, search and playlist views, with its own pages. Sends `ocp.gui.*` events inside `gui.event.send`, and `ovos.notification.api.*` for a playback error. Uses the `gui.player.media.service.*` topics (12.3). |
| Producer | System plugin of the hardware layer (PHAL) | `ovos-PHAL-plugin-system` | `show_status_animation` and `show_loading_animation`. |
| Producer | Skills | 24 skill repos, one of them archived (12.2) | Template helpers such as `show_text` and `show_image`, and `show_page` with a skill-owned page. |
| Producer and plugin base classes | `GUIExtension`, `AbstractGUIPlugin` | `ovos-plugin-manager` (`templates/gui.py`) | `GUIExtension` subscribes to `mycroft.gui.screen.close` and emits `gui.clear.namespace` with `data.__from` and no `context`. No repo in this list loads a `GUIExtension`. `AbstractGUIPlugin` is the base class of the adapters (GUI-1 §6). |
| GUI service | `ovos-gui` | `ovos-gui` | `NamespaceManager`, per-session stacks, adapter fan-out. Also handles the topics in 12.3.1. |
| Connectivity query | `is_gui_connected` | `ovos-utils` (`gui.py`) | Emits `gui.status.request` and waits for `gui.status.request.response`. Called by `ovos-bus-client` and `ovos-core`. |
| Connectivity listener | `SkillManager` | `ovos-core` (`skill_manager.py`) | Subscribes to `mycroft.gui.available` and `mycroft.gui.unavailable` (12.3.3). |
| Adapter | AG-UI adapter | `ovos-gui-plugin-ag-ui` | The adapter contract (GUI-1 §6). |
| Adapter | Legacy Mycroft GUI adapter | `ovos-legacy-mycroft-gui-plugin` | The adapter contract, and the client socket framing. Translates client reports into the bus topics `gui.page_gained_focus`, `gui.page_interaction` and `<namespace>.<event>`. Its home screen subscribes to `gui.player.media.service.sync.status` and `ovos.notification.update_*`. Branch `feat/session-id-contract` changes its session routing. |
| Adapter | HTMX adapter | `pyhtmx-gui-client` (branch `feat/gui-adapter`, external maintainer) | The adapter contract. |
| Render client | Qt6 client | `mycroft-gui-qt6` (`import/`) | Opens two sockets. On the client socket of the legacy adapter it speaks the backend protocol and reports focus and interaction as `mycroft.events.triggered`. On the core bus it emits and reads `mycroft.gui.*`, `gui.player.media.service.*` and the device topics of 12.3.3 (`mycroftcontroller.cpp`, `shellfeaturecontroller.cpp`). |
| Render client | Qt5 client, shell | `mycroft-gui-qt5`, `ovos-shell` (both archived) | The predecessors of the Qt6 client. |
| Render client | HTMX client | `pyhtmx-gui-client` (branch `main`) | Speaks the client socket protocol of the legacy adapter. Its repo holds an example skill with its own pages. |
| Render client | `ovos-gui-debug-tui` | `ovos-gui` (`tui.py`) | A debug client of the same socket. |
| Typed models | `gui/` package | `ovos-pydantic-models` | Pydantic shapes for GUI Messages. A wire change needs a model change. |
| Test tooling | `GUICaptureSession` | `ovoscope` (`__init__.py`) | Records `gui.*` and `mycroft.gui.*` Messages in end-to-end skill tests. |
| Bus tooling | Log filter | `ovos-messagebus` | Names `gui.status.request` in the default of its log filter. No GUI behavior. |
| Conformance | `test_gui1_conformance.py` | `ovos-test-harness` | Drives `GUIInterface` and `NamespaceManager` against the clauses. |

### 12.2 Skills that use the GUI interface

"Template helper" means a `GUIInterface` call that shows a `SYSTEM_`
page, such as `show_text`, `show_image` or `show_face`. "Notification"
means `show_notification`, which emits `ovos.notification.api.set` and
shows no page. "Own page" means `show_page` with a page name of the
skill. GUI-1 §3.2 treats a page name without the `SYSTEM_` prefix as
outside the specification.

| Skill | Template helper | Notification | Own page |
|---|---|---|---|
| `ovos-skill-alerts` | no | yes | yes |
| `ovos-skill-color-picker` | no | no | yes |
| `ovos-skill-date-time` | no | no | yes |
| `ovos-skill-homescreen` (archived) | no | no | yes |
| `ovos-skill-parrot` | no | no | yes |
| `ovos-skill-weather` | no | no | yes |
| `ovos-skill-wolfie` | yes | no | yes |
| `ovos-skill-camera`, `-confucius-quotes`, `-ddg`, `-dictation`, `-easter-eggs`, `-fuster-quotes`, `-ip`, `-iss-location`, `-laugh`, `-naptime`, `-randomness`, `-speedtest`, `-wallpapers`, `-wikihow`, `-wikipedia`, `-word-of-the-day` | yes | no | no |
| `ovos-skill-screenshot` | no | yes | no |
| `ovos-skill-boot-finished` | no | no | no |

`ovos-skill-boot-finished` is a listener, not a producer. It makes no
`GUIInterface` call and subscribes to `mycroft.gui.available`.

The seven "own page" skills, six of them maintained, are the largest
consumers of the legacy page path. Under GUI-1 their pages are not
dispatched as templates. `ovos-gui` passes such a page to the adapter
hook `on_legacy_page`, which GUI-1 does not define. No adapter in 12.1
implements that hook on its default branch, so these pages are not
displayed there. The legacy adapter implements it on
`feat/session-id-contract`. Each maintained skill needs a mapping to a
template of GUI-1 §3.4, or a legacy-page decision (12.4). The OCP audio
plugin (12.1) also shows its own pages.

### 12.3 GUI topics that GUI-1 does not define

The text of GUI-1 and [divergences.md](divergences.md) names none of the
topics in this section. Predecessor topics that `divergences.md` maps to
a GUI-1 topic, such as `gui.page_gained_focus`, `gui.page_interaction`
and `ovos.notification.api.set`, are not repeated here.

The tables separate the topics that the runtime code of `ovos-gui`
subscribes to or emits from the topics that only other components use.
A name in the `GUIMessageType` enumeration of `ovos-gui`
(`message_types.py`) is a declaration: no runtime code of the service
reads that enumeration.

#### 12.3.1 Topics the service handles

| Topic | Service role | Other components | Observation |
|---|---|---|---|
| `gui.status.request` | subscribes | Emitted by `ovos-utils`. | Connection query. Nearest GUI-1 rule: §6.8, which names no topic. |
| `gui.status.request.response` | emits | Read by `ovos-utils`. | The reply, with `connected`. |
| `gui.namespace.displayed` | emits | No subscriber found. | Names the namespace on top. Sent after an activation, and after each removal request that leaves a namespace on the stack. |
| `gui.namespace.removed` | emits | No subscriber found. The conformance suite asserts it. | Names the namespace that left the stack. |
| `mycroft.gui.screen.close` | subscribes | Emitted by `ovos-bus-client` and `mycroft-gui-qt6`. `GUIExtension` in `ovos-plugin-manager` also subscribes. | With a `skill_id`, removes that namespace. Without one, removes the namespace on top. |

#### 12.3.2 Topics with a producer and no service handler

`ovos-gui` has no subscription for these topics. A producer that emits
one gets no effect from the service.

| Topic | Emitted by | Observation |
|---|---|---|
| `gui.page.delete`, `gui.page.delete.all` | `ovos-bus-client`, `ovos-gui-api-client` | Producer removal of single pages. Nearest GUI-1 rule: `gui.clear.namespace`. |
| `gui.event.send` | `ovos-bus-client`, `ovos-gui-api-client` | Producer to client event. Nearest GUI-1 rule: none (§7 covers only client to producer). The OCP plugin sends `ocp.gui.show.*` and `ocp.gui.player.loader.clear` as the `event_name` of this Message. They are not topics. No subscriber found. |
| `ovos.gui.screen.close` | `ovos-gui-api-client` | A screen-close request under a different name from the one the service reads. |

#### 12.3.3 Topics that do not pass through the service

| Topic | Used by | Observation |
|---|---|---|
| `gui.player.media.service.*` | `ovos-ocp-audio-plugin` and `mycroft-gui-qt6` emit and read. The legacy adapter subscribes to `.sync.status`. | Media player control and state. |
| `mycroft.gui.connected`, `mycroft.gui.port` | `mycroft-gui-qt6` announces itself, and the legacy adapter answers with the port of its client socket. | Client discovery of the legacy adapter. |
| `mycroft.gui.available`, `mycroft.gui.unavailable` | `ovos-core` subscribes to both, `ovos-skill-boot-finished` to the first. | No emitter found. |
| `ovos.gui.show.active.timers`, `ovos.gui.show.active.alarms` | Emitted by `mycroft-gui-qt6`. `ovos-skill-alerts` subscribes. | Home-screen widget requests. |
| `gui.brightness.*`, `gui.color_scheme.*`, `gui.config.*`, `gui.notification.*`, `gui.widget.*` | `mycroft-gui-qt6` emits most of the set and get requests, and reads the replies, `gui.notification.set` and `gui.widget.display`. | Device display settings, notifications and widgets. No component on the other side of these topics was found. |

### 12.4 Open contract questions

An answer can change a normative clause or add one. A GUI-1 change
needs the approval of the specification owner before it is written, and
each consumer in 12.1 for that topic is told first.

1. **Legacy pages.** A PR for a transitional legacy-page hook
   (architecture#297) was closed. The own-page skills in 12.2 depend
   on non-`SYSTEM_` pages. Decide: a hook with a removal date, or a
   mapping of each page to a template.
2. **`gui.event.send`.** Decide: add a service-to-client event leg to
   §7, or leave it adapter-internal.
3. **`gui.page.delete`, `gui.page.delete.all`.** Decide: map to
   `gui.clear.namespace` in `divergences.md`, or define them.
4. **`gui.namespace.displayed` and `.removed`.** The harness asserts
   `.removed` already. Decide: specify both as service notifications,
   or take the assertion out.
5. **Device settings and widgets** (`gui.brightness.*`,
   `gui.color_scheme.*`, `gui.config.*`, `gui.widget.*`). Decide: out
   of scope of GUI-1 (listed in §8.6 non-goals), or a companion spec.
6. **Session behavior of adapters.** GUI-1 §5.1 fixes the routing key.
   The legacy adapter branch `feat/session-id-contract` needs review
   against §5.1 and §5.2 before it merges. No clause change is proposed.

### 12.5 Conformance status

On `ovos-test-harness` `origin/dev`, `test_gui1_conformance.py` covers
the producer wire shapes and the service contract (see its
`docs/coverage.md`). The clause ledger lists 81 GUI-1 rows, all with
status `todo`. The draft PR ovos-test-harness#122 fills most of them.
Most adapter clauses (§6) are not observable on the bus. A test for one
needs a recording adapter, as in `TestSec32ServiceTemplateGate`. The
interaction event of §7.2 is a bus Message, and its test in the suite is
a skip.
