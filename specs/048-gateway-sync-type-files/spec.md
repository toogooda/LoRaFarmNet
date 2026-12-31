# Feature Specification: Gateway Device Type Sync & Template Re-Application

**Linked GitHub Issue**: [toogooda/LoRaFarmNet#55](https://github.com/toogooda/LoRaFarmNet/issues/55)  
**Target Repo**: `Gateway/LoRaNetGateway` (Branch: `048-gateway-sync-type-files`)  
**Out of Scope / Read-Only**: `Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`, all `Nodes/*`, `LoRaFarmNet/templates/`  
**Status**: Approved

---

## 1. Summary & Goals

Device type templates (`.typ`) and categories (`categories.json`) in `toogooda/LoRaFarmNet/templates/` evolve continuously (improved highlights, renamed/added/removed entities or ports, new device types). Gateways currently only download a template on demand when an unknown `DT` arrives ("Check Online"), with no way to pull updated templates, download newly released device types in bulk, or re-apply improved templates to already-configured devices.

This feature adds:
1. **Unified Updates Check in `/settings`**: Clicking **Check for Updates** in the Updates card checks **both** Gateway Firmware (GitHub Releases) and Device Types (`templates/manifest.json` + Git blob SHA-1 comparison against local `/lfm/devtypes/*.typ`), displaying separate status and action controls for each.
2. **Fast Hash-Based Change Detection**: Uses one GitHub Contents API call (`api.github.com/repos/toogooda/LoRaFarmNet/contents/templates`) to obtain each file's Git blob SHA-1 and compares it against local `/lfm/devtypes/<filename>` computed via ESP32 hardware-accelerated `mbedtls` SHA-1 (`SHA-1("blob <size>\0" + bytes)`), downloading **only** new or modified `.typ` files (with a fallback if the GitHub API is rate-limited).
3. **Safe Re-Application to Existing Devices (with 3-Way Translation Preservation)**: Applies updated templates to all matching in-memory devices (`Configured`, `New`, and `Ignore` matching `DT == dtid`) while preserving device metadata, last raw port values (re-evaluated through the updated template), user-calibrated translation parameters, and user-created `PipeLine`s — and removing ports, entities, highlights, and endpoints no longer present in the new template.
4. **Category Syncing**: Syncs `templates/categories.json` to add new categories and update official names/icons while preserving each user's local `displayOrder` and `isMini` (Mini/Full) view preferences.
5. **Firmware `minfw` Enforcement & Guidance**: Skips `"enabled": false` manifest entries and defers templates whose `minfw` exceeds the running Gateway firmware, surfacing a clear prompt: *"New device types available — please update firmware to make them available."*
6. **Automatic Post-OTA Reboot Sync**: Completing an OTA firmware update plants a marker flag on SD so that on the next boot (once Wi-Fi is connected), the Gateway automatically downloads and applies all eligible new/updated device types in the background.

---

## 2. User Flows & UI Design (`/settings`)

### 2.1 Unified "Firmware & Updates" Card
The existing **Firmware & Updates** card in `/settings` retains its single **Check for Updates** button (`#btnCheckUpdates`).

When clicked, it triggers both `/ota/check` and `/devtypes/check` in parallel and renders two clearly separated sub-panels inside `#otaResults`:

1. **Firmware Panel** (unchanged behavior):
   - Shows latest release tag, publish date, release notes, and either **Install Firmware Update** button or **Up to Date** badge.
   - Respects existing `GATEWAY_TEST_BUILD` Developer & Testing options (`Simulate Version`, `Force Flash`).
2. **Device Types Panel**:
   - **Updates Available** (new and/or modified eligible `.typ` files, or category updates):
     - Lists counts and names of **New** templates and **Updated** templates (including count of existing devices affected).
     - Displays an **Update Device Types** button (`#btnSyncDevTypes`).
   - **Up to Date**:
     - Displays green **Up to Date** badge when all eligible enabled templates and categories match GitHub.
   - **Firmware-Gated Templates Notice** (shown whenever 1+ enabled templates have `minfw > effectiveCurrentVersion`, even if eligible types are up to date):
     - Displays an info alert: *"New device types available — please update firmware to make them available."* alongside the gated template names and required `minfw` versions.
   - **Error / Offline**:
     - Displays a warning alert with the failure reason without blocking the Firmware panel.

### 2.2 Device Type Sync Progress & Result
- Clicking **Update Device Types** calls `POST /devtypes/sync` and polls `GET /devtypes/status`.
- Displays live progress (inline status or progress modal) showing downloading / applying stages.
- On completion (no reboot required):
  - Shows a concise summary (e.g., *"Synced: 2 new types, 1 updated type, 3 devices refreshed"*) and refreshes `/settings` (or updates the Supported Device Types / Categories tables) so the new definitions appear immediately.

### 2.3 Automatic Post-OTA Reboot Sync
1. In `OTAHelper::executeOTA()`, after `Update.end(true)` succeeds and immediately before `ESP.restart()`, the Gateway writes `/lfm/devtypes/post_ota_sync.flag`.
2. On boot, after `loadCategories()`, `loadRegistry()`, `loadNetwork()`, `wifiSetup()`, and `otaHelper.confirmBootValidation()`, if `/lfm/devtypes/post_ota_sync.flag` exists:
   - Once Wi-Fi is connected (`WiFi.status() == WL_CONNECTED`), `loop()` kicks off the background Device Type Sync automatically (one-shot per boot; if Wi-Fi is temporarily down at boot, waits until Wi-Fi connects).
   - The flag file is deleted once the sync completes successfully (or if the user manually runs a successful sync).
   - Any un-setup `New` devices that were previously blocked on `minfw` are automatically configured once their templates are downloaded/verified against the new firmware.

---

## 3. Technical Architecture

### 3.1 Hash-Based Change Detection (No `templates/` Schema Change Required)
- **Git Blob SHA-1 Calculation (Local SD)**:
  - For any local file `/lfm/devtypes/<filename>`, compute:
    `SHA-1("blob " + String(fileSize) + '\0' + rawFileBytes)`
    using ESP32's built-in `mbedtls/sha1.h` (`mbedtls_sha1_starts` / `update` / `finish`) in 512-byte chunks (~1–2 ms per file, < 50 ms for all templates).
- **Remote Check Flow (`executeCheck`)**:
  1. Fetch `https://raw.githubusercontent.com/toogooda/LoRaFarmNet/master/templates/manifest.json`.
  2. Filter entries:
     - Skip any entry with `"enabled": false` or missing `filename`.
     - Compare `minfw` against `otaHelper.getEffectiveCurrentVersion()` via `OTAHelper::isNewerVersion(minfw, currentVer)`.
     - Entries with `minfw > currentVer` are recorded in `fwGatedTypes` (not downloaded/applied yet, surfaced in UI notice).
  3. Fetch GitHub directory metadata in **one** HTTPS call:
     `https://api.github.com/repos/toogooda/LoRaFarmNet/contents/templates`
     (parsed using a PSRAM-backed `JsonDocument` with an ArduinoJson filter keeping only `name`, `sha`, `size` to minimize DRAM usage).
  4. For each eligible manifest entry:
     - Look up local `/lfm/devtypes/<filename>` and registry entry `farmNet->getDeviceType(dtid)`:
       - **Missing locally or missing from registry** → classify as **New**.
       - **Exists locally, remote Git blob SHA-1 != local Git blob SHA-1** (or registry metadata `catid`/`hw`/`minfw`/`filename` differs) → classify as **Updated**.
       - **Exact SHA-1 & registry match** → classify as **Up to Date** (skipped during download).
  5. **Rate-Limit Fallback**: If `api.github.com/contents/templates` returns HTTP 403/429 (unauthenticated rate limit) or fails, fall back cleanly:
     - During **Check**: report that remote hash comparison was rate-limited and allow **Update Device Types** to perform a direct raw-download comparison from `raw.githubusercontent.com` (which has no 60 req/hr API cap).
     - During **Sync**: stream each enabled eligible `.typ` from `raw.githubusercontent.com` to `.sync.tmp`, hash both local and `.sync.tmp` with SHA-1, and only swap & re-apply files whose bytes actually changed.
  6. Also check `categories.json` SHA-1 (stored locally or compared directly against `farmNet` categories) to detect new categories or updated category names/icons.

### 3.2 Thread-Safe Two-Phase Sync (Download on Background Task → Atomic Apply on Core 1 `loop()`)
To guarantee zero concurrent-modification races on `farmNet` linked lists (which are read/written by LoRa RX on Core 1 and AsyncWebServer handlers):

- **Phase 1 — Background FreeRTOS Task (`devtype_sync_task`, Core 1, 12 KB stack)**:
  - Turns off BLE (`wifiConf.turnOffBLE()`) if needed to maximize TLS heap, matching `OTAHelper` and `startOnlineDeviceTypeCheck`.
  - Runs the manifest + SHA-1 check (reusing fresh check results if just run, or running fresh for post-OTA auto-sync).
  - Downloads each **New** or **Updated** `.typ` file from `raw.githubusercontent.com/toogooda/LoRaFarmNet/master/templates/<filename>` to `/lfm/devtypes/<filename>.sync.tmp` using a proper `contentLength`-aware stream reader (fixing the `stream->available()` early-exit pitfall).
  - Validates each downloaded `.sync.tmp`:
    - Non-empty (>= 20 bytes), contains `<template>` and `</template>`.
    - If Git blob SHA-1 was obtained from the Contents API, verifies `computeGitBlobSha1(tmpPath) == expectedSha`.
    - Invalid/corrupted `.sync.tmp` files are deleted and skipped (recorded as per-file error without corrupting existing local files).
  - Downloads `templates/categories.json` into memory (PSRAM) if needed.
  - Sets `syncState = APPLYING` and `pendingMainLoopApply = true`, then waits for `loop()` to complete Phase 2.

- **Phase 2 — Fast Atomic Apply in `main.cpp` `loop()` (Core 1)**:
  - Checked once per `loop()` iteration (when `pendingMainLoopApply` is true, calling `esp_task_wdt_reset()` between items):
  1. **Sync Categories**:
     - For each category in `categories.json`:
       - If category ID does **not** exist locally: add with official `name`, `icon`, `displayOrder = maxExistingOrder + 1` (or JSON `order` if no conflict), `isMini = false` (or JSON default).
       - If category ID **already exists** locally: update `name` and `icon` only — **strictly preserve** local `displayOrder` and `isMini`.
     - Never delete local categories not in `categories.json`.
  2. **Swap Files & Update Registry**:
     - For each staged `.sync.tmp`:
       - If an old local `/lfm/devtypes/<filename>` exists, parse its default translations into a temporary 3-way baseline list **before** overwriting.
       - Atomically replace `/lfm/devtypes/<filename>` with `<filename>.sync.tmp`.
       - Parse `<header>` (`dtid`, `dtcat`, `dthw`, `minfw`) and call `farmNet->addDeviceType(...)` (updates existing entry in place or adds new entry).
       - If this type was **Updated** (or newly installed with matching pending `New` devices), apply the template to every in-memory `Device` whose `DT` port value equals `dtid`.
  3. **Persist Atomically**:
     - Call `saveCategories()`, `saveRegistry()`, and `saveNetwork()` (only if anything actually changed).
  4. **Clear `pendingMainLoopApply`** and signal Phase 1 task to transition to `COMPLETE` (or `ERROR` if any download failed).

### 3.3 Template Re-Application Algorithm (`reapplyTemplateToDevice`)
When applying an updated `.typ` file to an existing device `D`:

1. **Preserve Device-Level State**:
   - Keep `uniqueID`, `_dType` (`Configured` stays `Configured`, `Ignore` stays `Ignore`, `New` stays `New`), `deviceName` (preserve custom name for `Configured`/`Ignore`; refresh `(New) <CategoryName>` for `New`), `timeLastMsg`, `_hasData`, `_useMQTT`, `_pairingStatus`, `_pairingPin`, `_routerID`, `routedNodes`, `recentMsgIds`, `lastMsgPaths`, and router sync/control status fields.
2. **MQTT Pre-Deregistration**:
   - If `farmNet->getUseMQTT() && D->getUseMQTT() && D->getType() == DeviceType::Configured`, call `deregisterDevice(D)` before modifying entities so removed/renamed entities are cleanly unpublished from Home Assistant discovery.
3. **Snapshot Existing Device Port Data (in PSRAM/heap vectors)**:
   - For every existing `SensorValue` on `D`:
     - Save `port[2]`, `value`, `previousValue`, `increase`, `decrease`, `timeFactor`, `rawDelta`.
     - Save all `PipeLine`s (`matchVal`, `targetDeviceID`, `port[0..1]`, `endPointID`).
     - Save all `Translation`s keyed by `(port, entityName, transName, transType)` → `(valueFrom, valueTo)`.
4. **3-Way Baseline from Old `.typ` File**:
   - From the old local `/lfm/devtypes/<filename>` (parsed prior to file swap), build a map of `(port, entityName, transName, transType)` → `(oldValFrom, oldValTo)`.
5. **Prune & Rebuild Structure from New `.typ` File**:
   - Collect the set of ports defined in the new `.typ` file (always implicitly retaining `"DT"` as a safety guard so a device can never lose its Device Type identity).
   - Remove any `SensorValue` on `D` whose port is **not** in the new `.typ` file (destroying its entities, highlights, endpoints, and pipelines).
   - On every remaining `SensorValue`, remove all existing `Entity` and `EndPoint` nodes (while keeping the `SensorValue` itself and its `PipeLine`s intact).
   - Parse the new `.typ` file to create/populate all `SensorValue`s, `Entity`s, `Translation`s, `HighlightRule`s, and `EndPoint`s defined in the template.
     - *Bug-fix guard*: When creating `#`-prefixed ports from a template (e.g., `#G`), pass `pv.value = 255` to `addOrUpdateSensorValue` so `Device.cpp` does not auto-synthesize a spurious `"EndPoint G 0"` entry.
6. **3-Way Merge on Translations**:
   - For each newly built `Translation` on `(port, entityName, transName, transType)`:
     - Look up `(devValFrom, devValTo)` from the device snapshot and `(oldValFrom, oldValTo)` from the old `.typ` baseline.
     - If found in **both**, and `fabs(devValFrom - oldValFrom) > 0.0001f || fabs(devValTo - oldValTo) > 0.0001f`:
       - User calibrated this translation → restore `devValFrom` and `devValTo`.
     - Otherwise → keep the new template's `valueFrom` and `valueTo`.
   - Highlights, entity names, icons, UOM, display order, `showStatus`, `mqttCat`, `sendAveDelta`, and endpoints are always taken cleanly from the new `.typ`.
7. **Re-Apply Saved Raw Port Values**:
   - For every surviving port that existed in the device snapshot:
     - Restore its saved raw `value` (`sv->setValue(savedVal)`) and re-run `Entity::refresh(savedVal)` and `Entity::refreshHL()` on all entities attached to that port (without triggering spurious MQTT publishes during rebuild, or publishing cleanly after re-registration).
   - Newly added ports from the template start at raw value `0` (unchanged until the node transmits them).
8. **MQTT Re-Registration**:
   - If `farmNet->getUseMQTT() && D->getUseMQTT() && D->getType() == DeviceType::Configured`, call `registerDevice(D)` so Home Assistant receives the updated entity set.

---

## 4. HTTP Endpoints & Global State

### 4.1 New Endpoints (registered in `main.cpp`)
- `GET /devtypes/check`: Starts async background check against GitHub (manifest + Contents API blob SHAs + categories). Accepts optional `?simulated_ver=...` in `GATEWAY_TEST_BUILD` to test `minfw` gating. Returns `{ "started": true/false }`.
- `POST /devtypes/sync` (also accepts `GET` for convenience/consistency with `/ota/start`): Starts async download + Core 1 apply of all eligible new/updated templates and categories. Returns `{ "started": true/false }`.
- `GET /devtypes/status`: Returns JSON progress & results:
  - `state` (`IDLE`, `CHECKING`, `CHECK_DONE`, `SYNCING`, `APPLYING`, `SYNC_DONE`, `ERROR`)
  - `message`, `error`, `percent`
  - `new_types`: array of `{ dtid, name, filename }`
  - `updated_types`: array of `{ dtid, name, filename, affected_devices }`
  - `fw_gated_types`: array of `{ dtid, name, minfw }`
  - `categories_updated`: count
  - `devices_updated`: count
  - `rate_limited`: boolean (true if Contents API was rate-limited and raw fallback is available)
  - `post_ota_auto`: boolean (whether triggered automatically after OTA)

### 4.2 C++11 Singleton Rule Compliance (`esp32_wrover` Profile)
- Create a dedicated header `src/DeviceTypeSyncHelper.h` (or class `DeviceTypeSyncHelper`), with the singleton instance `DeviceTypeSyncHelper devTypeSync;` explicitly instantiated in `src/main.cpp` and declared `extern DeviceTypeSyncHelper devTypeSync;` in headers (no `inline` header globals).

---

## 5. Edge Cases & Error Handling

1. **No Wi-Fi / GitHub Unreachable**: Check or sync fails cleanly with a user-readable error; local `.typ` files, `registry.dat`, `categories.dat`, and `network.dat` remain completely untouched.
2. **GitHub API Rate Limit (60 req/hr unauthenticated)**: Falls back gracefully to direct `raw.githubusercontent.com` download-and-compare so users are never stuck.
3. **Corrupted / Partial `.typ` Download**: Staged to `<file>.sync.tmp`, validated for `<template>...</template>` and SHA-1 match (when available); bad downloads are discarded before touching the live `.typ` file.
4. **CRLF vs. LF Local Files**: Any `.typ` previously copied from Windows with CRLF line endings will differ from Git's LF blob SHA-1 on the first sync, download the canonical LF file once, and match identically on all subsequent checks.
5. **Local Files Not in `manifest.json`**: Add/update only — custom or unlisted local `.typ` files and registry entries are never deleted by sync.
6. **Existing Devices with `DT` Port Missing from Template**: `DT` port is always preserved on the device even if a `.typ` file omits `<port>DT</port>`.
7. **Concurrent OTA & Device Type Sync**: Disallow starting Device Type Sync while `otaHelper.isUpdating()` is true, and disallow starting OTA while Device Type Sync is actively writing/applying.
8. **Backward Compatibility**: All existing routes (`/ota/check`, `/ota/start`, `/ota/status`, `/checkdevicestatus`, `/settings`, `/adddevice`) and regression tests (`scripts/test_gateway_harness.py`, `scripts/test_pair_sse.py`) continue to work unchanged.

---

## 6. Verification & Testing Plan

### 6.1 Automated Self-Test (`gateway-test` on `COM17`)
1. Build and flash `gateway-test` via PlatformIO (`pio run -e gateway-test -t upload`), discover IP via SerialWorkBench MCP.
2. Run existing inviolable regression suites:
   - `python scripts/test_gateway_harness.py --ip <ip> --run-suite`
   - `python scripts/test_pair_sse.py <ip>`
3. Run targeted verification of Issue #55 features (against isolated synthetic test devices + snapshot/restore so baseline SD/devices are cleanly restored):
   - Verify `/settings` renders the unified Updates card and JS hooks without errors.
   - Verify `GET /devtypes/check` + `GET /devtypes/status` returns accurate SHA-1 diff counts (and `fw_gated_types` when `simulated_ver=0.0.1` is passed).
   - Verify `POST /devtypes/sync` downloads missing/modified `.typ` files, updates `registry.dat` and `categories.dat`, and re-applies to a synthetic device:
     - Preserves device name, `Configured` status, last raw port values, user-calibrated translation values, and `PipeLine`s.
     - Updates uncalibrated translations, highlights, icons, and entity properties to match the new template.
     - Removes obsolete ports/entities/highlights not in the new template.
   - Verify post-OTA marker flag triggers automatic sync on boot.
4. Run post-test SerialWorkBench panic/error audit (`Guru Meditation`, `Backtrace`, `abort()`, `WDT`, `SD FAIL`).

### 6.2 Human Manual Testing Gate
Pause after self-tests pass for Andrew to verify in browser and on live hardware before any commit/PR.

---

## 7. Confirmed Edge-Case Decisions

1. **Missing Old Local `.typ` Fallback (3-Way Edge Case)**: If a device already exists in `network.dat` and its local `.typ` file is not present on the SD card yet (no old template baseline available), **preserve existing device translation values** (`valueFrom`/`valueTo`) wherever `(port, entityName, transName, transType)` matches the new template.
2. **Existing `New` vs. `Configured` vs. `Ignore` Devices**: Re-apply updated templates to **all** matching devices (`Configured`, `New`, and `Ignore`), strictly preserving each device's status (`Configured` stays `Configured`, `Ignore` stays `Ignore`, `New` stays `New`).
3. **Syncing `Custom` (`dtid = 0`) Devices**: Update `Custom.typ` on SD as normal, but **skip** re-applying `Custom.typ` to already-`Configured` `DT=0` devices so user-customized devices are never overwritten. (Still applies to `New` unconfigured `DT=0` devices.)
4. **Device Type `filename` Changes in `manifest.json`**: When a `dtid` changes its `filename` in `manifest.json`, read the old 3-way baseline via `farmNet->getDeviceType(dtid)->filename` before updating the registry, and leave the old `.typ` file untouched on SD (add/update only).
