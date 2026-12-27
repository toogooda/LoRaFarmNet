# Change Specification: 4-Tier Layered Agent Rules & Startup Handshake

**Spec ID:** `044-layered-agent-rules-and-handshake`  
**Target Scope:**
- Global (outside git): `C:\Users\USER\.gemini\GEMINI.md`
- Workspace (`LoRaFarmNet`): `.agents/rules/`, `.agents/profiles/`, and removal of unused Spec Kit scaffolding (`.specify/`, `.agents/skills/speckit/`, `.github/` speckit agents/prompts, `.gemini/commands/speckit.*`) while keeping `specs/`
- Nested Repos (all 10 active repos under `Gateway/`, `Libraries/`, and `Nodes/`): `<Repo>/.agent/rules/RepoRules.md`  
**Created:** 2026-12-27  
**Status:** Approved — In Progress

---

## 1. Problem Statement & Goals

Operating across a multi-repo workspace (`LoRaFarmNet`) containing ESP32 Wi-Fi firmware, ATmega644PA AVR nodes, STM32U073 nodes, and shared libraries currently breaks down in four ways:

1. **Per-repo rules are ignored when the root workspace is open:** Antigravity walks *up* from the active workspace root (`LoRaFarmNet`), never *down* into nested repos (`Gateway/`, `Libraries/`, `Nodes/`). Clicking the bottom-left Git repo selector in the IDE only changes the Git UI — it does not switch the AI's context or load that repo's rules.
2. **Global and workspace files contain conflicting, repo-specific clutter:** `C:\Users\USER\.gemini\GEMINI.md` holds two legacy Conductor checklists plus Gateway-only and AVR-Repeater-only notes; `network_overview.md` and `constitution.md` mandate I2C MAC EEPROMs and `nano64DeepSleep.h` everywhere, which directly contradicts STM32U073 nodes (`UID_BASE` FNV-1a hash + `STM32LowPower`).
3. **No explicit repo-scope lock (especially for shared libraries):** Every session has filesystem visibility across all repos under `LoRaFarmNet`, creating risk of unintended edits to shared libraries (`Libraries/LoRaNetLibrary`, `Libraries/nano64DeepSleep`) or unrelated nodes.
4. **No memory-routing discipline:** Ad-hoc "remember this" requests all landed in global `GEMINI.md`, causing repo/chip specifics to leak into every future session.

### Goals
- Separate agent instructions cleanly into **4 non-overlapping tiers**: **Global → Workspace → MCU Profile → Repo**.
- Enforce a single ordered workflow at Tier 1 (Workspace) so unrelated MCU/repo processes never pollute context and steps are never scattered across tiers.
- Protect all unselected nested repos — especially `Libraries/*` — as strictly read-only unless explicitly added to scope, while allowing lightweight root `LoRaFarmNet` housekeeping (`specs/`, `LoRaFarmNet.code-workspace`, Repo Index) via approved spec + PR.
- Enforce a top-level **Memory-Routing Rule** so every future saved rule/preference goes to the right tier after brief confirmation.
- Establish all 4 tiers across every active repo in the workspace (`Gateway/`, `Libraries/`, `Nodes/`), delivered strictly via feature branches and Pull Requests reviewed and merged by the user.

---

## 2. The 4-Tier Architecture

