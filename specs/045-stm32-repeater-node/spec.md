# Specification 045: Rename `STM32LoRaNode` → `STM32LoRaNodeWaterTankLevel` & Create `STM32LoRaNodeRepeater` (`DT = 27`)

**Status:** Approved

---

## 1. Scope & Repo Isolation

- **In Scope:**
  1. **Rename `Nodes/STM32LoRaNode` → `Nodes/STM32LoRaNodeWaterTankLevel`** (local folder + GitHub repo `toogooda/STM32LoRaNode` → `toogooda/STM32LoRaNodeWaterTankLevel`, plus update its `.agent/rules/RepoRules.md`; leave `src/main.cpp` untouched for now).
  2. **Create `Nodes/STM32LoRaNodeRepeater`** (local folder + private GitHub repo `toogooda/STM32LoRaNodeRepeater`) copied verbatim from the `STM32LoRaNode` PCB v2.0 baseline and customized for Repeater operation (`DT = 27`).
  3. **GitHub Issues (via `gh` on public `toogooda/LoRaFarmNet` — never in private nested repos):**
     - Spec tracking issue on `toogooda/LoRaFarmNet` for `045-stm32-repeater-node` (`STM32LoRaNodeRepeater`, `DT = 27`).
     - Follow-up persistence issue on `toogooda/LoRaFarmNet` covering the `STM32U073C8T6` 64 KB Flash constraint, current RAM-only operation, and future non-volatile storage options (128 KB `STM32U073CB` upgrade vs. external I2C EEPROM vs. reserved 2 KB Flash page).
  4. **Root `LoRaFarmNet` non-code housekeeping (direct to `master` with approval — no PR needed):**
     - Save finalized `LoRaFarmNet/specs/045-stm32-repeater-node/spec.md`.
     - Update `LoRaFarmNet.code-workspace` and the Repo Index in `.agents/rules/network_overview.md` to replace `Nodes/STM32LoRaNode` with `Nodes/STM32LoRaNodeWaterTankLevel` and add `Nodes/STM32LoRaNodeRepeater`.
- **Strictly Out of Scope (Read-Only):**
  - `Gateway/LoRaNetGateway` (gateway `.typ` / `manifest.json` updates deferred)
  - `Libraries/LoRaNetLibrary` and `Libraries/nano64DeepSleep`
  - All AVR node repos (`Nodes/LoraNode*`) — `Nodes/LoraNodeRepeater/src/main.cpp` is used as read-only functional reference only.

---

## 2. Repo Rename, Creation & Git Workflow

1. **Cleanup PR #3 on `Nodes/STM32LoRaNode`:**
   - Switch to `main`, `git pull`, delete local & remote `044-layered-agent-rules-and-handshake`.
2. **Rename Water Tank Repo:**
   - GitHub: `gh repo rename STM32LoRaNodeWaterTankLevel --repo toogooda/STM32LoRaNode`
   - Local: rename `Nodes/STM32LoRaNode` → `Nodes/STM32LoRaNodeWaterTankLevel` and update `origin` remote URL to `https://github.com/toogooda/STM32LoRaNodeWaterTankLevel.git`.
   - On feature branch `045-rename-watertank-rules` + PR in `STM32LoRaNodeWaterTankLevel`: update `.agent/rules/RepoRules.md` header/repo name only (`src/main.cpp` stays untouched).
3. **Create Repeater Repo (`Nodes/STM32LoRaNodeRepeater`):**
   - Create **private** GitHub repo `toogooda/STM32LoRaNodeRepeater`.
   - Copy verbatim STM32 baseline files from `STM32LoRaNodeWaterTankLevel` (`boards/genericSTM32U073C8T.json`, `platformio.ini`, `src/Pinout.h`, `src/STM32Helpers.h`, `src/main.cpp`, `.gitignore`, `.vscode/`) as initial commit on `main` and push `main` to `origin`.
   - Create GitHub issues on **`toogooda/LoRaFarmNet`** (spec tracking issue + Flash/EEPROM persistence follow-up issue).
   - Create feature branch `045-stm32-repeater-node` in `Nodes/STM32LoRaNodeRepeater` for all repeater customizations + `.agent/rules/RepoRules.md`, run `pio run` self-test, pause for Andrew's manual hardware testing, then open a PR to `main` for human review & merge.
4. **Root `LoRaFarmNet` Non-Code Housekeeping (Direct to `master`, No PR Needed):**
   - Save finalized `specs/045-stm32-repeater-node/spec.md` and update `LoRaFarmNet.code-workspace` + `.agents/rules/network_overview.md`; commit/push directly to `master` with approval once `LoRaFarmNet` is back on `master`.

---

## 3. `STM32LoRaNodeRepeater` Hardware & Power Architecture

