# Spec 050: Per-Hop Router Link Signal (RSSI/SNR), Interactive Network Map & Device Path Diagnostics

**Status:** Approved  
**GitHub Issue:** [#62](https://github.com/toogooda/LoRaFarmNet/issues/62)  
**Target Repos:**
- `Nodes/STM32LoRaNodeRepeater` (`main`, STM32U073C8T6, `DT = 27`)
- `Gateway/LoRaNetGateway` (`master`, ESP32-WROVER)

**Explicitly Out of Scope:**
- `Nodes/LoraNodeRepeater` (AVR repeater — retiring; left untouched, continues working as-is on `/adddevice` with `QN=1`)
- `Libraries/LoRaNetLibrary` & `Libraries/nano64DeepSleep` (read-only)
- `templates/` (no `.typ` or `manifest.json` changes needed)

---

## 1. Objective

Provide end-to-end per-hop RF signal visibility (RSSI & SNR) across **all hops** (`Node → R1 → R2 → R3 → GW`) without adding any bytes to normal LoRa telemetry packets (preserving max-length payloads such as Victron):

1. **STM32 Repeater (`DT = 27`)** tracks direct-RF (`lastHop == 0`) RSSI and SNR in RAM for **both** routed nodes and non-routed overheard nodes, and serves them on demand via an extended `QN` query (`QN = 2`).
2. **Gateway** triggers on-demand per-router queries from `/map`, stores each router's heard links (RSSI, SNR, timestamp) persistently on SD, and surfaces per-hop signal on both **`/map`** (desktop hover + mobile tap/double-tap) and **`/device`** (**Last Message Paths**, verified up to 3 hops).

---

## 2. End-to-End Architecture

```mermaid
flowchart LR
    Node["End Node (lastHop=0)"] -- "Normal telemetry (unchanged)" --> R1["STM32 Router (DT=27)"]
    R1 -- "Records RSSI + SNR in RAM\n(routedNodes[] or PotentialNode)" --> R1
    User["User on /map"] -- "Clicks Refresh R14 button" --> GW["LoRaNetGateway"]
    GW -- "POST /api/map/query_router\nLoRa TX: QN=2" --> R1
    R1 -- "Streams routed + unrouted links\nM1/M2/M3/DT/RS/NR/SM/MM/RT + QN=255" --> GW
    GW -- "Stores HeardLink[] on Router Device\nSaves once to SD network.dat\nFires SSE router_query_done" --> UI["/map & /device UI"]
```

### Multi-Hop Hop Resolution (1, 2, or 3 Hops)
Because every direct RF transmission (`lastHop == 0`) carries its sender's 6-byte MAC (including upstream routers sending their own 15-min heartbeats), querying each STM router populates every RF hop in any chain:

| Hop in `Node → R1 → R2 → R3 → GW` | Measured By | Source |
|---|---|---|
| `Node → R1` | `R1` (when `Node` transmits with `lastHop == 0`) | Stored `HeardLink` on `R1` |
| `R1 → R2` | `R2` (when `R1` transmits its own heartbeat with `lastHop == 0`) | Stored `HeardLink` on `R2` |
| `R2 → R3` | `R3` (when `R2` transmits its own heartbeat with `lastHop == 0`) | Stored `HeardLink` on `R3` |
| `R3 → GW` (or direct `Node → GW`) | `GW` (live on every received message) | Live `MsgRoutePath.rssi` / `.snr` |

---

## 3. STM32 Repeater Changes (`Nodes/STM32LoRaNodeRepeater`)

> [!IMPORTANT]
> **Flash Page 31 persistence (`PersistedRepeaterConfig`, 96 bytes) is NOT modified.** Signal readings are volatile RAM-only (zero extra Flash wear, no config migration). Firmware must remain within the 62 KB link cap (`63488` bytes).

### 3.1 Fix Multi-Hop Contamination (`lastHop == 0` Guard)
- On every valid packet not addressed to this repeater (`!lMsg->isForMe(fromAddress)`):
  - Read `int8_t rssi = 0, snr = 0; loraRadio->GetPacketStatus(&rssi, &snr);` immediately upon RX.
  - Decode `uint16_t mrVal = 0; getPortVal(lMsg, "MR", mrVal); uint8_t lastHop = getLastHop(mrVal);`.
  - **Only record signal when `lastHop == 0`.** Packets with `lastHop > 0` were transmitted by an upstream router, not by `sender`, so skipping them prevents false strong-RSSI attribution to distant nodes.
  - Continue ignoring self (`fromAddress`), gateway (`toAddress`), and gateway commands (`DT == 999`).

### 3.2 Track Signal for Both Routed and Unrouted Nodes (Keep `PN` Unchanged)
- **`RoutedNode` (in-RAM array of 10 slots):** Add RAM-only fields:
  ```cpp
  uint8_t  lastRssi = 0;            // Absolute dBm (e.g. 82 => -82 dBm)
  int8_t   lastSnr = 0;             // Signed dB (e.g. 6 or -8)
  uint16_t deviceType = 0;          // Last seen DT
  uint8_t  sleepMins = 15;          // Last seen SM
  uint8_t  minutesSinceLastMsg = 0; // Incremented every minute (clamped at 255, never pruned)
  bool     hasSignal = false;       // True once at least one direct packet has been heard
  ```
- **`PotentialNode` (linked list, max 32 nodes):** Add `int8_t lastSnr = 0;`.
- **Direct RX (`lastHop == 0`) dispatch:**
  - If `sender` matches an active `routedNodes[i]` slot with `routeFrom == 0`: update that slot's `lastRssi`, `lastSnr`, `deviceType`, `sleepMins`, `minutesSinceLastMsg = 0`, `hasSignal = true` (do **not** duplicate into `potentialHead`).
  - Otherwise: call `recordPotentialNode(lMsg, rssi, snr)` as before (updating `lastSnr` as well).
- **Preserve signal on `CA` (Add Route):** When `CA` adds `(target, rfVal == 0)`, if `target` already exists in `potentialHead`, copy its `lastRssi`, `lastSnr`, `deviceType`, `sleepMins`, `minutesSinceLastMsg`, and set `hasSignal = true` before calling `removePotentialNode(target)`.
- **Heartbeat `PN` ("Visible Nodes"):** Continues calling `getPotentialNodesCount()` — strictly counts **non-routed** heard nodes, matching existing Home Assistant diagnostics.

### 3.3 Extended `QN` Protocol (`QN = 1` & `QN = 2`)
- **`QN = 1` (existing `/adddevice` query):**
  - Unchanged set of nodes (`potentialHead` only — non-routed nodes).
  - Adds `NR` port: `(uint16_t)((int)curr->lastSnr + 100)` (matching Gateway's `snr + 100` unsigned encoding) and `RT = 0`.
- **`QN = 2` (new `/map` full signal query):**
  - Counts `totalCount = routedWithSignalCount + getPotentialNodesCount()`.
  - If `totalCount == 0`: responds immediately with `QN = 255`, `QC = 0` (same empty termination as `QN = 1`).
  - Otherwise streams all `routedNodes[i]` (where `active && hasSignal`, sending `RT = 1`) followed by all `potentialHead` entries (sending `RT = 0`).
  - Each frame carries: `M1`, `M2`, `M3`, `DT`, `RS` (abs dBm), `NR` (`snr + 100`), `SM`, `MM`, `RT` (`1` = routed, `0` = unrouted), plus `QN = 255` on the final frame, and `CS`.
  - Max frame length: 11 ports × 4 B + header ≈ 58 bytes (well under LoRa payload limit).
  - **Watchdog (`kickWatchdog()`)** continues to be reloaded before/after every `sendMsg()` and `delay(100)` so bursts up to 42 frames never trigger the 20 s IWDG.

### 3.4 Power Down Unused P2/ADC INA226 (`0x43` / `0x47`) at Boot
- PCB v2.0 includes a third INA226 rail for P2/ADC (`0x43`, clone fallback `0x47`) on I2C1 that the repeater never reads. Without explicit power-down, a populated P2 INA226 remains in its default continuous-conversion mode (~330 µA) indefinitely.
- In `configureADCs()` at boot, probe `0x43` then `0x47` via `Wire.beginTransmission()`; if a chip ACKs, initialize and immediately call `powerDown()` (logging `INA P2 (unused) powered down @0xXX`). If unpopulated, skip silently with no impact on the `ER` fault bitmask.

---

## 4. Gateway Data Model, Protocol & Persistence (`Gateway/LoRaNetGateway`)

### 4.1 `HeardLink` Linked List on `Device` (`Device.h` / `Device.cpp`)
- Add a per-router linked list (matching `RepoRules.md` linked-list convention):
  ```cpp
  static const int8_t HEARD_SNR_UNKNOWN = -128;

  struct HeardLink {
    uint8_t   uniqueID[6];
    uint16_t  deviceType;
    int8_t    rssi;        // Signed dBm (e.g. -82)
    int8_t    snr;         // Signed dB, or HEARD_SNR_UNKNOWN (-128) if absent
    bool      isRouted;    // From RT port (1 = routed by this router, 0 = potential/unrouted)
    time_t    lastQueried; // Gateway epoch timestamp when recorded
    HeardLink* next;
  };
  ```
- Methods on `Device`: `getFirstHeardLink()`, `upsertHeardLink(...)`, `clearHeardLinks()`, `getHeardLink(const uint8_t* mac)`, `getLastLinkQueryTime()`.
- `Device::~Device()` calls `clearHeardLinks()` so `farmNet->clearDevices()` / `loadNetwork()` leaks zero PSRAM.

### 4.2 SD Persistence (`SDHelper.h`)
- Persist `<heardlink>` entries inside each `<device>` block in `/lfm/data/network.dat` (right after `<routednode>`):
  - Fixed compact hex format: `<heardlink>MAC(12)RSSI_ABS(2)SNR_OFF(2)DT(4)RT(2)TS(8)</heardlink>` (30 hex chars; `SNR_OFF = 0xFF` represents `HEARD_SNR_UNKNOWN`).
  - Automatically inherits atomic `.tmp` → `.dat` swap, `.bak` / `.ota.bak` backups, and `/api/test/snapshot` + `/api/test/restore`.
  - `saveNetwork()` is called **once** when `QN = 255` finishes a query (not per-frame), keeping SD writes minimal.

### 4.3 `QN` RX Handling (`FarmNetwork.cpp`)
- Track per-router query mode cleanly (`Device` flag `_pendingFullLinkReplace` set when `/api/map/query_router` sends `QN = 2`):
  - On the **first** incoming frame (or empty `QN = 255, QC = 0`) for that router while `_pendingFullLinkReplace` is true: clear that router's old `HeardLink` list and clear the flag. *(If the query times out with zero response, existing stored links remain intact!)*
  - Parse optional `NR` (`hasNR ? (int8_t)((int)nrVal - 100) : HEARD_SNR_UNKNOWN`) and `RT` (`hasRT && rtVal == 1`).
  - Upsert the link into the responding router's `HeardLink` list with `time(nullptr)` (for both Configured and Unconfigured targets).
  - Preserve `/adddevice` behavior: emit `router_device` SSE only when the target is **not** `DeviceType::Configured` (including `snr` when present).
  - On `QN = 255`: call `saveNetwork()` and emit the existing `router_query_done` SSE event (enriched with `linkCount`) on `pairEvents` so `/map` auto-refreshes immediately.

### 4.4 Endpoints & JSON Payloads (`WebHelper.h` & `AITestHarness.h`)
- **New `POST /api/map/query_router?routerId=<id>`:**
  - Looks up router by `routerId`; validates it exists; marks `_pendingFullLinkReplace = true`; transmits `QN = 2` (for STM routers `DT == 27`) via `queuePendingMsg(..., "QN", 255)`.
- **`GET /net/json` enhancements:**
  - Include `"dt": <uint16>` and `"deviceType": "Configured"|"New"` on each device.
  - On each router, include `"lastLinkQuery": <epoch>` and `"heardLinks": [...]` — **automatically excluding any target MAC whose Gateway `Device` has `DeviceType::Ignore`**.
    - Each `heardLink` object: `{ "uniqueID", "dt", "typeName", "rssi", "snr", "hasSnr", "isRouted", "lastQueried" }`.
- **`GET /api/test/device` (`AITestHarness.h`):**
  - Serialize `heardLinks` array on routers so automated regression tests can assert exact stored RSSI/SNR/flags and SD persistence across reload.

---

## 5. `/map` Interactive UI Design (`WebHelper.h`)

### 5.1 Per-Router Refresh Toolbar
- Add a compact toolbar inside the **Network Topology** card header (or directly beneath the header) displaying **one button per STM Router (`DT == 27`)**:
  - Example: `[Refresh STM Test Repeater (R14)]`
  - Shows a spinner while querying, listens to `router_query_done` on `/api/pair/events` (with a 15 s safety timeout for large link tables), then re-fetches `/net/json`, re-renders the SVG map, and shows a brief inline status (`Updated 6 links` / `No response`).
  - AVR routers (`DT == 7`) are omitted from the `/map` refresh buttons and continue functioning unchanged on `/adddevice`.

### 5.2 At-Rest Layout (Clean & Uncluttered)
- **Configured nodes & routers:** Unchanged colors (GW blue `#0d6efd`, active router orange `#fd7e14`, inactive router dark grey `#6c757d`, direct node green `#198754`, routed node cyan `#0dcaf0`) and unchanged green/orange edges.
- **Unconfigured / Potential nodes (excluding `Ignore`):**
  - Any MAC found in a router's `heardLinks` (not `Configured` and not `Ignore`) or existing as `DeviceType::New` renders as a **light grey circle (`#adb5bd`)** with a subtle grey border.
  - Anchored to the **single strongest-RSSI connection only** (comparing router `heardLinks` RSSI and, for `New` devices heard by GW, GW direct RSSI) with a single subtle grey dashed edge.
  - No other grey overheard lines appear at rest.

### 5.3 Hover (Desktop) + Single-Tap / Double-Tap (Mobile & Desktop)
- **Desktop hover** (`mouseover` / `mouseout`) highlights a node temporarily (unless a node is currently click-locked).
- **Single click / tap** on any node **locks** that exact highlighted view (making it 100% usable on mobile phones/tablets!).
  - Tapping empty SVG canvas clears the selection.
  - Clicking/tapping a different node switches the locked highlight to that node.
- **Double-click / double-tap** (standard `dblclick` + `< 350 ms` second tap on the same node for touchscreens):
  - Configured device / router → navigates to `/device?deviceid=<mac>`.
  - Grey unconfigured node → navigates to `/adddevice`.
  - Tooltip includes a small subtle hint line: `Double-tap to open device` (or `Double-tap to open Add Device`).

### 5.4 Highlighted Edge RSSI Labels (Matching Line Colors)
When a node is hovered or tapped, non-related edges dim (`opacity: 0.15`), active edges brighten (`stroke-width: 3.5`, `opacity: 1`), and **per-hop RSSI labels** render directly along each highlighted line in the **same color as that line** (with a crisp white SVG text halo so labels stay readable over rings/lines):

| Hovered / Tapped Node | Highlighted Edges & Labels |
|---|---|
| **Sensor Node** (e.g. Dome) | - Direct `Node → GW`: **green** line + **green** RSSI label (e.g. `-113 dBm`, live).<br>- Routed `Node → R14` (and any `R14 → R8` mid-hops): **orange** dashed line + **orange** RSSI label (from stored `heardLinks`, or `?` if router not yet queried).<br>- Final `R14 → GW`: **green** line + **green** RSSI label (live from that `lastPath`). |
| **Router** (e.g. R14) | - `R14 → GW`: **green** line + **green** RSSI label.<br>- Routed children (`Child → R14`): **orange** dashed lines + **orange** RSSI labels (stored).<br>- **Router's unrouted heard/potential list** (both grey new nodes AND configured nodes R14 overhears without routing, excluding `Ignore`): dynamically revealed as **grey dashed lines (`#6c757d`) + grey RSSI labels** — shown *only* in this hover/tap view! |
| **Grey Unconfigured Node** | - Its strongest-RSSI link (plus any other routers that heard it) highlighted as **grey dashed line(s) + grey RSSI label(s)**. |

Tooltip enriches the per-hop breakdown with SNR and last-queried age (e.g. `12m ago`).

---

## 6. `/device` Last Message Paths Panel (`DevicePageChunkedResponse.cpp`)

For each recorded arrival path in `#lastMsgPathsList`:

- Add a subtle `RSSI (dBm)` unit hint in the header alongside `MI #<num>` so individual hop numbers stay ultra-compact.
- Render each hop connector between badges as a compact stacked `inline-flex flex-column align-items-center` element:
  - **Top:** compact RSSI number (e.g. `-82`, `-75`, `-39`, or `?` if not yet queried) in `10px` monospace, colored to match the hop (`#fd7e14` orange for `Node→R` / `R→R` hops, `#198754` green for final `→GW` hop; warning amber/red highlight if `< -115 dBm`).
  - **Bottom:** `→` arrow in the same color.
  - **Tooltip (`title`):** Full details on hover/tap — e.g. `Node → STM Repeater (R14): -82 dBm, SNR 7 dB (queried 8m ago)` or `R14 → GW (live): -39 dBm, SNR 6 dB`.
- Example **3-hop layout** (~270 px total — fits cleanly on one line inside both the `450 px` card and a `360 px` mobile viewport):
  ```text
  [Node]  -82   [R1]  -75   [R2]  -88   [R3]  -95   [GW]    SNR 6
           →           →           →           →
  ```
- Right-hand side keeps a single compact `SNR <val>` badge for the final Gateway reception (removing the duplicate final-hop RSSI badge since it is already shown cleanly before `GW`).

---

## 7. Verification & Testing Plan

### STM32 Repeater (`Nodes/STM32LoRaNodeRepeater`)
1. `pio run` compiles cleanly and stays comfortably below the 62 KB (`63488` B) Flash cap.
2. Flash connected STM32 repeater via ST-Link (`COM15`) if connected, monitor via SerialWorkBench (`include_devices: ["COM15"]`), verify `INA P2 (unused) powered down @0x43`/`0x47` (if populated) with `ER=0`, `lastHop == 0` guard, `PN` count unchanged, and `QN = 2` response frames carrying `RS`, `NR`, `RT`, and `QN = 255`.

### LoRaNetGateway (`Gateway/LoRaNetGateway`)
1. Build `pio run -e gateway-test` and flash **Test Gateway (`COM17`)** only (never `COM16`).
2. Monitor boot & discover dynamic IP via SerialWorkBench MCP (`include_devices: ["COM17"]`).
3. Run existing full regression suites (`scripts/test_gateway_harness.py --ip <ip> --run-suite` and `scripts/test_pair_sse.py <ip>`) — zero regressions, clean snapshot restore, 0 panics in post-test serial audit.
4. Run targeted automated feature verification (using synthetic isolated MACs + clean snapshot/restore):
   - Inject `QN = 2` frames (routed + unrouted configured + unrouted new + ignored MAC) with `RS`, `NR`, `RT`, `QN = 255` → assert `GET /api/test/device` & `GET /net/json` store exact RSSI/SNR/flags, exclude `Ignore`, and survive SD reload (`loadNetwork`).
   - Inject a **3-hop** `MR` path (`Node → R1 → R2 → R3 → GW`) with stored `HeardLink` values on `R1`, `R2`, `R3` → fetch `/device?deviceid=<mac>` HTML and verify all 4 hop RSSI labels render inline cleanly without wrapping or broken markup.
   - Verify `/map` HTML contains STM router refresh button(s), tap/double-tap handlers, and grey node logic.
5. **Mandatory Human Manual Testing Gate:** Pause after self-tests pass for Andrew to verify `/map` (desktop hover, mobile tap/double-tap, live STM router refresh, grey nodes) and `/device` (including 3-hop layout on desktop & phone) before any commit, push, or PR.