| Tier | Name | Location | When Loaded | What Belongs Here |
|---|---|---|---|---|
| **Tier 0** | **Global** | `C:\Users\USER\.gemini\GEMINI.md` | Auto-loaded in every session on this PC | Standing guardrails only (no step lists): *"You are working with Andrew."*, machine tool paths, PowerShell `;`, Rule #1 (always PR / human merges), plain text / no popups, stop on discrepancies, never refactor unasked, draft specs as Artifacts until approved (editing/approving spec text ≠ final approval to implement), **Memory-Routing Rule**. Zero LoRaFarmNet or MCU specifics. |
| **Tier 1** | **Workspace** | `LoRaFarmNet/.agents/rules/` | Auto-loaded in every `LoRaFarmNet` session | **Single home for the 15-step ordered workflow** (`workflow_handshake.md`, including repo locking & GitHub issues) + cross-network LoRa protocol invariants, **SerialWorkBench MCP-only serial rule**, & Repo Index (`network_overview.md`). Zero MCU/Wi-Fi/flash specifics. |
| **Tier 2** | **MCU Profile** | `LoRaFarmNet/.agents/profiles/<profile>.md` | Loaded **on demand only** when referenced by a selected repo's `Profile:` header | The ~80% hardware/toolchain rules shared by a chip family or library class (`esp32_wrover.md`, `stm32u073.md`, `avr_atmega644pa.md`, `shared_library.md`), providing plug-in `## Build / Upload` and `## Self-Test` sections for Step 12. |
| **Tier 3** | **Repo** | `<Repo>/.agent/rules/RepoRules.md` (+ optional sibling workflow files like `ai_testing_workflow.md`) | Loaded **on demand only** when that repo is selected in Step 2 (also auto-loads if opened solo) | One-line `Profile: <name>` header + only that repo's ~20% quirks (sleep vs always-on, interrupts, hardware/ports, default branch) plus any repo-specific `## Self-Test` / `## Build / Upload` overrides. |

---

## 3. Guardrails & Ordered Workflow (Tier 0 & Tier 1)

### 3.1 Rule #1 — PR & Human Merge Gate (Tier 0 Global)
- **Every git change in every repo** MUST be delivered on a feature branch via a GitHub Pull Request.
- The AI MUST NEVER merge locally or approve a PR; a human MUST review and merge every PR.
- Only after human merge: switch to the repo's default branch (`main` or `master`), pull, and delete both the local and remote feature branches.

### 3.2 Mandatory Ordered Workflow (Tier 1 Workspace — `workflow_handshake.md`)
1. **Common First:** Start with only Tier 0 (Global) and Tier 1 (Workspace) loaded.
2. **Pick & Lock Repo Scope:** Identify/confirm target nested repo(s). All other nested repos — **and explicitly `Libraries/LoRaNetLibrary` and `Libraries/nano64DeepSleep`** — stay **read-only / out-of-scope** unless explicitly added by Andrew. Root `LoRaFarmNet` non-code housekeeping (`specs/`, `.agents/`, `LoRaFarmNet.code-workspace`) is automatically eligible and may be committed/pushed directly to `master` with Andrew's approval (no feature branch or PR needed, without loading unselected nested repos); `templates/` stays opt-in and requires a feature branch + PR.
3. **Load Selected Repo Rules & Matching MCU Profile (+ Tight Summary):** Read only the selected repo's `<Repo>/.agent/rules/RepoRules.md` + matching `LoRaFarmNet/.agents/profiles/<profile>.md` (+ any secondary workflow file it references). Never load rules or profiles for unselected repos. Print a **tight summary of the loaded MCU Profile and Repo items** (Tier 2 & Tier 3 only — not Tier 0/1) so Andrew can immediately spot anything stale.
4. **Check Local Repo State & Unmerged PRs (Read-Only):** Check branch, uncommitted changes, and any open/unmerged PRs for each selected repo. If clean on the default branch (`main`/`master`) with no open PRs, skip silently; otherwise report the current state to Andrew so he can decide what to do before proceeding.
5. **GitHub Issue Check:** Ask Andrew if a GitHub issue number is being used; if so, retrieve its details (read-only) from **`toogooda/LoRaFarmNet`** (all GitHub issues live in the public top-level `toogooda/LoRaFarmNet` repo so customers can raise and track them — never inside private nested repos).
6. **High-Level Scope:** Start from Andrew's high-level scope prompt (or retrieved GitHub issue).
7. **Interactive High-Level Questions:** Discuss high-level scope/options in plain text (concise, ≤ 3 sentences per point).
8. **Codebase Investigation:** Perform read-only investigation in the relevant code/files.
9. **Draft Spec with Remaining Questions:** Write the draft spec as an Antigravity Artifact (with any remaining open questions) for Andrew's review; copy into the repo's `specs/` folder only once approved.
10. **Work Through Questions One at a Time & Sync GitHub Issue on Approval:** Resolve remaining questions and spec revisions one by one until Andrew explicitly gives final approval of the spec. Once approved, update the linked GitHub issue on **`toogooda/LoRaFarmNet`** with the approved spec (or create a new issue on `toogooda/LoRaFarmNet` if one does not yet exist).
11. **Feature Branch & Implementation:** Once Andrew approves the spec, start a new feature branch (named to match the spec) and apply the approved changes.
12. **Agent Self-Test:** Run self-testing per the loaded Tier 2 Profile / Tier 3 `RepoRules.md` (`## Self-Test` / `## Build / Upload` sections) before Andrew's manual testing.
13. **Manual Testing Gate by Andrew:** Pause for Andrew's manual testing and provide a concise **bullet-point reminder of what changed**. Do not commit, push, or open a PR yet.
14. **Approval → Issue Update & Close → Commit / Push / PR:** Once Andrew approves after testing, update and close the linked GitHub issue on **`toogooda/LoRaFarmNet`**; then ask Andrew for permission to commit, push, and open the PR (human always reviews and merges).
15. **Post-Merge Choice:** Once Andrew tells you the PR is merged, offer him the choice to clean up the branch (switch to default branch, pull, delete local & remote feature branches) or continue with more work.

