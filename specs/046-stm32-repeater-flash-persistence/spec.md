# Specification 046: `STM32LoRaNodeRepeater` Internal Flash Config Persistence (Reserved 2 KB Page)

**Status:** Approved  
**Linked GitHub Issue:** `toogooda/LoRaFarmNet#50`  
**Target Repo:** `Nodes/STM32LoRaNodeRepeater` (branch `046-stm32-repeater-flash-persistence` → PR to `main`)  
**Spec File:** `specs/046-stm32-repeater-flash-persistence/spec.md`

---

## 1. Scope & Repo Isolation

- **In Scope:**
  - `Nodes/STM32LoRaNodeRepeater`:
    - `platformio.ini` — cap firmware Flash at 62 KB (`board_upload.maximum_size = 63488`) so the linker enforces Page 31 reservation.
    - `src/main.cpp` — replace the disabled single-slot Flash persistence stub (`#ifdef ENABLE_FLASH_PERSISTENCE` removed) with active direct HAL Flash persistence using append-only wear leveling, CRC16 + commit trailer, and skip-if-unchanged logic.
    - `.agent/rules/RepoRules.md` — update the Config Persistence bullet so Tier 3 rules reflect active Page 31 Flash persistence.
  - Root `LoRaFarmNet` housekeeping (direct to `master`):
    - Save finalized `specs/046-stm32-repeater-flash-persistence/spec.md`.
  - GitHub Issue `toogooda/LoRaFarmNet#50`:
    - Sync with approved spec on approval; update and close after Andrew's manual hardware verification.
- **Strictly Out of Scope (Read-Only):**
  - `Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`
  - `Gateway/LoRaNetGateway`
  - All other `Nodes/*` repos (including `Nodes/STM32LoRaNodeWaterTankLevel` and AVR nodes)
  - `boards/genericSTM32U073C8T.json` (kept generic at 64 KB; the 62 KB project cap lives in `platformio.ini`)

---

## 2. Flash Memory Map & Linker Guard

`STM32U073C8T6` has 64 KB Flash (`0x08000000`–`0x0800FFFF`) organized as 32 × 2 KB pages (`FLASH_PAGE_SIZE = 0x800`).

| Region | Address Range | Pages | Size | Purpose |
|---|---|---|---|---|
| Firmware | `0x08000000` – `0x0800F7FF` | Pages 0–30 | 63,488 B (62 KB) | Application binary |
| Config Store | `0x0800F800` – `0x0800FFFF` | Page 31 | 2,048 B (2 KB) | Persistent repeater config log |

### Link-Time Enforcement (No Custom Linker Script)
STM32duino's stock `ldscript.ld` defines:
```ld
FLASH (rx) : ORIGIN = 0x8000000 + LD_FLASH_OFFSET, LENGTH = LD_MAX_SIZE - LD_FLASH_OFFSET
```
PlatformIO's `framework-arduinoststm32` builder automatically injects `-Wl,--defsym=LD_MAX_SIZE=<upload.maximum_size>`. Adding:
```ini
board_upload.maximum_size = 63488
```
to `platformio.ini` guarantees:
1. The linker **fails the build** if firmware ever exceeds `63,488` bytes (`0x0800F7FF`), making overlap with Page 31 impossible.
2. PlatformIO's memory summary reports Flash percentage accurately against the 62 KB ceiling.
3. No custom `.ld` file needs to be maintained across framework updates.

### Flash Footprint Budget
- Baseline firmware size: `59,864` bytes (`94.3%` of 62 KB; `3,624` bytes free).
- Direct HAL Flash driver delta: `HAL_FLASH_Unlock`, `HAL_FLASH_Lock`, and `FLASH_WaitForLastOperation` are already linked via `ensureOptionBytes()`. Enabling page erase + double-word program links only `HAL_FLASHEx_Erase` (144 B), `FLASH_PageErase` (32 B), `HAL_FLASH_Program` (104 B), and `FLASH_Program_Fast` (56 B) = **336 bytes**, plus ~350–500 bytes of application load/save/CRC code.
- Expected final size: **~60,550–60,750 bytes** (~`95.4%`–`95.7%` of 62 KB), leaving **~2,750–2,950 bytes** of headroom inside 62 KB and **0 bytes** of static RAM buffer.

---

## 3. Persisted Record Format & Append-Only Wear Leveling

### 3.1 Record Layout (`PersistedRepeaterConfig` — 96 Bytes, 12 Double-Words)

