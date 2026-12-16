# Tasks 045: Gateway–Repeater State Resync & Repeater EEPROM Persistence

## Setup & Tracking
- [x] Create feature branch `045-gateway-repeater-resync` from `master` in `LoRaFarmNet`, `Gateway/LoRaNetGateway`, and `Nodes/LoraNodeRepeater`
- [x] Write `spec.md`, `plan.md`, and `tasks.md` under `specs/045-gateway-repeater-resync/`
- [x] Post "Started" + branch names + finalized plan to GitHub Issue #45
- [x] Obtain user confirmation before modifying source code (Phase 1 approved)

## Phase 1: Repeater Firmware (`Nodes/LoraNodeRepeater`)
- [x] Add `loadRoutedNodes()` / `saveRoutedNodes()` EEPROM helpers (`EEPROM[20]` magic + 10×8B slots via `EEPROM.update()`) and hook into `setup()`, `CA`, `CR`, `CC`
- [x] Update repeat stagger delay in `processForRepeat()` to `10 + ((routerID - 100) % 15)` seconds
- [x] Implement non-blocking `SY` Resync state machine in `loop()` (`SY:1` trigger → `1 of N` header with `RE`/`RI` → `k of N` nodes with `M1..M3`/`RF` → wait for `SY:255, SA:k` with 3×4s attempts using fixed `MI`)
- [x] Verify Repeater build (`pio run`) and report Flash/RAM usage
- [x] Update GitHub Issue #45 with Phase 1 progress

## Phase 2: Gateway Firmware (`Gateway/LoRaNetGateway`)
- [x] Add `ResyncStatus` enum and transient progress fields to `Device.h` / `Device.cpp`
- [x] Implement `pickRandomUnusedRouterID()` (`100–199`) and replace sequential assignment in `FarmNetwork.cpp`
- [x] Implement `ActiveSyncSession`, `startRouterResync()`, `cancelRouterResync()`, `handleRouterResync()` (10s×3 initial, 15s overall), `sendRouterSyncAck()`, and `processNewMessage()` sync interception (Option A duplicate `MI` re-ACK, interleaved traffic, atomic commit + `RI` reconciliation)
- [x] Wire `farmNet->handleRouterResync()` in `main.cpp`
- [x] Expose `resyncStatus`/`resyncReceived`/`resyncTotal` in `/device/status` and `resync=1`/`dismissresync=1` handlers in `WebHelper.h`
- [x] Add **Resync** button next to **Enable Router** with spinner/progress, disabled routing controls during sync, and `Resync Failed` Retry/Dismiss in `DevicePageChunkedResponse.cpp`
- [x] Verify Gateway builds (`pio run -e gateway-test` and `pio run -e gateway-release`)
- [x] Update GitHub Issue #45 with Phase 2 progress

## Phase 3: Automated Hardware-in-the-Loop Verification & Manual Gate
- [x] Flash `gateway-test` to Test Gateway (`COM17`) and verify IP discovery (`192.168.68.63`)
- [x] Run `scripts/test_gateway_harness.py` and synthetic Resync scenarios (0-node, multi-node, duplicate `MI`, interleaved traffic, `RI` adopt/clash, timeouts, UI checks)
- [x] Restore Gateway test snapshot and verify clean inventory (7 unique baseline devices, 0 leftovers)
- [x] Update GitHub Issue #45 with verification results
- [x] **PAUSE** for mandatory user manual testing (including Repeater flash & live OTA sync + reboot persistence + parallel Prod/Test Gateway verification)
- [x] After user approval, commit, push, and create PRs (never merge locally)