### 3.3 Memory-Routing Rule (Tier 0 Global)
Whenever the user asks to save a rule, preference, or memory:
- Do **not** blindly append to `C:\Users\USER\.gemini\GEMINI.md`.
- Recommend the right tier and briefly ask the user to confirm from the 4-tier list:
  1. **Global** (`~/.gemini/GEMINI.md`) — machine / all workspaces
  2. **Workspace** (`LoRaFarmNet/.agents/rules/`) — all LoRaFarmNet repos
  3. **MCU Profile** (`LoRaFarmNet/.agents/profiles/<profile>.md`) — all repos using that chip/class
  4. **Repo** (`<Repo>/.agent/rules/RepoRules.md`) — this specific repo only

### 3.4 Communication & Approval Boundaries (Tier 0 Global)
- **Plain text only:** NEVER use `ask_question` / multiple-choice popups.
- **Concise discussion:** During initial design discussion, keep explanations brief (≤ 3 sentences per point) and save full detail for the spec.
- **Explicit approval before mutations:** Never execute mutating actions (git/GitHub repo or branch changes, directory moves, code/config edits) without laying out the exact planned actions and receiving explicit approval ("go") after discussion is settled. Answering a preference question during discussion — or approving text edits inside a draft spec — is **NOT** final approval of the spec or permission to execute.
- **Draft specs as Artifacts:** Always draft and iterate specs as Antigravity Artifacts for clean rendered review; only write the finalized `spec.md` into the repo's `specs/` folder once Andrew approves it.
- **Stop on discrepancies:** If the user disagrees with an assumption or flags an unexpected state (e.g., expecting a PR to already be merged), stop immediately, perform read-only verification only, report exact state, and wait.

---

## 4. Complete Audit & Migration Map of Existing `.md` Files

Every existing rule/item found across all levels has been audited and assigned to exactly one tier:

