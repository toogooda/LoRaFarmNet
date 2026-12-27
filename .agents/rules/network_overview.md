# Global Network Operational Rules & Framing Invariants (Tier 1)

## Hardware Addressing
- Every node derives a unique **6-byte hardware MAC address** at boot (mechanism defined in each MCU profile — e.g. I2C EEPROM or silicon UID hash).
- Never hardcode device IDs or MAC addresses in source code.

## Power & Sleep Policy Overview
- **Supercapacitor Power Topology:** Sleeping field nodes run battery-free on 10–15 F supercapacitors; minimizing awake time and radio airtime is CRITICAL.
- **Always-On Nodes:** `LoRaNetGateway`, `LoraNodeDualGateController`, and Repeater nodes MUST NEVER enter deep sleep.
- **Sleeping Nodes:** Switch off peripheral/sensor power via GPIO power gates before sleep entry. NO blocking `delay()` calls on sleeping nodes unless protected by an explicit inline `// AI-PROTECT:` hardware-settling comment. (Sleep library & timer specifics live in each MCU profile.)

## Binary Message Frame Protocol
Over-the-air messages follow a fixed-pair binary stream (no length byte). Stream parsing terminates strictly at the mandatory `CS` checksum key pair.

| Offset | Field | Size | Requirement |
|---|---|---|---|
| `0x00` | Source Address | 6 Bytes | Source device hardware MAC |
| `0x06` | Destination Address | 6 Bytes | Target device hardware MAC |
| `0x0C` | Payload Stream | N × 4 Bytes | Stream of `[2-Byte ASCII Key]` + `[2-Byte uint16_t Value]` |
| End | Checksum (`CS`) | 4 Bytes | Mandatory `CS` key + `uint16_t` calculated CRC (terminates stream) |

### Key & Payload Conventions
- **`MI`** (`uint16_t`): Message ID — **MUST be the first pair** in the payload stream.
- **`CS`** (`uint16_t`): Checksum — **MUST be the final pair** in the payload stream.
- **`DT`** (`uint16_t`): Device Type Port — identifies the sender's device type ID in the `SensorValues` list.
- **Port Identifiers:** 2-character ASCII identifiers map directly to `SensorValues` (e.g., `SC` = supercap mV, `SV` = solar mV, `AD` = ADC/tank sensor, `G1` = gate position).

## Messaging & ACK Policy
- **Default Sensor Policy (Best-Effort):** Transmit once, **NO ACK expected**, immediately return to deep sleep.
- **ACK Exception 1 (Always-On Devices):** Gateway configuration payloads targeting Always-On nodes require an explicit response ACK.
- **ACK Exception 2 (Remote Buttons):** Button nodes MUST wait for a Gateway ACK before returning to deep sleep.

## Shared Core Radio Library
- All transceivers build on `Libraries/LoRaNetLibrary` (`Ra01S.h`, `LoRaHelper.h`, `LoraMsg.h`).
- `Libraries/nano64DeepSleep` is AVR-only (see `avr_atmega644pa` profile).

## Serial Monitoring Rule (SerialWorkBench MCP Only)
- **NEVER** open COM ports directly using `pio device monitor`, `pyserial`, PowerShell `SerialPort`, PuTTY, or any other serial tool that locks COM ports.
- Always use the `serialworkbench` MCP server tools so flashing stays conflict-free via SerialWorkBench Auto-Flash.

## Repo Index (Load Selected Repo Only — Step 3)
| Repo Path | Repo Rules | MCU Profile |
|---|---|---|
| `Gateway/LoRaNetGateway` | `Gateway/LoRaNetGateway/.agent/rules/RepoRules.md` | `esp32_wrover` |
| `Libraries/LoRaNetLibrary` | `Libraries/LoRaNetLibrary/.agent/rules/RepoRules.md` | `shared_library` |
| `Libraries/nano64DeepSleep` | `Libraries/nano64DeepSleep/.agent/rules/RepoRules.md` | `shared_library` |
| `Nodes/STM32LoRaNodeWaterTankLevel` | `Nodes/STM32LoRaNodeWaterTankLevel/.agent/rules/RepoRules.md` | `stm32u073` |
| `Nodes/STM32LoRaNodeRepeater` | `Nodes/STM32LoRaNodeRepeater/.agent/rules/RepoRules.md` | `stm32u073` |
| `Nodes/LoraNodeButton` | `Nodes/LoraNodeButton/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
| `Nodes/LoraNodeDualGateController` | `Nodes/LoraNodeDualGateController/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
| `Nodes/LoraNodeDualPIR` | `Nodes/LoraNodeDualPIR/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
| `Nodes/LoraNodeRepeater` | `Nodes/LoraNodeRepeater/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
| `Nodes/LoraNodeVictron` | `Nodes/LoraNodeVictron/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
| `Nodes/LoraNodeWaterTankLevel` | `Nodes/LoraNodeWaterTankLevel/.agent/rules/RepoRules.md` | `avr_atmega644pa` |
