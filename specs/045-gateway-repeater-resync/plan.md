# Plan 045: Gateway–Repeater State Resync & Repeater EEPROM Persistence

## Phase 1: Repeater Node (`Nodes/LoraNodeRepeater`, branch `045-gateway-repeater-resync`)
- **`Nodes/LoraNodeRepeater/src/main.cpp`**:
  1. **EEPROM Persistence Helpers (`loadRoutedNodes()` / `saveRoutedNodes()`)**:
     - Define `#define EEPROM_ROUTES_MAGIC_ADDR 20`, `#define EEPROM_ROUTES_MAGIC_VAL 0xA5`, `#define EEPROM_ROUTES_DATA_ADDR 21` (10 slots × 8 bytes = 80 bytes: `address[6]`, `uint8_t routeFrom`, `uint8_t active`).
     - Call `loadRoutedNodes()` in `setup()` after loading `routerID` and `routingEnabled`.
     - Call `saveRoutedNodes()` after modifying `routedNodes` in `CA`, `CR`, and `CC` handlers.
  2. **Bounded Repeat Stagger Delay**:
     - Update `processForRepeat()` delay from `2 * (10 + (routerID - 100))` to `2 * (10 + ((routerID - 100) % 15))` ticks (10–24 seconds).
  3. **Non-Blocking Sync State Machine**:
     - Add compact `SyncState` struct (in BSS, zero heap): `active`, `dest[6]`, `currentSeq`, `totalFrames`, `snapshotCount`, `snapshotSlots[10]`, `retriesLeft`, `retryTicks`, `frameBuf[64]`, `frameLen`.
     - Helper `buildAndSendSyncFrame(uint8_t seq)` builds Frame `1` (`SY:1, ST:N, RE, RI`) or Frame `k` (`SY:k, ST:N, M1, M2, M3, RF`) with checksum, copies unencrypted bytes into `frameBuf` (preserving exact `MI` for retries), transmits via `sendMsg()`, and sets `retriesLeft = 2` (3 attempts total) and `retryTicks = 8` (4s at 500ms/tick).
     - In `loop()` RX handler (addressed to me):
       - `SY == 1`: Start (or restart if on frame 1) sync session targeting `lMsg->getMessage() + 6`, snapshot active `routedNodes` slots, send Frame `1`.
       - `SY == 255` + `SA == sync.currentSeq`: If `sync.currentSeq >= sync.totalFrames`, finish (`sync.active = false`); else advance `sync.currentSeq++` and call `buildAndSendSyncFrame(sync.currentSeq)`.
     - In `loop()` tick handler (runs every 500ms alongside `repeatMessage` ticks):
       - If `sync.active`, decrement `sync.retryTicks`; when `0`, if `sync.retriesLeft > 0`, decrement and retransmit `LoraMsg(sync.frameBuf, sync.frameLen)` with `retryTicks = 8`, else abort (`sync.active = false`).
  4. **Build Verification**: Run `pio run` in `Nodes/LoraNodeRepeater`.

## Phase 2: Gateway (`Gateway/LoRaNetGateway`, branch `045-gateway-repeater-resync`)
- **`Gateway/LoRaNetGateway/src/Device.h` & `Device.cpp`**:
  - Add `enum ResyncStatus { Resync_Idle = 0, Resync_Pending = 1, Resync_Failed = 2 };`.
  - Add transient runtime state on `Device`: `_resyncStatus`, `_resyncReceived`, `_resyncTotal` with getters/setters (`getResyncStatus`, `setResyncStatus`, `getResyncReceived`, `getResyncTotal`, `setResyncProgress`).