### 4.1 `C:\Users\USER\.gemini\GEMINI.md` (Tier 0 Global — Cleanup)
| Existing Item in `GEMINI.md` | Action | Destination / Rationale |
|---|---|---|
| **Add:** User identity: *"You are working with Andrew."* | **Add (top of file)** | Tier 0 Global (standing guardrail) |
| `gh.exe` path (`C:\Program Files\GitHub CLI\gh.exe`) | **Keep** | Tier 0 Global (machine-wide tool path) |
| `platformio.exe` path (`C:\Users\USER\.platformio\penv\Scripts\platformio.exe`) | **Keep** | Tier 0 Global (machine-wide tool path) |
| Windows PowerShell 5.1 rule (no `&&`, use `;`) | **Keep** | Tier 0 Global (OS/shell invariant) |
| Never use `ask_question` popups | **Keep** | Tier 0 Global (standing guardrail) |
| Never mutate without explicit approval ("go") after discussion (and approving spec text edits ≠ final spec approval) | **Keep & tighten** | Tier 0 Global (standing guardrail) |
| Stop on discrepancies / read-only checks only | **Keep** | Tier 0 Global (standing guardrail) |
| Rule #1: Always PR, human merges, never merge locally, delete local & remote branches when cleaning up after merge | **Keep & promote to top** | Tier 0 Global (standing guardrail) |
| Ask before creating feature branches / before pushing / before source code edits | **Move to Tier 1 workflow** | Tier 1 Workspace (`workflow_handshake.md` — keeps ordered process in one place) |
| Update/close associated GitHub issue when task originates from an issue | **Move to Tier 1 workflow** | Tier 1 Workspace (`workflow_handshake.md` Steps 5 & 14 — workspace-level process) |
| **Add:** Concise discussion rule (≤ 3 sentences per point before spec) | **Add** | Tier 0 Global (standing guardrail) |
| **Add:** Draft specs as Antigravity Artifacts until approved; write final `spec.md` to repo only after approval | **Add** | Tier 0 Global (standing guardrail) |
| **Add:** Never refactor or rewrite anything unless asked; when moving/merging code, copy exactly with no recreation (migrated from `constitution.md`) | **Move** | Tier 0 Global (standing guardrail) |
| **Add:** Memory-Routing Rule (4-tier prompt before saving memories) | **Add** | Tier 0 Global (standing guardrail) |
| Two duplicate "Mandatory Workflow Checklist" / "Comprehensive Mandatory Workflow Checklist" Conductor blocks & Conductor track archival/tracks.md rules | **Remove** | Legacy Conductor admin (user confirmed removal) |
| `"Device Type Port" named "DT" in SensorValues` | **Move** | Tier 1 Workspace (`network_overview.md` — shared frame protocol convention) + Tier 3 `Gateway` (`RepoRules.md` for Gateway parsing context) |
| `"Device Type Registry" stored in /lfm/devtypes/registry.dat` | **Move** | Tier 3 `Gateway/LoRaNetGateway/.agent/rules/RepoRules.md` (Gateway SD storage only) |
| `LoraRepeater slow ISP upload speed (-B 10 or -B 5 with AVRISP mkII)` | **Move** | Tier 3 `Nodes/LoraNodeRepeater/.agent/rules/RepoRules.md` (AVR repeater hardware quirk only) |

### 4.2 `LoRaFarmNet/.agents/rules/network_overview.md` (Tier 1 Workspace — Slim & Fix Contradictions)
| Existing Item in `network_overview.md` | Action | Destination / Rationale |
|---|---|---|
| Binary Message Frame Protocol (6B Src, 6B Dst, N×4B payload, `MI` first, `CS` last, 2-char port keys) | **Keep** | Tier 1 Workspace (`network_overview.md`) |
| `DT` port convention (moved from `GEMINI.md`) | **Add** | Tier 1 Workspace (`network_overview.md` — used across nodes & Gateway) |
| Unique 6-byte hardware MAC, never hardcode IDs/MACs | **Keep (fix wording)** | Remove "from onboard I2C EEPROM" from Tier 1; state only "unique 6-byte hardware MAC derived at boot". Move mechanism to Tier 2 profiles (I2C EEPROM vs STM32 `UID_BASE`). |
| Power topology & sleep policy overview (supercap sleeping nodes vs always-on Gateway / Dual Gate / Repeaters; power-gate peripherals; no blocking `delay()` without `// AI-PROTECT:`) | **Keep (fix wording)** | Remove `nano64DeepSleep.h` mandate from Tier 1; defer sleep library to Tier 2 profiles. |
| Messaging & ACK policy (Best-effort default; Always-On config ACK; Button node ACK) | **Keep** | Tier 1 Workspace (`network_overview.md`) |
| Shared Core Libraries overview (`LoRaNetLibrary`: `Ra01S.h`, `LoRaHelper.h`, `LoraMsg.h`) | **Keep (remove AVR-only `nano64DeepSleep.h` from "all nodes")** | Clarify `nano64DeepSleep` is AVR-only (in `avr_atmega644pa.md`). |
| **Add:** Serial monitoring rule — **SerialWorkBench MCP only**; forbid `pio device monitor`, `pyserial`, PowerShell `SerialPort`, PuTTY, or any direct serial tool that locks COM ports | **Add** | Tier 1 Workspace (`network_overview.md` — applies to all boards in the workspace) |
| MCU Targets list (ESP32-WROVER PSRAM, ATmega644PA) | **Replace with Repo Index table** | Replace MCU details with lightweight **Repo Index** table mapping every repo path → `RepoRules.md` + `Profile` name (pointers only). Move MCU details into Tier 2 profiles. |
| Direct link to Gateway `ai_testing_workflow.md` | **Move to Repo Index / Gateway `RepoRules.md`** | Prevents Gateway HIL details from pulling focus on non-Gateway tasks; Gateway `RepoRules.md` already links it. |