STM32U073 Flash programs in 64-bit (8-byte) double-words with 72-bit ECC. Each record is strictly 8-byte aligned and 96 bytes long:

| Offset | Size | Field | Description |
|---|---|---|---|
| `0` | 1 B | `magic` | `0xA5` record header marker |
| `1` | 1 B | `version` | `1` schema version |
| `2` | 1 B | `routerID` | `100..199` (assigned) or `255` (unassigned) |
| `3` | 1 B | `routingEnabled` | `0` (disabled) or `1` (enabled) |
| `4` | 4 B | `seq` | Monotonic sequence number (`1, 2, 3, ...`; increments across page erases; never `0` or `0xFFFFFFFF`) |
| `8` | 80 B | `slots[10]` | 10 × `{ uint8_t address[6]; uint8_t routeFrom; uint8_t active; }` |
| `88` | 2 B | `crc16` | CRC-16/CCITT-FALSE (poly `0x1021`, init `0xFFFF`) over bytes `0..87` |
| `90` | 2 B | `reserved` | `0x0000` |
| `92` | 4 B | `commit` | `0x5A5AC3C3UL` commit sentinel (in final double-word) |

- Compile-time checks:
  - `static_assert(sizeof(PersistedRepeaterConfig) == 96, ...)`
  - `static_assert(sizeof(PersistedRepeaterConfig) % sizeof(uint64_t) == 0, ...)`
  - `static_assert(offsetof(PersistedRepeaterConfig, crc16) == 88, ...)`
- **Slots per 2 KB page:** `FLASH_CONFIG_SLOT_COUNT = 2048 / 96 = 21` slots (`2,016` bytes used; final 32 bytes of Page 31 unused).
- **Wear endurance:** `21 slots × 10,000` STM32U073 Flash cycles = **210,000+ guaranteed config saves**.

### 3.2 Power-Loss / Torn-Write Protection
- Double-words `0..10` are programmed first; double-word `11` (`crc16`, `reserved`, `commit`) is programmed **last**.
- If power drops mid-append before double-word `11` finishes, `commit` and/or `crc16` fail validation on the next boot, and `loadRepeaterConfig()` automatically selects the previous valid slot `N-1`.
- Option Bytes already enable `BOR Level 3` (~2.8 V) on the supercap supply rail, preventing low-voltage corruption during the ~1 ms write window.

---

## 4. Runtime Load & Save Behavior

### 4.1 Boot Load (`loadRepeaterConfig()`)
1. Scan all 21 slots (`slotIdx = 0..20`) in Page 31 (`0x0800F800 + slotIdx * 96`):
   - Track `lastNonErasedIdx` (highest slot index where any byte != `0xFF`).
   - Validate candidate slot: `magic == 0xA5`, `version == 1`, `commit == 0x5A5AC3C3UL`, `seq != 0 && seq != 0xFFFFFFFFUL`, and `crc16 == calcCrc16(slot, 88)`.
   - Track the valid slot with the highest `seq` (`bestIdx`, `bestSeq`).
2. Set `nextWriteSlot = lastNonErasedIdx + 1` (ensures future appends always target strictly virgin erased `0xFF` double-words and never overwrite a previously programmed or torn slot).
3. If `bestIdx >= 0`:
   - Restore `routerID` (clamped to `100..199`, else `255`), `routingEnabled` (`== 1`), and `routedNodes[0..9]` (zeroing `address` and `routeFrom` for inactive slots).
   - Record `lastPersistedSlot = bestIdx`, `lastPersistedSeq = bestSeq`.
   - Log: `[CFG] Loaded from Flash (slot X/21, seq N)`
4. Else (fresh/erased or all-invalid page):
   - Initialize defaults (`routerID = 255`, `routingEnabled = false`, all `routedNodes[i]` cleared & inactive).
   - Record `lastPersistedSlot = -1`, `lastPersistedSeq = 0`.
   - Log: `[CFG] No valid Flash config — using defaults`

### 4.2 Config Save (`saveRepeaterConfig()`)
Triggered only by existing Gateway configuration command paths (`MR=1000`+`RI` handshake, `RR=1`/`RR=0`, `CA`, `CR`, `CC`) — never by heartbeats, repeating, or potential node updates.

