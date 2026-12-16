# Plan 043: Gateway & LoRaNetLibrary RX Buffer Bounds and CRC Hardening

## Phase 1: `LoRaNetLibrary` (`fix/lora-rx-bounds-and-crc`)
- `Libraries/LoRaNetLibrary/src/LoRaHelper.h`:
  - Move `static const int MAX_MSG_SIZE = 128;` into `public:` section of `LoraMsg`.
  - Change `SX126x::ReadBuffer(uint8_t *rxData, uint16_t maxLen)` parameter type from `uint8_t` to `uint16_t`.
- `Libraries/LoRaNetLibrary/src/LoRaHelper.cpp`:
  - `SX126x::Receive`: After clearing IRQ flags, return `0` if `irqRegs & (SX126X_IRQ_CRC_ERR | SX126X_IRQ_HEADER_ERR)`.
  - `SX126x::ReadBuffer`: Match `uint16_t maxLen` signature.
  - `LoraMsg::LoraMsg(const uint8_t* encryptedMessage, byte sizeOfMsg)`: Zero-init `message` and `toAddress`; guard `nullptr`; clamp `copyLen` to `MAX_MSG_SIZE`; guard `< 6` bytes before copying `toAddress`.
  - `LoraMsg::encryptMessage()` / `decryptMessage()`: Return early if `currentIndex < 12`; clamp upper loop limit to `MAX_MSG_SIZE`.
  - `LoraMsg::getPortValue(int index)`: Zero-init `PortValue`; guard `index >= 0` and `startIndex + 3 < MAX_MSG_SIZE`.
  - `LoraMsg::numberOfPortValues()`: Clamp upper bound to `MAX_MSG_SIZE` and count only full 4-byte port values (`i + 3 < limit`).

## Phase 2: `LoRaFarmNet` Gateway (`043-gateway-rx-bounds-fix`)
- `Gateway/LoRaNetGateway/src/main.cpp`:
  - Remove unused global `LoraMsg *lMsg;`.
  - Define `constexpr uint8_t MAX_LORA_RX_SIZE = 128;` (aligned with `LoraMsg::MAX_MSG_SIZE`, compatible both before and after `LoRaNetLibrary` merge).
  - Use `uint8_t rxData[MAX_LORA_RX_SIZE];` and `lora.Receive(rxData, sizeof(rxData))`.
  - Reject `rxLen < 16 || rxLen > MAX_LORA_RX_SIZE` with diagnostic log before creating `LoraMsg`.
  - Stack-allocate `LoraMsg rxMsg(rxData, rxLen);` inside `loop()` receive handler.
- `Gateway/LoRaNetGateway/src/FarmNetwork.cpp`:
  - In `messageValid(LoraMsg& msg)`: Return `0` immediately if `msg.getMessageLength() < 16 || npv == 0`.
  - In `processNewMessage()`: Use `Serial.println(...)` for validation status lines (`- Not Valid`, `- Check Sum Valid`, etc.).

## Phase 3: Verification (Test Gateway Only — COM17)
- Build both `gateway-test` and `gateway-release` environments (`pio run`).
- Also verify compilation with the updated local `LoRaNetLibrary`.
- Flash `gateway-test` to Test Gateway (`COM17`) ONLY — never touch Prod Gateway (`COM16`).
- Run `scripts/test_gateway_harness.py` plus edge-case `rawHex` injection (12-byte short frame with 0 ports, invalid checksum frame) and verify zero panics/heap corruption and clean baseline restore.
- Pause for mandatory human manual testing before any commit/push/PR.