### 4.3 `LoRaFarmNet/.agents/rules/workflow_handshake.md` (Tier 1 Workspace — New File)
- **Single home for the 15-Step Ordered Workflow** (§3.2) in generic, tool-agnostic terms — including repo locking, open-PR check, GitHub issue steps, manual testing gate, and post-merge choice.
- Defines **Repo Scope Isolation** (unselected nested repos and `Libraries/*` strictly read-only unless explicitly added; root `LoRaFarmNet` housekeeping automatically eligible for `specs/`, `LoRaFarmNet.code-workspace`, and Repo Index via approved spec + PR; `templates/` stays opt-in).
- Step 12 (*Agent Self-Test*) plugs in the `## Self-Test` / `## Build / Upload` sections from the loaded Tier 2 Profile and Tier 3 `RepoRules.md` so no platform-specific commands live in Tier 1.

### 4.4 Unused Spec Kit Files (Remove & Migrate Useful Rules into Tiers 0–3)
`specs/` (all historical and future `spec.md` files) is **kept intact**. All unused Spec Kit tooling scaffolding is removed so `.agents/rules/` is the single source of truth at Workspace level:
- **Remove:** `.specify/` (including `.specify/memory/constitution.md`, templates, scripts, manifests), `.agents/skills/speckit/`, `.github/agents/speckit.*`, `.github/prompts/speckit.*`, and `.gemini/commands/speckit.*`.

Every useful rule from `.specify/memory/constitution.md` is preserved in its exact tier:
| Existing Item in `constitution.md` | Action | New Home |
|---|---|---|
| Never refactor/rewrite unless asked; copy code verbatim when moving/merging | **Move** | Tier 0 Global (`GEMINI.md`) |
| Mandatory Human Manual Testing Gate, GitHub issue lifecycle, feature branch naming & generic self-test gate | **Move** | Tier 1 Workspace (`workflow_handshake.md` — single home for ordered workflow) |
| `pio run` build gate per platform | **Move** | Tier 2 MCU Profiles (`LoRaFarmNet/.agents/profiles/*.md` `## Self-Test`) |
| Fixed-Pair Binary Frame (`MI`..`CS`), ACK policy, power/sleep invariants, 6B unique hardware MAC invariant | **Already covered (dedupe)** | Tier 1 Workspace (`network_overview.md`) |
| MCU target & sleep library specifics (ESP32-WROVER, ATmega644PA/`nano64DeepSleep`, STM32U073/`STM32LowPower`) | **Move** | Tier 2 MCU Profiles (`LoRaFarmNet/.agents/profiles/*.md`) |
| Gateway HIL build/flash/IP regex/dual-surface test steps & `/lfm/devtypes/registry.dat` | **Move / Already covered** | Tier 3 `Gateway/LoRaNetGateway/.agent/rules/` (`RepoRules.md` + `ai_testing_workflow.md`) |
| AVR Repeater slow ISP upload (`-B 10` / `-B 5`) | **Move** | Tier 3 `Nodes/LoraNodeRepeater/.agent/rules/RepoRules.md` |
| Conductor track documentation reference | **Remove** | Legacy Conductor admin (retired) |

### 4.5 Tier 2 MCU Profiles (`LoRaFarmNet/.agents/profiles/` — 4 New Files)

1. **`LoRaFarmNet/.agents/profiles/esp32_wrover.md`**
   - Target: ESP32-WROVER (`espressif32`, `board = esp-wrover-kit`, 8 MB PSRAM).
   - Radio: Ra-01S / Ra-01SCH (SX1262) on vSPI.
   - Addressing: 6-byte MAC via onboard I2C EEPROM (`24AA025E48`).
   - Architecture invariants: C++11 PlatformIO global state rule (no `inline` header globals — instantiate in `main.cpp`, `extern` in `.h`).
   - Crash diagnostics: Offline `xtensa-esp32-elf-addr2line` backtrace decoding against `firmware.elf` (SerialWorkBench MCP rule lives at Tier 1).

