[← APPENDIX.md](../APPENDIX.md) · Non-normative

## 12. OVOS-GUI-1 — consumers and contract inventory

This section lists every component that produces, serves or renders
the `gui.*` Messages of OVOS-GUI-1, and the topics that the reference
GUI service handles without a GUI-1 rule. It is the consumer list to
read before a change to a GUI-1 wire contract. Nothing here binds a
spec's conformance criteria. Product names are permitted here.

Method: `git grep` for the GUI topic strings and for `GUIInterface` in
each clone at `origin/dev`, and for skills in the working tree of each
skill clone, in December 2026. A repo that is not in the list does
not use a `gui.*` topic. The list is not a proof that no consumer
exists outside the OpenVoiceOS and TigreGotico organizations.

### 12.1 Roles

| Role (GUI-1) | Component | Repo | Contract surface it touches |
|---|---|---|---|
| Producer library | `GUIInterface` | `ovos-bus-client` (`apis/gui.py`) | Emits `gui.page.show`, `gui.value.set`, `gui.clear.namespace`, and the legacy `gui.page.delete`, `gui.page.delete.all`, `gui.event.send`, `mycroft.gui.screen.close`, `ovos.notification.api.*`. Sends `__from` and `__idle` in `data`. |
| Producer binding | `OVOSSkill.gui`, `OVOSAbstractApplication` | `ovos-workshop` | Builds a `GUIInterface` per skill. A change to the interface reaches every skill. |
| Producer | OCP audio plugin | `ovos-ocp-audio-plugin` (`ocp/gui.py`) | Uses `GUIInterface` for the player, search and playlist views. Uses `gui.show.*` and `gui.player.loader.clear`, which GUI-1 does not define. |
| Producer | PHAL system plugin | `ovos-PHAL-plugin-system` | `show_status_animation`, so `SYSTEM_status`. |
| Producer | Skills | 25 skill repos (12.2) | Mostly `show_text`, `show_image` and similar helpers, and `show_page` with a skill-owned QML page. |
| GUI service | `ovos-gui` | `ovos-gui` | `NamespaceManager`, per-session stacks, adapter fan-out. Also handles the topics in 12.3. |
| Adapter | AG-UI adapter | `ovos-gui-plugin-ag-ui` | The adapter contract (GUI-1 §6). |
| Adapter | Legacy Mycroft GUI adapter | `ovos-legacy-mycroft-gui-plugin` | Keeps the client socket framing. Branches `feat/ovos-shell-adapter` and `feat/session-id-contract` carry the session work. |
| Adapter | HTMX adapter | `pyhtmx-gui-client` (branch `feat/gui-adapter`, external maintainer) | The adapter contract. |
| Render client | Qt6 client | `mycroft-gui-qt6` (`import/guibusmessages.h`) | Speaks the backend socket protocol, not the bus. Its focus and interaction reports reach the service as `gui.page_gained_focus`, `gui.page_interaction` and `mycroft.events.triggered`. |
| Render client | Qt5 client, shell | `mycroft-gui-qt5`, `ovos-shell` | Same as Qt6. Qt5 is in disposal (roadmap). |
| Typed models | `gui/namespace.py` | `ovos-pydantic-models` | Pydantic shapes for GUI Messages. A wire change needs a model change. |
| Test tooling | GUI capture | `ovoscope` (`__init__.py`, `media.py`) | Records `gui.*` Messages in end-to-end skill tests. |
| Conformance | `test_gui1_conformance.py` | `ovos-test-harness` | Drives `GUIInterface` and `NamespaceManager` against the clauses. |
| Application-side client | API client | `ovos-gui-api-client` | A second producer implementation. PR #10 restores the player templates. |

### 12.2 Skills that call the GUI interface

Counted from `self.gui` and `gui.` references, outside tests, in the
working tree of each clone. "Template helpers" are calls such as
`show_text`, `show_image`, `show_weather`. "Own page" means
`show_page` with a skill-shipped page file; GUI-1 §3.2 treats a page
name without the `SYSTEM_` prefix as outside the specification.