### 3.1 Hardware Baseline (PCB v2.0 — `STM32U073C8T6`)
- **MCU:** `STM32U073C8T6` (40 KB RAM, 64 KB Flash), 8 MHz HSE with 16 MHz HSI/2 fallback (`STM32Helpers.h`), precomputed I2C timing constants (`I2C_TIMING_SM/FM/FMP`).
- **Hardware MAC:** 6-byte FNV-1a hash of 96-bit silicon UID (`getUniqueMac()`).
- **Load Switches:**
  - `LPWR` (`PB10`, U44 TPS22917, active-HIGH): driven **HIGH permanently** after boot so LoRa stays continuously powered and listening.
  - `SPWR` (`PA15`, U10 TPS22917, active-HIGH): driven **LOW permanently** (repeater has no external ADC/water sensor).
- **I2C1 INA226 Rails (`PB6`/`PB7`):**
  - Keep **Cap** (`0x42` / clone `0x46`) → port `SC` (mV).
  - Keep **Solar** (`0x41` / clone `0x45`) → port `SV` (mV).
  - **Remove P2** (`0x43`/`0x47`) and all water-tank adaptive settle / `AD` logic.
  - Keep Option A fault reporting via port `ER` (`ERR_INA_CAP = 0x01`, `ERR_INA_SOLAR = 0x02`; omit failed port, omit `ER` when `0`).
- **Removed / Unused Peripherals:** No `AD`, no `P3`, no `BS1`/`BS2`/`RBS` switch ports, no `BLED` blink (PCB v2.0 has no LED).
- **Serial Debug:** `USART1` (`PA9`/`PA10`, `Serial` / `Serial1`) @ `115200` baud (SerialWorkBench MCP only).

### 3.2 Always-On Power, Watchdog & Loop Timing
- **Never Sleeps:** Repeater is an Always-On node and MUST NEVER enter Stop 2 or deep sleep.
- **Flash Savings:** Remove `STM32LowPower` and `STM32RTC` from `platformio.ini` `lib_deps` (not needed for always-on operation, frees significant Flash on the 64 KB MCU).
- **Option Bytes & Watchdog:**
  - Retain one-time `ensureOptionBytes()` for `OB_BOR_ENABLE | OB_BOR_LEVEL_3` (~2.8 V brown-out reset; `OB_IWDG_STOP_FREEZE` kept for consistency across PCB v2.0 nodes).
  - Start `IWatchdog` (`IWDG_TIMEOUT_US = 20000000UL`, 20 s) and call `kickWatchdog()` every loop iteration and around TX / `QN` / `SY` transmissions.
- **LoRa Radio Initialization:**
  - Drive `LPWR` HIGH in `setup()`, wait for rail settle, initialize `SPI` + pre-arm `SPISettings`, then construct/initialize `SX126x` (`lora.begin(RF_FREQUENCY, TX_OUTPUT_POWER)` + `lora.LoRaConfig(...)`).
  - Keep radio in continuous RX (`SetRx(0xFFFFFF)` is entered by `LoRaConfig()` and restored automatically after `lora.Send(..., SX126x_TXMODE_SYNC)`). Never power off `LPWR`.
- **Non-Blocking 500 ms Tick Loop:**
  - Poll `lora.Receive(rxData, 255)` continuously inside `loop()` (zero RX polling delay).
  - Advance the repeater's 500 ms tick counters (`hbtracker`, `repeatMessage[i].delayRemainingTicks`, `syncState.retryTicks`, `minutetimer`) via `millis() - lastTickMs >= 500`, preserving identical timing semantics to AVR `LoraNodeRepeater`.

---

## 4. Protocol & Functional Parity with `LoraNodeRepeater`

### 4.1 Device Type & Heartbeat Packet
- **Device Type:** `DT = 27`
- **Interval:** `sleepMins = 15` minutes (always-on; first heartbeat sent immediately on boot via `hbtracker = 120 * sleepMins`).
- **Heartbeat Ports:**

| Port | Value | Notes |
|---|---|---|
| `MI` | `uint16_t` | Auto-prepended by `LoraMsg` |
| `MR` | `0` (boot) / `1` (periodic) | Message Reason |
| `WR` | `bootResetReason` bitmask | **Boot packet only** — renamed from `RR` (Wake/Reset Reason) to avoid collision with Repeater `RR` Routing Control port |
| `SC` | Supercap / supply bus mV | From Cap INA226 (omitted if read fails) |
| `SV` | Solar bus mV | From Solar INA226 (omitted if read fails) |
| `ER` | Fault bitmask (`0x01` Cap, `0x02` Solar) | Omitted when `0` |
| `SM` | `15` | Heartbeat interval (minutes) |
| `DT` | `27` | STM32 Repeater Device Type |
| `RE` | `0` or `1` | Routing Enabled state |
| `RN` | `0..10` | Active routed nodes count |
| `PN` | `0..MAX_POTENTIAL_NODES` | Visible potential nodes count |
| `CS` | `uint16_t` | Mandatory terminating checksum |