- **`Gateway/LoRaNetGateway/src/FarmNetwork.h` & `FarmNetwork.cpp`**:
  - Add `struct StagedRoutedNode { uint8_t address[6]; uint8_t routeFrom; bool valid; };` and `struct ActiveSyncSession` (`active`, `routerUID[6]`, `awaitingHeader`, `initialAttemptsLeft`, `nextRequestTime`, `overallDeadline`, `expectedTotal`, `receivedCount`, `receivedMask`, `stagedRE`, `stagedRI`, `StagedRoutedNode stagedNodes[10]`).
  - Add `uint16_t pickRandomUnusedRouterID(Device* excludeDev = nullptr)`: uses `esp_random()` to uniformly select an unused ID in `100–199`. Use it in auto-assign on new router discovery (replacing sequential `100+` loop) and on Resync `RI` clash/unset.
  - Add `void startRouterResync(Device* routerDev)` & `void cancelRouterResync(Device* routerDev)` & `void handleRouterResync()`:
    - Sends `[MI] [DT:999] [SY:1] [CS]` immediately; retries every 10s up to 3 attempts total while `awaitingHeader`.
    - Once `SY:1` arrives, switches `awaitingHeader = false` and starts 15s `overallDeadline`.
    - On timeout (initial 3×10s exhausted OR 15s overall expired), clears session without mutating router config and marks `Resync_Failed`.
  - Add `void sendRouterSyncAck(const uint8_t* dest, uint16_t seq)` sending `[MI] [DT:999] [SY:255] [SA:seq] [CS]`.
  - In `FarmNetwork::processNewMessage()`:
    - Intercept `hasSY && hasST` BEFORE `QN` (`hasM1 && hasM2 && hasM3`) and normal telemetry processing!
    - Extract `newMI = msg.getPortValue(0).value`.
    - Check duplicate via `d->isRecentMsgId(newMI)` (Option A): if duplicate, ignore payload AND re-send `sendRouterSyncAck(fromAdd, syVal)`, then return!
    - Otherwise, if `_syncSession.active && memcmp(_syncSession.routerUID, fromAdd, 6) == 0`:
      - Record `newMI` in `d->recordMsgId(newMI)`, send `sendRouterSyncAck(fromAdd, syVal)` immediately.
      - Stage Frame `1` (`RE`, `RI`, `expectedTotal`, start 15s `overallDeadline`) or Frame `k` (`M1..M3`, `RF`), update bitmask & `d->setResyncProgress(receivedCount, expectedTotal)`.
      - When `receivedCount == expectedTotal`: atomically commit `RE`, reconcile `RI` (adopt if valid `100–199` and free; else `pickRandomUnusedRouterID(d)` + `setWelcomeStatus(Welcome_Pending)` + `sendRouterWelcome(d)`), clear stale pending router commands (`CA`/`CR`/`CC`/`RR`) in `_pendingMsgs`, replace `routedNodes` with staged nodes as `Routed_Accepted`, reset `routingControlStatus`/`clearStatus`/`resyncStatus` to Idle, clear `_syncSession`, and call `saveNetwork()`.
      - Return early so sync frames never pollute `SensorValue`s.
- **`Gateway/LoRaNetGateway/src/main.cpp`**:
  - Call `farmNet->handleRouterResync();` inside `loop()`.
- **`Gateway/LoRaNetGateway/src/WebHelper.h`**:
  - In `sendDeviceStatusJSON()`: include `resyncStatus`, `resyncReceived`, `resyncTotal`.
  - In `sendDevicePage()`: handle `resync=1` (calls `farmNet->startRouterResync(d)`) and `dismissresync=1` (calls `farmNet->cancelRouterResync(d)` and sets `Resync_Idle`).
- **`Gateway/LoRaNetGateway/src/DevicePageChunkedResponse.cpp`**:
  - Render **Resync** button / `Resyncing (k/N)...` spinner / `Resync Failed` (Retry + Dismiss) directly next to the **Enable Router** switch in both initial HTML and `updateUI(data)` JS.
  - Disable Enable toggle, Add Node inputs/button, Remove buttons, and Clear All button whenever `data.resyncStatus === 1`.
  - Include `data.resyncStatus === 1` in `hasPendingOperations` so polling runs automatically during Resync.
  - Wire click handlers for `#resyncBtn`, `#retryResyncBtn`, `#dismissResyncBtn`.

## Phase 3: Build, Flash & Verification
- Compile Repeater (`pio run` in `Nodes/LoraNodeRepeater`) and verify RAM/Flash usage.
- Compile Gateway (`pio run -e gateway-test` and `pio run -e gateway-release` in `Gateway/LoRaNetGateway`).
- Flash `gateway-test` to Test Gateway (`COM17`), discover IP via serial, wait 3s settling delay.
- Run existing `scripts/test_gateway_harness.py` plus end-to-end synthetic Resync verification via `/api/test/message`, `/device?deviceid=...`, and `/device/status` (testing 0-node sync, multi-node sync, duplicate `MI` Option A re-ACK, interleaved normal node traffic, `RI` adopt vs collision reassign, initial & overall timeouts, and UI HTML/status verification).
- Restore baseline snapshot and verify clean device inventory.
- **PAUSE for mandatory human manual testing** (including user flashing Repeater and testing live over-the-air Resync + power-cycle EEPROM persistence) before any commit, push, or PR!