| Skill | Template helpers | Own page |
|---|---|---|
| `ovos-skill-alerts` | no | yes |
| `ovos-skill-color-picker` | no | yes |
| `ovos-skill-date-time` | no | yes |
| `ovos-skill-homescreen` | no | yes |
| `ovos-skill-parrot` | no | yes |
| `ovos-skill-weather` | no | yes |
| `ovos-skill-wolfie` | yes | yes |
| `ovos-skill-camera`, `-confucius-quotes`, `-ddg`, `-dictation`, `-easter-eggs`, `-fuster-quotes`, `-ip`, `-iss-location`, `-laugh`, `-randomness`, `-wallpapers`, `-wikihow`, `-wikipedia`, `-word-of-the-day` | yes | no |
| `ovos-skill-boot-finished`, `-naptime`, `-screenshot` | other `gui.` calls only | no |

The six "own page" skills are the largest consumers of the legacy
page path. Under GUI-1 their pages are not dispatched as templates.
Each of them needs a template mapping, or a legacy-page decision (12.4),
before a service drops the legacy path.

### 12.3 Topics the reference service handles that GUI-1 does not mention

`ovos-gui` (`dev`) subscribes to or emits these topics. The text of
GUI-1 and `divergences.md` names none of them.

| Topic | Seen in | Observation |
|---|---|---|
| `gui.page.delete`, `gui.page.delete.all` | `ovos-bus-client` | Producer removal of single pages. Nearest GUI-1 rule: `gui.clear.namespace`. |
| `gui.event.send` | `ovos-bus-client`, `ovos-gui` | Producer to client event. Nearest GUI-1 rule: none (§7 covers only client to producer). |
| `gui.namespace.displayed`, `gui.namespace.removed` | `ovos-gui` | Service notifications of stack changes. The conformance suite already asserts `gui.namespace.removed`. |
| `gui.status.request`, `gui.status.request.response` | `ovos-gui` | Connection query. Nearest GUI-1 rule: §6.8 (Python-side aggregate, no topic). |
| `gui.brightness.*`, `gui.color_scheme.*`, `gui.config.*` | `ovos-gui` | Device display settings. Outside the template model. |
| `gui.widget.display`, `gui.widget.remove` | `ovos-gui` | A widget surface beside the page stack. |
| `mycroft.gui.screen.close`, `ovos.gui.screen.close` | `ovos-bus-client`, `ovos-gui` | A screen-close request. |
| `gui.show.*`, `gui.player.loader.clear` | `ovos-ocp-audio-plugin` | Player-view requests from the OCP plugin to a render client. |

### 12.4 Open contract questions

Each question changes a normative clause or adds one. A GUI-1 change
needs the approval of the specification owner (Miro) before it is
written, and each consumer in 12.1 for that topic is told first.

1. **Legacy pages.** A PR for a transitional legacy-page hook
   (architecture#297) was closed. Six skills in 12.2 and the legacy
   adapter still depend on non-`SYSTEM_` pages. Decide: a hook with a
   removal date, or a mapping of each page to a template.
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
   The session pages work (`ovos` card `t_357d610b`) and the legacy
   adapter branch `feat/session-id-contract` need review against §5.1
   and §5.2 before they merge. No clause change is proposed.

### 12.5 Conformance status

On `ovos-test-harness` `origin/dev`, `test_gui1_conformance.py` covers
the producer wire shapes and the service contract (see its
`docs/coverage.md`). The clause ledger lists 81 GUI-1 rows, all with
status `todo` at that commit; PR ovos-test-harness#122 (draft) fills
the rows from the batch judge. Adapter clauses (§6, §7) are not bus
observable; an adapter test needs a recording adapter, as in
`TestSec32ServiceTemplateGate`. A ledger row becomes `tested` only
when a mutant of the implementation turns its test red.
