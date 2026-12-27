# MCU Profile: ESP32-WROVER (Tier 2)

## Hardware & Toolchain
- **MCU Target:** ESP32-WROVER (`platform = espressif32`, `board = esp-wrover-kit`, **8 MB PSRAM** mandatory).
- **LoRa Radio:** SX1262 (`Ra-01S` / `Ra-01SCH`) on vSPI.
- **Hardware Addressing:** 6-byte unique MAC read at boot from onboard I2C EEPROM (`24AA025E48`).

## C++11 / PlatformIO Architecture Invariants
- **Global State in `main.cpp` Only:** In this ESP32 PlatformIO C++11 environment, *never* define shared state variables using `inline` in header files. Explicitly instantiate all globals in `main.cpp` and declare `extern` in `.h` headers to guarantee singleton linkage across translation units.

## Crash Diagnostics
- **Offline Backtrace Decoding:** Decode any `Backtrace: 0x...` against `.pio/build/<env>/firmware.elf` using `xtensa-esp32-elf-addr2line -pfiaC -e .pio/build/<env>/firmware.elf <addrs...>` (never open `pio device monitor`; use SerialWorkBench MCP per Tier 1).

## Build / Upload
- Build via PlatformIO (`C:\Users\USER\.platformio\penv\Scripts\platformio.exe run` — check the repo's `platformio.ini` / `RepoRules.md` for specific environment flags).
- Verify target COM port in `platformio.ini` before flashing.

## Self-Test
- Run `pio run` (and any repo-specific automated hardware-in-the-loop test suite defined in the repo's `RepoRules.md`).
