# Profile: Shared Library (Tier 2)

## High-Impact Change Control (CRITICAL)
- Shared library changes ripple across multiple consumer repos (Gateway and/or field nodes).
- NEVER modify files in a shared library repo unless it was explicitly unlocked in Step 2 of the workflow.
- **No Unrequested Refactoring:** Preserve public signatures, header includes, and binary wire compatibility (`LoraMsg` framing, CRC, encryption) unless explicitly specified in an approved spec.

## Cross-Platform Compatibility
- Check the consumer target platforms listed in this library's `RepoRules.md` (e.g. ESP32, ATmega644PA, STM32U073).
- Keep platform-specific APIs cleanly guarded (`#ifdef`) and avoid unbounded `while(1)` loops that can hang nodes or leave radio power gates switched ON.

## Self-Test
- Verify compilation (`pio run`) against affected consumer repo(s) (check `RepoRules.md` for consumer list) before pausing for Andrew's manual verification.
