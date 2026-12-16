# Feature Specification: Gateway–Repeater State Resync & Repeater EEPROM Persistence

**Feature Branch**: `045-gateway-repeater-resync`  
**Created**: 2026-12-17  
**Status**: Planned  
**Input**: GitHub Issue #45 ("Feature: Keep Gateway and Repeaters in Sync (Resync Button & Reliable Sync Protocol)")  
**Target Repositories**:
- `toogooda/LoRaNetRepeaterNode` ([Nodes/LoraNodeRepeater](file:///c:/Users/USER/Projects/LoRaFarmNet/Nodes/LoraNodeRepeater))
- `toogooda/LoRaNetGateway` ([Gateway/LoRaNetGateway](file:///c:/Users/USER/Projects/LoRaFarmNet/Gateway/LoRaNetGateway))

---

## Overview
Solar-powered Repeaters currently store `routedNodes[10]` only in RAM, so any brownout/reboot clears their repeating table while `routingEnabled` remains enabled in EEPROM. In addition, when multiple gateways (e.g., Prod and Test) operate on the same network or packets are missed, Gateway and Repeater state (`RE`, `RI`, `routedNodes`) can drift out of sync with no recovery path.

This feature adds:
1. **Repeater EEPROM Persistence**: Save/load `routedNodes[10]` via compact, portable `loadRoutedNodes()` / `saveRoutedNodes()` helpers so Repeaters retain their routing table across solar power cycles.
2. **Gateway–Repeater Pull Resync**: A **Resync** button next to **Enable Router** on the Gateway Device Edit page that pulls the Repeater's live `RE`, `RI`, and active `routedNodes` using a reliable, per-frame ACKed, non-blocking protocol that tolerates interleaved LoRa traffic.
3. **Peer-to-Peer Randomized `routerID` Allocation (`100–199`)**: Replace sequential `routerID` allocation with random unused ID selection in `100–199`, bound Repeater stagger delay to `10 + ((routerID - 100) % 15)` seconds, and reconcile `RI` on Resync (adopt if free locally; assign & Welcome a new random unused ID if colliding or unset).

---

## Over-the-Air Resync Protocol

All frames follow the standard LoRaFarmNet binary protocol (`MI` first, `CS` last).

| Direction | Purpose | Ports |
|---|---|---|
| Gateway → Repeater | Trigger Resync | `MI`, `DT: 999`, `SY: 1`, `CS` |
| Repeater → Gateway | Frame `1 of N` (Header) | `MI`, `SY: 1`, `ST: N`, `RE: 0\|1`, `RI: routerID`, `CS` |
| Repeater → Gateway | Frame `k of N` (`k = 2..N`, Node) | `MI`, `SY: k`, `ST: N`, `M1`, `M2`, `M3`, `RF: routeFrom`, `CS` |
| Gateway → Repeater | Per-Frame ACK | `MI`, `DT: 999`, `SY: 255`, `SA: k`, `CS` |

- `N = 1 + activeRoutedNodeCount`. When `0` nodes are active, `N = 1` (single header frame `SY: 1, ST: 1`).
- **Gateway Initial Request Timer**: 10s per attempt, up to 3 attempts waiting for `SY: 1, ST: N`.
- **Gateway Overall Sync Timer**: Once `SY: 1, ST: N` is received, cancel initial-request retries and enforce a 15s overall deadline for all `N` frames.
- **Repeater Per-Frame Retry**: Non-blocking state machine in `loop()` — up to 3 attempts total per frame (same `MI`), waiting 4s (8 × 500ms ticks) between attempts for `[SY: 255, SA: k]`, then aborting cleanly if unacknowledged.
- **Duplicate `MI` Handling (Option A)**: Gateway deduplicates resends via `MI` (no duplicate staged nodes) **and re-sends `[SY: 255, SA: k]`** so a lost ACK does not stall the Repeater.

---

## Functional Requirements
- **FR-001 (Repeater Persistence)**: Persist `routedNodes[10]` in EEPROM starting at offset `20` (magic byte `0xA5` + 10 × 8-byte entries: `address[6]`, `uint8_t routeFrom`, `uint8_t active`) using `EEPROM.update()`, wrapped in `loadRoutedNodes()` / `saveRoutedNodes()`.
- **FR-002 (Repeater Stagger Delay)**: Update repeat delay calculation from `10 + (routerID - 100)` to `10 + ((routerID - 100) % 15)` seconds (20–48 loop ticks).
- **FR-003 (Repeater Sync State Machine)**: Handle `SY: 1` by snapshotting active `routedNodes`, sending `1 of N` header (`RE`, `RI`) then `2..N` node frames (`M1..M3`, `RF`), waiting non-blockingly for `[SY: 255, SA: k]` with up to 3 attempts per frame using fixed `MI`. Keep implementation lean (pure integer, no extra libraries).
- **FR-004 (Gateway Random `routerID`)**: Assign random unused `routerID` in `100–199` via `pickRandomUnusedRouterID()` on initial router discovery and on Resync `RI` collision/unset.
- **FR-005 (Gateway Sync Session & Atomic Commit)**: Stage incoming `SY`/`ST` frames in a temporary sync buffer, process all other LoRa messages normally, and atomically commit `RE`, reconciled `RI` (adopt if valid & unused; else assign random unused + `sendRouterWelcome()`), and `routedNodes` (retaining unknown MACs as hex) + `saveNetwork()` only once all `N` frames arrive within the 15s window.
- **FR-006 (Gateway UI)**: Add **Resync** button next to **Enable Router** on router Device Edit screen, wired to `/device?deviceid=<mac>&resync=1` and `/device?deviceid=<mac>&dismissresync=1`, showing `Resyncing (k/N)...` spinner (disabling Enable/Add/Remove/Clear while active) and `Resync Failed` with Retry/Dismiss on timeout.