1. **Build normalized payload** from current RAM state (`routerID`, `routingEnabled`, and `routedNodes[0..9]` with inactive slots zeroed).
2. **Skip-if-unchanged:** If `lastPersistedSlot >= 0`, compare `routerID`, `routingEnabled`, and the normalized `slots[10]` array against the record at `lastPersistedSlot`. If identical, log `[CFG] Unchanged — skipping Flash write` and return immediately.
3. **Prepare header & trailer:**
   - `nextSeq = lastPersistedSeq + 1`; if `nextSeq == 0 || nextSeq == 0xFFFFFFFFUL`, wrap to `1`.
   - Fill `magic`, `version`, `seq`, `crc16`, `reserved = 0`, `commit = 0x5A5AC3C3UL`.
4. **Select target slot (erase only when full):**
   - Advance `targetSlot` from `nextWriteSlot` until `targetSlot < 21` and `isSlotErased(targetSlot)` is true (all 96 bytes == `0xFF`).
   - Unlock Flash (`HAL_FLASH_Unlock()`) and clear stale Flash status/error flags (`FLASH->SR = FLASH_SR_CLEAR` plus ECC flags).
   - If `targetSlot >= 21` (page full or no clean erased slot left):
     - Reload watchdog (`kickWatchdog()`).
     - Erase Page 31 (`FLASH_TYPEERASE_PAGES`, `Banks = FLASH_BANK_1`, `Page = 31`, `NbPages = 1`).
     - If erase fails (`status != HAL_OK || pageError != 0xFFFFFFFFU`), lock Flash, log error, and return (RAM state remains active; next save can retry).
     - Set `targetSlot = 0`.
5. **Program 12 double-words sequentially:**
   - Loop `i = 0..11`: `HAL_FLASH_Program(FLASH_TYPEPROGRAM_DOUBLEWORD, slotAddr + i * 8, dwords[i])`.
   - Lock Flash (`HAL_FLASH_Lock()`), flush instruction cache (`FLASH_FlushCaches()`), and reload watchdog (`kickWatchdog()`).
6. **Read-back verification:**
   - Verify `memcmp` of Flash slot against `cfg` equals `0`.
   - On success: update `lastPersistedSlot = targetSlot`, `lastPersistedSeq = cfg.seq`, `nextWriteSlot = targetSlot + 1`, and log `[CFG] Saved to Flash (slot X/21, seq N)` (including `(erased page)` if a page wrap occurred).
   - On failure: advance `nextWriteSlot = targetSlot + 1` (so next retry skips the failed slot) and log `[CFG] Flash save FAILED (err=0x...)`.

### 4.3 Flashing Firmware vs. Preserving Saved Config
- Normal ST-Link SWD flashing (`pio run -t upload`) uses OpenOCD `flash write_image erase`, which only erases the pages occupied by the firmware image (Pages 0–29). **Page 31 (`0x0800F800`) is preserved across normal firmware updates.**
- Running a full chip mass-erase wipes Page 31 and resets the repeater cleanly to defaults (`routerID = 255`, `routingEnabled = false`, 0 routed nodes).

---

## 5. Verification Plan

### 5.1 Agent Self-Test
1. Run `& "C:\Users\USER\.platformio\penv\Scripts\platformio.exe" run` in `Nodes/STM32LoRaNodeRepeater`.
2. Verify clean compilation with zero warnings in `src/main.cpp` and confirm final Flash usage fits strictly below `63,488` bytes (`board_upload.maximum_size = 63488`).
3. Verify via `arm-none-eabi-nm` / `firmware.elf` section addresses that `_etext` + `.data` load image ends strictly below `0x0800F800`.

### 5.2 Manual Hardware Testing (Andrew)
1. Flash onto `STM32LoRaNodeRepeater` via ST-Link and monitor `COM15` (SerialWorkBench MCP).
2. Confirm clean first boot logs `[CFG] No valid Flash config — using defaults` (or loads prior config if already present).
3. Send Gateway configuration commands (`RI` handshake / `RR=1` / `CA` add node) and confirm `[CFG] Saved to Flash (slot X/21, seq N)` logs increment slots without erasing on every write.
4. Send a duplicate config command (e.g., `RR=1` again) and confirm `[CFG] Unchanged — skipping Flash write`.
5. Power-cycle / reset the repeater and confirm `[CFG] Loaded from Flash (slot X/21, seq N)` restores `routerID`, `routingEnabled`, and `routedNodes` intact, and the boot heartbeat reports matching `RE` and `RN`.
6. Test `CR` / `CC` / `RR=0` followed by a reset to confirm removals and routing disable persist across reboot.
