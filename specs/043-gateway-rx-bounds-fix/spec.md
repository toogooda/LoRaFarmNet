# Spec 043: Gateway & LoRaNetLibrary RX Buffer Bounds and CRC Hardening

**Linked Issues:**
- `toogooda/LoRaFarmNet#43`
- `toogooda/LoRaNetLibrary#4`

**Branches:**
- `LoRaFarmNet`: `043-gateway-rx-bounds-fix`
- `LoRaNetLibrary`: `fix/lora-rx-bounds-and-crc`

## Problem Statement
Production Gateway (COM16) crashed with `CORRUPT HEAP: Bad tail at 0x3ffb9e54. Expected 0xbaad5678 got 0xc43ecfd3` and `assert failed: multi_heap_free multi_heap_poisoning.c:259 (head != NULL)` at `main.cpp:657` (`delete lMsg;`) following reception of a noisy LoRa frame (`RSSI: -106 SNR: -29`).

## Requirements
1. **No heap/buffer overflow on oversized packets**: Received LoRa packets > 128 bytes must never overflow `LoraMsg::message[128]`.
2. **Safe handling of short/malformed packets**: Packets < 16 bytes (0 port values) must not trigger out-of-bounds reads or uninitialized `PortValue` access in `LoraMsg` or `FarmNetwork::messageValid()`.
3. **Drop hardware CRC/header errors in `LoRaNetLibrary`**: `SX126x::Receive()` must drop packets where `SX126X_IRQ_CRC_ERR` or `SX126X_IRQ_HEADER_ERR` is set.
4. **100% backward compatibility with field nodes**: Zero wire-protocol changes; Gateway changes must not assume field nodes have been reflashed with updated `LoRaNetLibrary`.
5. **Eliminate per-packet heap churn on Gateway**: Stack-allocate `LoraMsg` inside the receive block in `main.cpp`.
