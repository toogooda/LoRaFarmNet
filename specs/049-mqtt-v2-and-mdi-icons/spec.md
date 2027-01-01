# Feature Specification 049: Home Assistant MQTT Auto-Discovery v2 & Material Design Icons (MDI) Migration

**Linked GitHub Issue:** [toogooda/LoRaFarmNet#59](https://github.com/toogooda/LoRaFarmNet/issues/59)  
**Target Repos & Branches:**
- `Gateway/LoRaNetGateway` — Branch: `049-mqtt-v2-and-mdi-icons` → PR to `master` (subsequent release `v1.12.0`)
- `LoRaFarmNet` (`templates/`) — Branch: `049-templates-mqtt-v2-and-mdi` → PR to `master` *(Rule #1; opt-in)*

**Out of Scope / Read-Only:** `Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`, all `Nodes/*`  
**Status:** Approved

---

## 1. Summary & Goals

Following Issue #55 (Device Type Sync), syncing templates onto Gateways exposed two gaps in how entities are described and published to Home Assistant:
1. Several `.typ` templates had stale/wrong `<mqttcat>` or `<euom>` values (e.g. `STMWaterTankLevel.typ` had `Tank Level` and `Solar Voltage` set to `Ignore`; `Super Cap Volts` used `battery` with `V`; `RSSI`/`SNR` used lowercase `db` or empty units), while `MQTTHelper.cpp` omitted `state_class`, `suggested_display_precision`, `entity_category`, `enum` options, and `device` metadata — causing generic numbers to graph as status bars, HA 2025.6+ voltages to truncate to `0` decimal places, and technical metrics to clutter main HA sensor cards.
2. `Entity::uom[3]` was only 2 characters + NUL with unchecked `strcpy`, overflowing PSRAM on 3+ byte units (`dBm`, `kWh`, `°C`, `days`).
3. FontAwesome Free had limited farm/IoT icons and hosted Kit pageview caps, and couldn't map directly to Home Assistant's native Material Design Icons (`mdi:...`).

This spec delivers:
- **Home Assistant MQTT Auto-Discovery v2** (`enum` from highlights, `state_class`, `suggested_display_precision`, `entity_category: "diagnostic"`, empty-UOM omission, friendly display names, rich `device` info with clickable `configuration_url`, and `uom[12]` overflow fix).
- **Clean migration to Material Design Icons (`@mdi/font`, Apache 2.0)** across the entire Gateway Web UI, visual clickable icon pickers, `categories.json`, and all 8 enabled `.typ` templates — one icon name (`mdi:...`) shared verbatim between Gateway and Home Assistant.
- **Safe rollout via `minfw: "1.12.0"`** so existing `v1.11.0` field Gateways prompt to OTA-upgrade firmware first and then automatically post-OTA sync the new MDI + MQTT v2 templates on reboot.

---

## 2. Confirmed Design Decisions (From Discussion `I1–I7`, `M1–M3`)

| Ref | Decision |
|---|---|
| **I1** | Any non-`Ignore` entity with `showStatus == true` (**Show Status instead of Value**) and highlights automatically registers in HA as `"device_class": "enum"` with `"options"` built from its deduplicated highlight names (omitting `unit_of_measurement` and `state_class`), and publishes the matched highlight name (or `"unknown"` if unmatched). |
| **I2** | Water tank level in `mm` uses `device_class: "distance"`, `unit_of_measurement: "mm"`, `state_class: "measurement"`, `suggested_display_precision: 0`, and icon `mdi:waves`. |
| **I3** | Per-entity **Diagnostic** flag (`<mqttdiag>1</mqttdiag>`) splits HA entities cleanly into **Sensors** (default, omitted `entity_category`), **Diagnostic** (`"entity_category": "diagnostic"`), and **`Ignore`** (not sent to HA). Only `DT` and `RI` are `Ignore`; technical/internal metrics (`RSSI`, `SNR`, `MI`, `MR`, `Sensor Fault`, `NodeVoltage`, `Uptime`, `MPPT Mode`, `Error Code`, `Routing`, `Number Routed`, `Visible Nodes`, internal `Temp`/`Humidity`) go in **Diagnostic**. |
| **I4** | Widen `Entity::uom` from `char[3]` to `char[12]` with bounded `strncpy`; stop `/entity` `mqttcat` selection from overwriting non-empty UOMs; expand `/entity` device class dropdown; omit `"unit_of_measurement"` in HA JSON when empty; standardize template UOM casing (`dBm`, `dB`, `°C`, `d`, `mm`, `V`, `A`, `W`, `Wh`, `kWh`, `%`). |
| **I5** | Keep `SM` (sleep mins) internal-only (no `SM` entity added to templates; Gateway continues using it internally for Overdue Node checks). |
| **I6** | Skip hardcoded `binary_sensor` handling — all 2-state and multi-state switches (`Open/Closed`, `Up/Down`, `In/Out`, `Hot/Cold`, `P1/S1/S2`, `Reed`, `Gate Status`, `Sensor Fault`, `Message Reason`, etc.) work dynamically from **Show Status instead of Value** + Highlights → HA `enum`. On `/entity`, checking **Show Status instead of Value** disables numeric MQTT options (`MQTT Device Class`, `State Class`, `Decimals`) while keeping Send/Ignore and Diagnostic controls enabled. |
| **I7** | Clean switch from FontAwesome Kit to Material Design Icons (`@mdi/font`, Apache 2.0, commercial-safe) across all 90 signed-off icons (32 coded Gateway UI icons + 58 configurable Category/Entity/Highlight icons in `categories.json` & `.typ`). Widen icon buffers to `char[36]`, pass `<eicon>` directly as HA `"icon"`, and add a **clickable visual MDI icon grid picker** + text input + live preview + Pictogrammers catalog link on `/entity`, `/highlight`, and `/settings?view=add_category`. |
| **M1** | Per-entity `suggested_display_precision` (`<mqttdp>`) and `state_class` (`<mqttsc>`) stored in `.typ` & `Entity` and editable on `/entity` (passed to HA discovery so customers can still override in HA UI). Approved DPs tabled in §5. |
| **M2** | Preserve spaces in HA display `"name"` (`"Tank Level"` instead of `"Tank_Level"`) while keeping existing sanitized `unique_id` and MQTT topics unchanged so HA history/dashboards remain intact. Add `model`, `hw_version`, and `configuration_url` (`http://<gateway_ip>/device?deviceid=<mac>`) to HA `"device"` metadata. |
| **M3** | Device Type Sync treats `.typ` files as the single source of truth for MQTT settings (no 3-way preservation on MQTT fields). |

---

## 3. Gateway Firmware Architecture (`Gateway/LoRaNetGateway`)

### 3.1 Data Model Changes (`Entity.h`, `Entity.cpp`, `Highlight.h`, `FarmNetwork.h`)
- **`Entity.h` / `Entity.cpp`:**
  - `char entityIcon[36]` (default `"mdi:help"`), bounded `strncpy` + automatic normalization in `setEntityIcon()` (prepends `"mdi:"` if non-empty and missing `"mdi:"` prefix).
  - `char uom[12]` (was `char uom[3]`), bounded `strncpy` in `setUom()`.
  - `char _mqttCat[28]` (was `char[20]`, fits longest HA device classes like `atmospheric_pressure` / `volume_flow_rate`).
  - `bool _mqttDiag = false;` (`getMQTTDiag()` / `setMQTTDiag(bool)`).
  - `char _mqttStateClass[20] = "measurement";` (`getMQTTStateClass()` / `setMQTTStateClass(const char*)`, accepts `""`, `"measurement"`, `"total"`, `"total_increasing"`).
  - `int8_t _mqttDecimals = -1;` (`getMQTTDecimals()` / `setMQTTDecimals(int8_t)`, `-1` = unset/omit, `0..4` = explicit `suggested_display_precision`).
- **`Highlight.h`:**
  - `char _icon[36]` (was `char[5]`), bounded `strncpy` + `"mdi:"` prefix normalization in `setIcon()`.
- **`FarmNetwork.h` / `FarmNetwork.cpp`:**
  - `DeviceCategory::icon[36]` (was `char[5]`), bounded `strncpy` in constructor and `addCategory()`.
  - Update default hardcoded categories in `SDHelper.h::loadCategories()` (when `categories.dat` is absent) to use the signed-off MDI category icons (`mdi:puzzle-outline`, `mdi:waves`, `mdi:solar-power-variant`, `mdi:motion-sensor`, `mdi:gate`, `mdi:fence-electric`, `mdi:alarm-light`, `mdi:radio-tower`, `mdi:water-pump`, `mdi:door-closed`).

### 3.2 Persistence & Template Parsing (`SDHelper.h`, `DeviceTypeSyncHelper.h`)
- Widen XML value scratch buffers (`xmlVal`) in `SDHelper.h` (`loadCategories`, `loadNetwork`, `loadTemplate`) from `41` to `64` bytes and `tmpEIcon`/`tmpEUom`/`tmpEMQTTCat` to match new field sizes.
- Add XML tags inside `<entity>...</entity>` across `saveNetwork()`, `proccessItem()`, `proccessTemplate()`, `saveTemplateFromDevice()`, and `DeviceTypeSyncHelper::reapplyTemplateToDevice()`:
  - `<mqttdiag>0|1</mqttdiag>` (default `0` if absent in older files)
  - `<mqttsc>measurement|total|total_increasing|</mqttsc>` (default `measurement` if absent)
  - `<mqttdp>-1|0|1|2|3|4</mqttdp>` (default `-1` if absent)
- Also emit `<hicon>` inside `<highlight>` in `saveTemplateFromDevice()` so templates exported via the Create Template wizard preserve per-highlight icons cleanly.
- Update `DeviceTypeSyncHelper.h` category sync (`applyStagedOnMainLoop`) to compare/copy the widened `char[36]` category `icon`.

### 3.3 Home Assistant MQTT Auto-Discovery v2 (`MQTTHelper.h`, `MQTTHelper.cpp`, `SensorValue.cpp`)
- Bump `PubSubClient::setBufferSize(1536)` (up from `1024`) to ensure large `enum` discovery payloads + full `device` metadata never truncate.
- **`registerDevice(Device *d)` & `registerEntity(...)`:**
  - Skip entity if `strcmp(e->getMQTTCat(), "Ignore") == 0`.
  - Keep existing `unique_id` (`<port><UID>_<safeName>`) and topics (`homeassistant/sensor/<UID>/<safeName>/{config,state,status}`) **100% unchanged** for zero-breakage HA history continuity.
  - Set friendly `"name"` to `e->getEntityName()` (JSON-escaped, spaces preserved, e.g. `"Tank Level"` instead of `"Tank_Level"`).
  - Include `"icon": "<e->getEntityIcon()>"` whenever `e->getEntityIcon()` starts with `"mdi:"`.
  - Include `"entity_category": "diagnostic"` when `e->getMQTTDiag()` is `true`.
  - **Enum branch (`e->getShowStatus() && e->getFirstHighlightRule() != nullptr`):**
    - Set `"device_class": "enum"`.
    - Populate `"options": [...]` from deduplicated `HighlightRule::getName()` entries.
    - Omit `"unit_of_measurement"`, `"state_class"`, and `"suggested_display_precision"`.
  - **Numeric branch (`!e->getShowStatus()`):**
    - If `devClass` is non-empty, set `"device_class": "<devClass>"`.
    - If `e->getUom()` is non-empty, set `"unit_of_measurement": "<uom>"` (omit when empty).
    - If `e->getMQTTStateClass()` is non-empty, set `"state_class": "<sc>"` (defaults to `"measurement"` so even generic/unitless numeric sensors draw line charts and record Long-Term Statistics).
    - If `e->getMQTTDecimals() >= 0`, set `"suggested_display_precision": <dp>`.
  - **Rich `"device"` object:**
    - `identifiers: ["<UID>"]`, `name: "<d->getName()>"`, `manufacturer: "IOTOnFarm"`.
    - Look up `DT` port → `DeviceTypeDefinition` & `DeviceCategory` to add `"model"` (e.g. `"Water Tank Level v1.6"` or category name) and `"hw_version"` (e.g. `"v1.6"`).
    - When `WiFi.status() == WL_CONNECTED`, add `"configuration_url": "http://<WiFi.localIP()>/device?deviceid=<lowercase_uid>"`.
  - **`AveDelta` child sensor (when `e->getSendAveDelta()` and numeric):**
    - Same `device_class`, `unit_of_measurement`, `icon`, `state_class: "measurement"`, `suggested_display_precision: 1`, and `entity_category` (if diagnostic).
- **`sendMQTTValue(...)`:**
  - If `e->getShowStatus() && e->getFirstHighlightRule() != nullptr`:
    - Publish `e->getEntityValue().hasStatus && e->getEntityValue().status[0] ? e->getEntityValue().status : "unknown"`.
  - Else (numeric):
    - Publish numeric `%.2f` (as today; HA rounds display cleanly per `suggested_display_precision` while preserving full precision in statistics).

### 3.4 Material Design Icons & Visual Picker UI (`WebHelper.h`, `HomePageChunkedResponse.cpp`, `DevicePageChunkedResponse.cpp`)
- **`sendPageHeader()`:** Replace `<script src='https://kit.fontawesome.com/a831f60393.js' ...>` with:
  ```html
  <link href='https://cdn.jsdelivr.net/npm/@mdi/font@7.4.47/css/materialdesignicons.min.css' rel='stylesheet'>
  ```
  Plus lightweight CSS for `.mdi-spin` (replaces `fa-spin`) and `.mdi-picker-grid` tile styling.
- **Helper `mdiClass(const char* icon)`:** Strips optional leading `"mdi:"` and outputs `mdi-<name>` (falls back to `mdi-help` if empty).
- **Replace all 32 Gateway UI icons** across `WebHelper.h`, `HomePageChunkedResponse.cpp`, and `DevicePageChunkedResponse.cpp` per signed-off `mdi_icon_signoff.html` (preserving `TEST BUILD` navbar badge text for `test_gateway_harness.py` compatibility).
- **Visual Clickable MDI Icon Picker** on `/entity`, `/highlight`, and `/settings?view=add_category`:
  - Text input showing `mdi:...` (accepts either `waves` or `mdi:waves`), live `<i class="mdi mdi-...">` preview updating on keystroke, link to `https://pictogrammers.com/library/mdi/`, and a collapsible/inline **clickable icon grid** of our curated ~45 LoRaFarmNet MDI icons (clicking any tile populates the input and updates the live preview immediately).
- **`/device?deviceid=` MQTT Badge (`DevicePageChunkedResponse.cpp`):**
  - Display a blue **`MQTT`** badge (`bg-primary`, showing `MQTT (Diag)` when Diagnostic is enabled) immediately to the left of the grey `Order: N` / amber `Order: N (Duplicate)` badge on every entity not set to `Ignore`, so you can see at a glance which entities publish to Home Assistant.
- **`/entity` MQTT Controls (`WebHelper.h`):**
  - Keep **Show Status instead of Value** checkbox (`showstatus`).
  - Add **Send to MQTT** vs **Ignore** handling, **Diagnostic (`entity_category: diagnostic`)** checkbox (`mqttdiag`), expanded **MQTT Device Class** dropdown (adding `distance`, `duration`, `volume`, `volume_storage`, `water`, `volume_flow_rate`, `moisture`, `atmospheric_pressure`, `aqi`, `power_factor`, `speed`, `weight`, etc.), **State Class** dropdown (`measurement`, `total`, `total_increasing`, `None`), and **Display Decimals** selector (`Auto`, `0`, `1`, `2`, `3`).
  - When **Show Status instead of Value** is checked, disable (grey out) the numeric **MQTT Device Class**, **State Class**, and **Display Decimals** inputs with helper text *"Status / Enum mode — options are populated automatically from Highlights"*, while keeping **Send/Ignore** and **Diagnostic** enabled.
  - Changing `MQTT Device Class` only auto-fills `UOM` when `UOM` is currently empty.

---

## 4. Template & Category Updates (`LoRaFarmNet/templates/`)

All 8 enabled templates (`Custom.typ`, `TankLevel1_6.typ`, `TankLevel1_3.typ`, `VictronSmartSolar1_3.typ`, `GateController8_0.typ`, `Router1_6.typ`, `STMWaterTankLevel.typ`, `STMRepeaterNode.typ`), `categories.json`, and `manifest.json` will be updated on branch `049-templates-mqtt-v2-and-mdi` (PR to `toogooda/LoRaFarmNet` `master`):

- **`categories.json`:** Replace all 10 category icons with signed-off MDI icons (`mdi:puzzle-outline`, `mdi:waves`, `mdi:solar-power-variant`, `mdi:motion-sensor`, `mdi:gate`, `mdi:fence-electric`, `mdi:alarm-light`, `mdi:radio-tower`, `mdi:water-pump`, `mdi:door-closed`).
- **`manifest.json` & `.typ` `<header>`:** Bump `minfw` to **`1.12.0`** on updated templates so `v1.11.0` Gateways prompt for firmware OTA first and then auto-sync into MDI + MQTT v2 cleanly on reboot.
- **Per-Template Entity Icons, Highlights, UOMs, and MQTT v2 Settings:**
  - Apply all signed-off MDI `<eicon>` and `<hicon>` values (including `mdi:waves` for Water Tank, `mdi:battery-charging-medium` for Super Cap / Node / Internal Voltage, 4 distinct `GS` Gate Status icons `mdi:gate`, `mdi:gate-arrow-right`, `mdi:gate-open`, `mdi:gate-arrow-left`, and all `MR` highlight icons).
  - Fix all previously `Ignore`/mismatched entities (`STMWaterTankLevel` `AD` Tank Level → `distance`/`mm`/`0` DP, `SV` Solar Voltage → `voltage`/`V`/`2` DP, `SC` Super Cap Volts → `voltage` instead of `battery`, `S1`/`S2`/`P1` switches enabled as `showStatus=1` enums, `ER` Sensor Fault enabled as Diagnostic enum, `STMRepeaterNode` `SC`/`SV` fixed, `GateController8_0` `SV`/`SA` typed as `voltage`/`current`, `VictronSmartSolar1_3` `HS` Uptime → `duration`/`d`/`total_increasing`/`0` DP, `RS`/`NR` UOMs standardized to `dBm`/`dB`, `IT` standardized to `°C` / `1` DP, `IH` to `%` / `1` DP).

---

## 5. Approved Numeric Entity Precision & Classification Table

| Entity (Port) | Templates | `mqttcat` | `uom` | `mqttsc` | `mqttdp` | `mqttdiag` |
|---|---|---|---|---|---|---|
| Tank Level (`P2`, `AD`) | Tank 1.3, 1.6, STM Tank | `distance` | `mm` | `measurement` | `0` | `0` |
| Voltages (`IV`, `SC`, `SV`, `P3`, `V_`, `VV`) | All nodes | `voltage` | `V` | `measurement` | `2` | `0` *(Victron `IV`: `1`)* |
| Currents / Amps (`I_`, `IL`, `SA`) | Victron, Gate | `current` | `A` | `measurement` | `2` | `0` |
| Solar Power (`PV`) | Victron | `power` | `W` | `measurement` | `1` | `0` |
| Max Power Today / Yest. (`HL`, `HN`) | Victron | `power` | `W` | `measurement` | `0` | `0` |
| Yield Today (`HK`) | Victron | `energy` | `Wh` | `total_increasing` | `0` | `0` |
| Yield Yesterday (`HM`) | Victron | `energy` | `Wh` | `total` | `0` | `0` |
| Solar Total (`HJ`) | Victron | `energy` | `kWh` | `total_increasing` | `2` | `0` |
| Temperature (`IT`) | Tank 1.3, Victron | `temperature` | `°C` | `measurement` | `1` | `1` |
| Humidity (`IH`) | Tank 1.3, Victron | `humidity` | `%` | `measurement` | `1` | `1` |
| Uptime (`HS`) | Victron | `duration` | `d` | `total_increasing` | `0` | `1` |
| Last Remote (`FR`) | Gate | *(generic)* | *(none)* | `measurement` | `0` | `0` |
| Number Routed / Visible Nodes (`RN`, `PN`) | Router 1.6, STM Repeater | *(generic)* | *(none)* | `measurement` | `0` | `1` |
| Message # / ID (`MI`) | All nodes | *(generic)* | *(none)* | `total_increasing` | `0` | `1` |
| RSSI (`RS`) | All nodes | `signal_strength` | `dBm` | `measurement` | `0` | `1` |
| SNR / Noise Ratio (`NR`) | All nodes | `signal_strength` | `dB` | `measurement` | `0` | `1` |

**Enum Entities (`showStatus = 1`, auto `device_class: "enum"` + Highlight `options`):**
- **Sensors (`mqttdiag = 0`):** `Gate Status` (`GS`), `Load Status` (`LD`), `P1 Binary Switch` (`P1`), `Binary Switch 1` (`S1`), `Binary Switch 2` (`S2`).
- **Diagnostic (`mqttdiag = 1`):** `Message Reason` (`MR`), `Sensor Fault` (`ER`), `Error Code` (`ER` Victron), `MPPT Mode` (`MT`), `Routing` (`RE`).
- **`Ignore` (`mqttcat = "Ignore"`):** `Device Type` (`DT`), `RouterID` (`RI`).

---

## 6. Verification & Testing Plan

1. **Build Verification:** Compile both `gateway-test` and `gateway-release` cleanly with 0 errors.
2. **Hardware-in-the-Loop Self-Test (`COM17` Test Gateway):**
   - Flash `gateway-test`, discover IP via SerialWorkBench MCP.
   - Run inviolable regression suite `scripts/test_gateway_harness.py --ip <ip> --run-suite` (12/12 pass).
   - Verify HTML surfaces: `@mdi/font` loaded, zero `kit.fontawesome.com` or `fa-` leftovers, visual MDI icon picker rendered on `/entity`, `/highlight`, and `/settings?view=add_category`, and numeric MQTT controls disabled when `showStatus` is checked on `/entity`.
   - Verify `uom[12]` safely stores 3+ byte units (`dBm`, `kWh`, `°C`, `L/min`) with zero corruption.
   - Verify MQTT discovery JSON generation (via unit/API check or MQTT broker / serial debug log) for numeric sensors (`device_class`, `state_class`, `suggested_display_precision`, `icon`, `entity_category`, omitted empty UOM, friendly `name`, `device` metadata + `configuration_url`) and `enum` sensors (`device_class: "enum"`, `options`, text state + `"unknown"` fallback).
   - XML-validate all 8 updated `.typ` files and JSON-validate `categories.json` & `manifest.json`.
   - Run SerialWorkBench panic audit on `COM17` (0 panics/WDTs/SD errors).
3. **Human Manual Testing Gate:** Pause for Andrew's browser + Home Assistant verification before any commits/PRs or release.

---

## 7. Confirmed Final Checks

1. **Gate `MR = 4` (`BT`) Icon:** Keep `mdi:bluetooth`.
2. **`minfw: "1.12.0"` Rollout:** Set `"minfw": "1.12.0"` in `manifest.json` and `<minfw>1.12.0</minfw>` in all 8 updated `.typ` headers so existing `v1.11.0` Gateways OTA-upgrade to `v1.12.0` first before auto-syncing MDI + MQTT v2 templates on reboot.
3. **`VictronSmartSolar1_3.typ` Duplicate `eorder = 5`:** Slot `9` (`eList[8]`) is reserved for `sendHBEntity(sm)` on the home card, so move `Humidity` (`IH`) from duplicate `order = 5` to **`12`** (matching internal `Temp` `IT` at `12`, leaving `Solar Power` cleanly in slot `5`).