2. **`LoRaFarmNet/.agents/profiles/stm32u073.md`**
   - Target: STM32U073C8T6 (`ststm32`, `board = genericSTM32U073C8T`, Arduino framework, `lib_extra_dirs = ../../Libraries`).
   - Clock & I2C: 8 MHz HSE crystal with HSI/2 fallback (`SystemClock_Config()` in `STM32Helpers.h`); precomputed `I2C_TIMING_SM/FM/FMP` build flags in `platformio.ini` (bypassing `i2c_computeTiming()` ~2.3 s boot stall; must recalculate if PCLK1 ≠ 8 MHz).
   - Addressing: 6-byte MAC derived via 64-bit FNV-1a hash of 96-bit silicon `UID_BASE` (`getUniqueMac()` — NO I2C MAC EEPROM).
   - Power & Peripherals (PCB v2.0): Active-HIGH TPS22917 load switches (`LPWR=PB10`, `SPWR=PA15`); INA226 rails (Solar `0x41`/`0x45`, Cap `0x42`/`0x46`, P2 `0x43`/`0x47`, standard + clone address fallback).
   - Sleep & Watchdog (when repo sleeps): `STM32LowPower` Stop 2 + `STM32RTC`; `IWatchdog` with one-time auto-programmed Option Bytes (`OB_IWDG_STOP_FREEZE` + `OB_BOR_ENABLE` + `OB_BOR_LEVEL_3` ~2.8 V); preserve `PA13/PA14` (SWD), `PC14/PC15` (LSE), `PF0/PF1` (HSE), `PF2/PF3` (NRST/BOOT0), and `LPWR`/`SPWR` in `sleepPins()`.
   - **Sleep Library Discipline (No HAL Hacks):** `STM32LowPower` is rock-solid — do **not** try to hack around sleep issues using raw STM32 HAL commands; research and use the `STM32LowPower` API properly instead.
   - **Don't Block WDT:** Keep awake execution bounded and reload `IWatchdog` regularly so long/blocking loops never starve the watchdog.
   - `## Build / Upload` & `## Self-Test`: `upload_protocol = stlink`; `pio run` compilation gate.

3. **`LoRaFarmNet/.agents/profiles/avr_atmega644pa.md`**
   - Target: ATmega644PA / MightyCore (`atmelavr`, `board = ATmega644P`, 8 MHz external oscillator).
   - Addressing: 6-byte MAC from onboard I2C EEPROM at boot.
   - Radio: SX126x / Ra-01S via `LoRaNetLibrary`.
   - **Very Limited Memory (RAM/Flash):** Keep footprint minimal — avoid `String` heap fragmentation, large stack buffers, and unnecessary RAM allocations (use `F()` / `PROGMEM` where appropriate).
   - **Don't Block WDT:** Keep loops bounded and never block long enough to starve or trip the Watchdog Timer.
   - Sleep (when repo sleeps): `nano64DeepSleep.h` (`POWER_DOWN` WDT cycles, 15 min default), GPIO power-gate peripherals off before sleep, no blocking `delay()` without `// AI-PROTECT:`.
   - `## Build / Upload` & `## Self-Test`: `upload_protocol = avrispmkII` (`usb`); `pio run` compilation gate.

4. **`LoRaFarmNet/.agents/profiles/shared_library.md`**
   - **High-Impact Change Control:** Shared library edits ripple across multiple consumer repos. Never modify a shared library unless explicitly included in the session's approved repo scope.
   - **Cross-Platform Compatibility Gate:** Verify that API, header, and `#ifdef` changes remain compatible across all supported target platforms listed in the library's `RepoRules.md` (and verify compilation with `pio run` against affected consumer repos when requested/applicable).
   - **No Unrequested Refactoring:** Preserve public signatures and binary wire compatibility (`LoraMsg` framing, CRC, encryption) unless explicitly specced.

### 4.6 Tier 3 Repo Rules (`<Repo>/.agent/rules/RepoRules.md` — All 10 Nested Repos)

> **Frontmatter note:** Keep `trigger: always_on` on `<Repo>/.agent/rules/RepoRules.md` (matching existing Gateway convention) so it works seamlessly if a repo is ever opened as a standalone window, while remaining dormant until selected when working from `LoRaFarmNet`.