### 4.2 Repeating, Deduplication & Potential Nodes
Ported verbatim in behavior from `Nodes/LoraNodeRepeater/src/main.cpp`:
- **Packet Validation:** `messageValid()` (CRC/checksum verification or fallback `SM` + uppercase/alphanumeric port check).
- **Routing Check (`shouldRepeat`):** Requires `routingEnabled == true`, `routerID` in `100..199`, sender MAC in active `routedNodes[10]`, and `MR` matching `routeFrom` (`routeFrom == 0` → `MR < 100`; `routeFrom` in `100..199` → `MR == routeFrom`).
- **Delayed Repeat Queue (`repeatMessage[5]`):** Delay = `2 * (10 + ((routerID - 100) % 15))` ticks (10–24 s at 500 ms/tick); updates `MR` to `routerID`, calls `updateCheckSum()`, transmits, and records in `sentHistory[10]`.
- **Duplicate Suppression:** RX dedup (`lastMessage[10]`) and TX dedup (`sentHistory[10]`).
- **Potential Nodes List:** Unrouted valid packets (excluding self, gateway `01:01:01:01:01:01`, and `DT == 999`) recorded with RSSI via `lora.GetPacketStatus(&rssi, &snr)`, `DT`, `SM`, and age counter; aged every 60 s and pruned when `minutesSinceLastMsg > (2 * sleepMins) + 1`.
  - **STM32 Memory Guard:** Replace AVR-specific `__heap_start`/`__brkval` `getFreeMemory()` with an explicit cap (`MAX_POTENTIAL_NODES = 32`, purging oldest when full) for deterministic RAM safety on Cortex-M0+.

### 4.3 Gateway Commands & ACKs (Addressed to `fromAddress`)
All 7 command flows preserved identically to `Nodes/LoraNodeRepeater`:
1. **Welcome Handshake:** `MR=1000` + `RI` (`100..199`) → updates `routerID`, replies ACK `RI=255`, `RN`.
2. **Routing Control:** `RR=1` (with optional `RI` `100..199`) → enables routing, replies ACK `RR=255`, `RI=255`, `RN`; `RR=0` → disables routing, replies ACK `RR=255`, `RN`.
3. **Add Routed Node:** `CA` + `I0..I5` + `RF` → upserts into `routedNodes[10]`, removes from potential list, replies ACK `CA=255`, `RN`.
4. **Remove Routed Node:** `CR` + `I0..I5` + `RF` → clears matching slot(s), replies ACK `CR=255`, `RN`.
5. **Clear Mappings:** `CC` → clears all 10 slots, replies ACK `CC=255`, `RN`.
6. **Query Potential Nodes:** `QN=1` → streams `M1/M2/M3/DT/RS/SM/MM` frames (final frame adds `QN=255`), or single `QN=255`, `QC=0` if empty; reloads watchdog between frames.
7. **Non-Blocking Resync (`SY`):** `SY=1` snapshots active slots and sends frame `1/N` (`SY=1`, `ST=N`, `RE`, `RI`), followed by frames `2..N` (`SY=seq`, `ST=N`, `M1/M2/M3/RF`) upon `SY=255` + `SA=seq` ACKs, retrying every `SYNC_RETRY_TICKS = 8` (4 s) up to `SYNC_MAX_RETRIES = 2`.

---

## 5. Non-Volatile Persistence (RAM-Only Now + Reserved 2 KB Flash Stub + GitHub Issue)

- **Current Runtime Behavior (In-Memory Only):**
  - `routerID` (`255`), `routingEnabled` (`false`), and `routedNodes[10]` live in RAM only for now (due to the 64 KB Flash limit on `STM32U073C8T6`).
  - `loadRepeaterConfig()` and `saveRepeaterConfig()` are active no-ops in RAM-only mode (logging a boot note that config is volatile/RAM-only).
- **Commented / Guarded 2 KB Flash Persistence Stub:**
  - Reserve the top 2 KB Flash page layout (`FLASH_CONFIG_PAGE_ADDR = 0x0800F800`, packed struct with magic `0xA5`, `routerID`, `routingEnabled`, `routedNodes[10]`) inside `#ifdef ENABLE_FLASH_PERSISTENCE` (disabled/commented out by default) so the persistence interface is already cleanly wired in code.
- **GitHub Issue (`gh issue create --repo toogooda/LoRaFarmNet`):**
  - Document the 64 KB Flash constraint on `STM32LoRaNodeRepeater`, current RAM-only behavior, and future options:
    1. Upgrade MCU to **STM32U073CB** (128 KB Flash, drop-in LQFP48) and enable the 2 KB Flash persistence page.
    2. Add an **external I2C EEPROM** (e.g., 24LCxx / AT24Cxx) on existing I2C1 (`PB6`/`PB7`).
    3. Re-evaluate enabling the reserved 2 KB Flash page on 64 KB parts if final compiled binary size leaves safe margin.

---

## 6. Verification Plan

1. **Agent Self-Test:** Run `& "C:\Users\USER\.platformio\penv\Scripts\platformio.exe" run` in `Nodes/STM32LoRaNodeRepeater`, verify clean compilation, report exact Flash/RAM usage, and optionally flash & inspect live boot/heartbeat telemetry on `COM15` via ST-Link + SerialWorkBench MCP.
2. **Manual Hardware Gate (Andrew):** Verify `STM32LoRaNodeRepeater` on live hardware (`MAC`, INA226 Cap/Solar init, `DT=27` heartbeat with `WR`/`SC`/`SV`/`RE`/`RN`/`PN`, continuous RX, and Gateway handshake/routing commands).
