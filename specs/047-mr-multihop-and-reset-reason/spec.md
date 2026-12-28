# Specification 047: Bit-Pack Multi-Hop Router Path & Wake/Reset Reason into 16-Bit `MR` Port

**Status:** Approved  
**Linked GitHub Issue:** `toogooda/LoRaFarmNet#53`  
**Spec File:** `specs/047-mr-multihop-and-reset-reason/spec.md`

---

## 1. Scope & Affected Repositories

| Repo | Branch | Role in Spec 047 |
|---|---|---|
| `Gateway/LoRaNetGateway` | `047-mr-multihop-and-reset-reason` → PR to `master` | Assign Router IDs `1..15`; decode 16-bit `MR` into 4-bit Reason + 3-hop path; record all unique `(path, RSSI, SNR)` arrivals per latest `MI`; display multi-hop paths on `/device?deviceid=`, New Device cards, `/adddevice`, and Network Map; clear legacy `> 15` IDs on load for clean Resync. |
| `Nodes/LoraNodeRepeater` (AVR) | `047-mr-multihop-and-reset-reason` → PR to `master` | Router IDs `1..15`; match `lastHop == routeFrom`; append own `routerID` into next empty hop slot (or shift-left dropping oldest hop if all 3 are full); stagger delay `10 + (routerID - 1)` s; bump EEPROM routes magic (`0xA5` → `0xA6`). |
| `Nodes/STM32LoRaNodeRepeater` | `047-mr-multihop-and-reset-reason` → PR to `main` | Same multi-hop `MR` logic + Router IDs `1..15`; bump Flash `CONFIG_VERSION_VAL` (`1` → `2`); encode priority-ordered STM32 reset cause into `MR` low 4 bits on boot and retire `WR` port. |
| `Nodes/STM32LoRaNodeWaterTankLevel` | `047-mr-multihop-and-reset-reason` → PR to `main` | Encode priority-ordered STM32 reset cause into `MR` low 4 bits on boot and retire `RR` port. |
| `LoRaFarmNet` (`templates/`) | `047-mr-multihop-templates` → PR to `master` *(Rule #1)* | Remove retired `<port>WR</port>` from `templates/STMRepeaterNode.typ` and add `MR` highlights (`0=Boot`, `1=HB`, `13=WDT`, `14=Pin`, `15=Soft`) to `templates/STMRepeaterNode.typ` and `templates/STMWaterTankLevel.typ`. |

**Strictly Out of Scope (Read-Only):**
- `Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`
- All deployed AVR sensor nodes (`LoraNodeWaterTankLevel`, `LoraNodeDualPIR`, `LoraNodeButton`, `LoraNodeDualGateController`, `LoraNodeVictron`) — remain **100% compatible without reflashing**.

---

## 2. 16-Bit `MR` Wire Format (Layout 2)

```
Bit:   15  14  13  12 | 11  10   9   8 |  7   6   5   4 |  3   2   1   0
      +---------------+----------------+----------------+----------------+
      |   Hop 3 (4b)  |   Hop 2 (4b)   |   Hop 1 (4b)   |   Reason (4b)  |
      +---------------+----------------+----------------+----------------+
         0 or 1..15       0 or 1..15       0 or 1..15         0..15
```

- **Zero extra LoRa payload bytes:** Reuses the existing 2-byte `MR` value.
- **Backwards compatibility:** Any unrouted packet from an existing sensor node has `Hop1 = Hop2 = Hop3 = 0` and `Reason = 0..6`, so `rawMR == Reason`.
- **Router ID Range:** `1..15` (`0` = empty/direct, `255` = unassigned in router RAM/EEPROM/Flash).
- **Welcome Handshake Compatibility:** `MR = 1000` (`0x03E8`) is only sent directly from Gateway → Router (`isForMe(fromAddress)`) and never enters `shouldRepeat()`, so `MR = 1000` + `RI` (`1..15`) remains unchanged.

### 2.1 4-Bit Wake / Reset Reason Table (`bits 0..3`)

| Value | Meaning | Notes |
|---|---|---|
| `0` | **Boot / Power-On** | Normal POR/BOR boot (also folds in STM32 `OBL` and `OTH`; matches legacy AVR boot = `0`) |
| `1` | **Heartbeat** | Scheduled periodic wake/heartbeat (unchanged) |
| `2`–`6` | **Device Events / External Wake** | Device-specific (switches, PIR, buttons `2..4`; Gate Controller `0..6` — unchanged) |
| `7`–`12` | *Spare* | 6 spare codes for future device events |
| `13` | **Watchdog Reset (`IWDG`)** | Hardware watchdog forced reboot |
| `14` | **Reset Pin (`PIN`)** | External NRST button / ST-Link flash (without simultaneous POR/BOR) |
| `15` | **Software Reset (`SFT`)** | Deliberate software reset (`NVIC_SystemReset`) |

### 2.2 STM32 Reset Flag Priority Order (`captureResetReason()`)
On STM32U073, cold power-on (`PWRRST`) simultaneously sets `PINRST` in `RCC->CSR`. To prevent normal power-on boots from falsely reporting `14` (Reset Pin), check flags in this strict order:
1. `RCC_FLAG_IWDGRST` → `13` (Watchdog Reset)
2. `RCC_FLAG_SFTRST` → `15` (Software Reset)
3. `RCC_FLAG_PWRRST` → `0` (Boot / Power-On)
4. `RCC_FLAG_OBLRST` → `0` (Boot / Power-On)
5. `RCC_FLAG_PINRST` → `14` (Reset Pin)
6. Fallback (`WWDGRST`, `LPWRRST`, or none) → `0` (Boot / Power-On)

Clear flags immediately with `__HAL_RCC_CLEAR_RESET_FLAGS()`. On the first packet after boot (`booted == true`), `getMessageReason()` emits `bootResetReason` and clears `booted = false`; subsequent periodic wakes emit `1` (Heartbeat).

---

## 3. Repeater Firmware Changes (`Nodes/LoraNodeRepeater` & `Nodes/STM32LoRaNodeRepeater`)

Both AVR and STM32 repeaters implement identical bit-packing behavior (**0 bytes added RAM** on AVR):

### 3.1 Router ID Range & Delay Stagger
- Valid `routerID` range: `MIN_ROUTER_ID = 1` to `MAX_ROUTER_ID = 15` (unassigned = `255`).
- Delay stagger in `processForRepeat()`:
  - Previously `2 * (10 + ((routerID - 100) % 15))` ticks (10..24 s).
  - Now `2 * (10 + (routerID - 1))` ticks (`10..24 s`, giving all 15 routers a unique 1 s stagger).
- Welcome (`MR=1000`+`RI`) and Routing Control (`RR=1`+optional `RI`) validate `riVal >= 1 && riVal <= 15`.

### 3.2 `shouldRepeat()` & `appendHopToMR()`
```cpp
static uint8_t getLastHop(uint16_t mr) {
  uint8_t h3 = (mr >> 12) & 0x0F;
  if (h3 != 0) return h3;
  uint8_t h2 = (mr >> 8) & 0x0F;
  if (h2 != 0) return h2;
  return (mr >> 4) & 0x0F;
}

static uint16_t appendHopToMR(uint16_t mr, uint8_t rId) {
  uint16_t reason = mr & 0x000F;
  uint8_t h1 = (mr >> 4) & 0x0F;
  uint8_t h2 = (mr >> 8) & 0x0F;
  uint8_t h3 = (mr >> 12) & 0x0F;
  if (h1 == 0) {
    h1 = rId;
  } else if (h2 == 0) {
    h2 = rId;
  } else if (h3 == 0) {
    h3 = rId;
  } else {
    // All 3 hop slots full: drop oldest hop (h1) and shift left
    h1 = h2;
    h2 = h3;
    h3 = rId;
  }
  return reason | ((uint16_t)h1 << 4) | ((uint16_t)h2 << 8) | ((uint16_t)h3 << 12);
}
```
- **`shouldRepeat()`:**
  - Require `routingEnabled`, `routerID` in `1..15`, and an active `routedNodes[i]` matching sender MAC.
  - Extract `lastHop = getLastHop(mrVal)`.
  - Repeat iff `routeFrom == lastHop` (`routeFrom == 0` matches direct packets where `lastHop == 0`; `routeFrom` in `1..15` matches packets whose most recent hop was `routeFrom`).
  - No extra loop-rejection check in `shouldRepeat()` — existing `MI` RX/TX deduplication (`lastMessage[10]`, `sentHistory[10]`) already blocks duplicates, and configured `(sender, routeFrom)` pairs never match their own repeats.
- **On queued TX repeat:**
  - Read existing `MR` from the queued packet (`uint16_t mrVal = 0; getPortVal(msg, "MR", mrVal);`).
  - Write `appendHopToMR(mrVal, routerID)` back via `setPortValue("MR", newMR)` before `updateCheckSum()` and `sendMsg()`.

### 3.3 Non-Volatile Config Migration
- **AVR (`Nodes/LoraNodeRepeater`):**
  - `EEPROM.read(10)` checks `1..15` (old `100..199` automatically becomes `255` unassigned).
  - Bump `EEPROM_ROUTES_MAGIC_VAL` from `0xA5` → `0xA6` so old `100..199` `routeFrom` entries cleanly reset to empty.
- **STM32 (`Nodes/STM32LoRaNodeRepeater`):**
  - Bump `CONFIG_VERSION_VAL` from `1` → `2` so old `100..199` Flash records cleanly fall back to defaults (`routerID = 255`, `routingEnabled = false`, 0 routed nodes).
  - Update `routerID` validation in `loadRepeaterConfig()` / `populateNormalizedConfig()` to `1..15`.
  - Remove `WR` port transmission in `sendHeartbeat()` and update `captureResetReason()` + `getMessageReason()` per Section 2.2.
  - Update `Nodes/STM32LoRaNodeRepeater/.agent/rules/RepoRules.md` to reflect `MR` boot reset encoding and Router IDs `1..15`.

---

## 4. STM32 Water Tank Changes (`Nodes/STM32LoRaNodeWaterTankLevel`)

- Update `captureResetReason()` and `getMessageReason()` per Section 2.2 (`0`, `1`, `13`, `14`, `15`).
- Retire the separate `RR` port in `loop()` (do not emit `RR` on boot).
- Update `Nodes/STM32LoRaNodeWaterTankLevel/.agent/rules/RepoRules.md` to reflect `MR` boot reset encoding instead of `RR`.

---

## 5. Gateway Changes (`Gateway/LoRaNetGateway`)

### 5.1 Router ID Range (`1..15`) & Clean Legacy Migration
- `FarmNetwork::pickRandomUnusedRouterID()`: select unused IDs in `1..15` instead of `100..199`.
- `FarmNetwork::commitRouterResync()`: validate `incomingRI >= 1 && incomingRI <= 15` (any router reporting old `100..199` or `255` automatically receives a new `1..15` ID + Welcome handshake).
- `SDHelper.h` (`loadNetwork()`):
  - If `<routerid>` > `15`, clear it to `0` (so Resync/next message assigns a clean `1..15` ID).
  - If a `<routednode>` has `routeFrom > 15`, skip/drop that stale legacy route entry.
- `WebHelper.h` (`adddevice` router query buttons): check `getRouterID() >= 1 && getRouterID() <= 15`.

### 5.2 Decoding `MR` & Per-`MI` Multi-Path Arrival Tracking (`Device.h` / `Device.cpp` / `FarmNetwork.cpp`)
Add a compact fixed-size arrival table on `Device` (zero heap fragmentation):
```cpp
struct MsgRoutePath {
  uint8_t hops[3];   // Hop1, Hop2, Hop3 (each 1..15)
  uint8_t hopCount;  // 0 = Direct, 1..3 = number of populated hops
  int8_t  rssi;
  int8_t  snr;
};
static constexpr uint8_t MAX_MSG_PATHS = 8;
```
On `Device`:
- `uint16_t _lastPathMI = 0; bool _hasLastPathMI = false;`
- `MsgRoutePath _lastMsgPaths[MAX_MSG_PATHS]; uint8_t _lastMsgPathCount = 0;`
- Helper methods: `resetMsgPaths(uint16_t mi)`, `recordMsgPath(const uint8_t hops[3], uint8_t hopCount, int8_t rssi, int8_t snr)` (deduplicates by `(hopCount, hops[])`; if already present updates `rssi`/`snr`, otherwise appends if `< MAX_MSG_PATHS`), `getMsgPathCount()`, `getMsgPath(uint8_t idx)`, `hasRoutedPath()`, `getLastRoutedPath()`.

**Incoming packet processing in `FarmNetwork::processMessage()`:**
1. Extract `rawMR` from incoming `MR` port and decode:
   - `reason = rawMR & 0x0F`
   - `hops[]` & `hopCount` from nibbles `(rawMR >> 4) & 0x0F`, `(rawMR >> 8) & 0x0F`, `(rawMR >> 12) & 0x0F` (ignoring `0` slots).
2. **New `MI` (not duplicate):**
   - Call `d->resetMsgPaths(newMI)` and `d->recordMsgPath(hops, hopCount, rssi, snr)`.
   - Store **decoded `reason` (`0..15`)** in `SensorValue("MR")` (preserving all `.typ` `MR` highlights even on routed packets!).
   - Continue normal sensor updates, MQTT publish, and SSE broadcast.
3. **Duplicate `MI` (`isDuplicate`):**
   - If `d->hasLastPathMI() && d->getLastPathMI() == newMI`:
     - Check whether any routed arrival was already recorded for this `MI` (`hadRouted`).
     - Call `d->recordMsgPath(hops, hopCount, rssi, snr)`.
     - If this arrival is routed (`hopCount > 0`) and `!hadRouted`, update `RS`/`NR` and `timeLastMsg` (preserving existing routed-upgrade semantics).
     - If `d->getType() == DeviceType::New`, broadcast SSE (`broadcastNewDeviceSSE`) so live pairing updates with the new path & RSSI.
     - **Never** re-trigger MQTT, pipelines, or delta calculations.

### 5.3 Gateway UI & API Surfaces
1. **`/device?deviceid=` (`DevicePageChunkedResponse.cpp` & `WebHelper.h`):**
   - Add a **"Last Message Paths"** panel showing `MI` and every unique arrival path recorded for the latest `MI`, with its RSSI and SNR:
     - Direct arrival: `Direct` badge + `-118 dBm (SNR -4)`
     - Routed arrival: `R2 → R5` (with router names where known) + `-92 dBm (SNR +6)`
   - Include `lastPathMI` and `lastPaths` array in the device page's live JSON status endpoint (`/api/device_status` or existing polling endpoint) so it refreshes automatically without reloading the page.
2. **New Device Cards (`/` in `WebHelper.h`) & `/adddevice` Pairing SSE/API (`FarmNetwork.cpp`, `WebHelper.h`):**
   - Display full hop path badge (e.g., `R2 → R5`) instead of single `ID:101`.
   - In JSON/SSE payloads, keep `routerId` set to `lastHop` (backwards-compatible with existing JS/tests) and add `routePath` (e.g., `[2, 5]`) + `lastPaths`.
3. **Network Map Tooltip (`WebHelper.h`):**
   - Include `Last Paths` summary (e.g., `Direct (-118 dBm), R2 → R5 (-92 dBm)`) in the node hover tooltip.
4. **AI Test Harness (`AITestHarness.h` & `scripts/test_gateway_harness.py` / `scripts/test_pair_sse.py`):**
   - Expose `lastPathMI` and `lastPaths` in `GET /api/test/device?id=<mac>` for automated verification.
   - Add new test coverage in `scripts/test_gateway_harness.py` for multi-hop `MR` decoding (`reason` preserved + `lastPaths` collecting multiple unique paths with distinct RSSI for the same `MI` without duplicate MQTT).

---

## 6. Templates (`LoRaFarmNet/templates/`)

- `templates/STMRepeaterNode.typ`: remove retired `<sensorvalue><port>WR</port></sensorvalue>` and add `<entity>` highlights for `MR` (`0=Boot`, `1=HB`, `13=WDT`, `14=Pin`, `15=Soft`).
- `templates/STMWaterTankLevel.typ`: add `<entity>` highlights for `MR` (`0=Boot`, `1=HB`, `13=WDT`, `14=Pin`, `15=Soft`).

---

## 7. Verification Plan

1. **AVR `Nodes/LoraNodeRepeater`:** `pio run` — verify clean build and confirm RAM usage stays at/below `2,345 B` (`57.3%`).
2. **STM32 `Nodes/STM32LoRaNodeRepeater`:** `pio run` — verify clean build strictly below `63,488 B` (62 KB cap, Page 31 untouched).
3. **STM32 `Nodes/STM32LoRaNodeWaterTankLevel`:** `pio run` — verify clean build.
4. **Gateway `Gateway/LoRaNetGateway`:** Full autonomous HIL test loop (`pio run -e gateway-test -t upload` on Test Gateway `COM17`, SerialWorkBench MCP IP discovery, `scripts/test_gateway_harness.py --run-suite`, `scripts/test_pair_sse.py`, post-test serial panic audit), then pause for Andrew's manual verification across hardware and browser before any commits/PRs.