| Repo | Default Branch | `Profile:` | Key Repo-Specific Quirks (~20%) |
|---|---|---|---|
| `Gateway/LoRaNetGateway` | `master` | `esp32_wrover` | **Update existing `RepoRules.md`:** Add `Profile: esp32_wrover`; move chip-generic ESP32 basics to profile; keep Always-On (never sleeps), BLE/Wi-Fi/Web/MQTT/SD, `Next`-pointer linked lists, `DT` port + `/lfm/devtypes/registry.dat` (moved from `GEMINI.md`), `loadNetwork()` `clearDevices()`, OTA release automation & PowerShell single-quoted backtick safety, and link to `ai_testing_workflow.md` (`gateway-test`, `COM17` Test vs `COM16` Prod, dual-surface harness). Keep `ai_testing_workflow.md` unchanged. |
| `Libraries/LoRaNetLibrary` | `main` | `shared_library` | **Create:** Shared `SX126x`/`Ra01S`, `LoRaHelper`, `LoraMsg`. Consumers: ESP32 (`LoRaNetGateway`), ATmega644PA (AVR nodes), and STM32U073 (`STM32LoRaNode*`). Bounded timeouts only (no `while(1)` traps that leave radio powered on). |
| `Libraries/nano64DeepSleep` | `main` | `shared_library` | **Create:** AVR-only (`ATmega644PA`) WDT deep sleep, light sleep, external interrupts (`INT0`–`INT2`), `EIFR` clearing, magnetic reed packaging toggle. Consumers: sleeping AVR nodes only (not ESP32 or STM32). |
| `Nodes/STM32LoRaNode` | `main` | `stm32u073` | **Create:** Water tank level sensor (`DT = 21`, replacing AVR `LoraNodeWaterTankLevel`). Sleeps (Stop 2: 15m day / 30m night, timer-only wakeup; `ENABLE_EXT_WAKEUP` off). Tiered supercap protection (`>= 4.0 V` sensor, `>= 3.4 V` TX), adaptive water-sensor settle on `P2` INA226, Option A `ER` fault bitmask + `RR` boot reset reason. `COM15` @ 115200. |
| `Nodes/LoraNodeButton` | `main` | `avr_atmega644pa` | **Create (starter):** Sleeping remote button node. External button wake interrupt. **ACK Exception:** MUST wait for Gateway ACK before returning to deep sleep. `COM3` @ 115200. |
| `Nodes/LoraNodeDualGateController` | `master` | `avr_atmega644pa` | **Create (starter):** **Always-On (NEVER enters deep sleep)** — 5 V gate controller hardware. **ACK Exception:** Gateway config payloads require explicit response ACK. `COM5` @ 9600. |
| `Nodes/LoraNodeDualPIR` | `master` | `avr_atmega644pa` | **Create (starter):** Sleeping Dual PIR motion sensor node. External PIR wake interrupts + HTU21D + INA226. Best-effort TX (no ACK). `COM3` @ 115200. |
| `Nodes/LoraNodeRepeater` | `master` | `avr_atmega644pa` | **Create (starter):** **Always-On (NEVER enters deep sleep)** — LoRa packet repeater. **Slow ISP Upload Quirk (moved from `GEMINI.md`):** requires slow AVRISP mkII ISP speed (100–200 kHz, `-B 10` or `-B 5`). Gateway config ACK required. `COM7` @ 9600. |
| `Nodes/LoraNodeVictron` | `main` | `avr_atmega644pa` | **Create (starter):** Sleeping Victron VE.Direct serial telemetry node + HTU21D. Best-effort TX (no ACK). `COM7` @ 9600. |
| `Nodes/LoraNodeWaterTankLevel` | `master` | `avr_atmega644pa` | **Create (starter):** Legacy AVR water tank level node (sleeping, HTU21D + INA226 + water sensor, best-effort TX; being phased out in favor of STM32 water tank node). `COM7` @ 9600. |

---

## 5. Git & PR Delivery Plan (Rule #1 — Zero Exceptions)

Because Tier 1/2 lives in `LoRaFarmNet` and Tier 3 lives inside each nested repo, execution (once this spec is approved) will follow Rule #1 strictly in **every** affected git repo:

1. **Pre-execution Cleanliness Check (Read-Only):**
   - Current audit noted uncommitted changes or non-default branches in:
     - `LoRaFarmNet` (currently `master`, `dirty=2` — includes untracked `specs/042-stm32-watertank-hardening/`, `specs/044-layered-agent-rules-and-handshake/`, and `M Libraries/LoRaNetLibrary`)
     - `Gateway/LoRaNetGateway` (currently `master`, `dirty=3`)
     - `Nodes/LoraNodeRepeater` (currently `master`, `dirty=1`)
     - `Nodes/LoraNodeWaterTankLevel` (currently on branch `fix/power-settling-delays`, clean)
   - Before branching any repo that has uncommitted work or a non-default branch, inspect and confirm with the user how to keep existing work cleanly isolated.
2. **Tier 0 (`C:\Users\USER\.gemini\GEMINI.md`):** Outside git — explain exact diff and apply only after approval.
3. **Tier 1 + Tier 2 (`LoRaFarmNet` repo):**
   - Ask permission → create feature branch `044-layered-agent-rules-and-handshake` from `master` → apply changes → user reviews → push & open PR → human merges → switch to `master`, pull, delete local & remote branch.
4. **Tier 3 (each nested repo — `Gateway`, `Libraries/*`, `Nodes/*`):**
   - Ask permission → create feature branch `044-layered-agent-rules-and-handshake` from each repo's default branch (`main` or `master`) → add/update `.agent/rules/RepoRules.md` only (zero firmware/source edits) → user reviews → push & open PR per repo → human merges → switch to default branch, pull, delete local & remote branch.
   - *(Note: PRs can be batched cleanly — e.g. Tier 0 + Tier 1/2 + active repos first, then the remaining AVR starter PRs — or done in one coordinated pass, per user preference during review.)*

---

## 6. Out of Scope
- All human-facing `README.md` files across all repos.
- Legacy `Nodes/LoraNodeDualGateController/conductor/` directory.
- Any firmware, `src/`, `include/`, or `platformio.ini` changes.
- `Gateway/LoRaNetGateway/.agent/rules/ai_testing_workflow.md` (kept intact and referenced by Gateway's `RepoRules.md`).
- Renaming `Nodes/STM32LoRaNode` → `Nodes/STM32LoRaNodeWaterTankLevel` and creating `Nodes/STM32LoRaNodeRepeater` (deferred until this spec is completed and merged, then re-specced using the new handshake).
- Designing the user's preferred lightweight spec workflow in detail (to be discussed separately as noted by the user).

---

## 7. Verification & Success Criteria
- **SC-001 (Zero Contradictions & Single Source of Truth):** Unused Spec Kit scaffolding (`.specify/`, `.agents/skills/speckit/`, `.github/` speckit files, `.gemini/commands/speckit.*`) is removed while `specs/` remains intact; neither `C:\Users\USER\.gemini\GEMINI.md` nor `LoRaFarmNet/.agents/rules/*` contains Conductor checklists, AVR `-B 10` upload flags, Gateway `registry.dat` paths, or false blanket claims that all nodes use I2C MAC EEPROMs or `nano64DeepSleep.h`.
- **SC-002 (Complete 4-Tier Coverage):** All 4 profiles exist in `LoRaFarmNet/.agents/profiles/`, all 10 nested repos contain `.agent/rules/RepoRules.md` with a valid `Profile:` header matching an existing profile, and `network_overview.md`'s Repo Index matches all 10 repos accurately.
- **SC-003 (Handshake Walkthrough Check):** Dry-run verification of the 4-step handshake for 3 distinct targets (`Gateway/LoRaNetGateway`, `Nodes/STM32LoRaNode`, `Nodes/LoraNodeRepeater`) confirms only the selected repo's `RepoRules.md` and matching profile are loaded, `Libraries/*` is explicitly listed as locked read-only, and zero conflicting chip/Wi-Fi rules appear.
- **SC-004 (Rule #1 Compliance):** Every modified git repo's changes are delivered via feature branch `044-layered-agent-rules-and-handshake` + PR, merged manually by the user, followed by local and remote branch cleanup.
