# MCU Profile: ATmega644PA (Tier 2)

## Hardware & Toolchain
- **MCU Target:** `ATmega644PA` / MightyCore (`platform = atmelavr`, `board = ATmega644P`, 8 MHz external oscillator, Arduino framework).
- **Hardware Addressing:** 6-byte unique MAC read at boot from onboard I2C EEPROM.
- **LoRa Radio:** SX126x / `Ra-01S` via `LoRaNetLibrary`.

## Resource & Reliability Constraints
- **Very Limited Memory (RAM/Flash):** Keep memory footprint minimal — avoid `String` heap fragmentation, large stack buffers, and unnecessary RAM allocations (use `F()` / `PROGMEM` where appropriate).
- **Don't Block WDT:** Keep loops bounded and never block long enough to starve or trip the Watchdog Timer.
- **Sleep (for sleeping nodes):** Use `nano64DeepSleep.h` (`POWER_DOWN` WDT sleep cycles, 15 min default), power-gate peripherals off via GPIO before sleep, and never add blocking `delay()` calls without an inline `// AI-PROTECT:` hardware-settling comment.

## Build / Upload
- **Upload Protocol:** `avrispmkII` (`usb`). Check each repo's `RepoRules.md` for slow-ISP flags (e.g. `-B 10` on repeaters).
- **Build Command:** `& "C:\Users\USER\.platformio\penv\Scripts\platformio.exe" run`

## Self-Test
- Run `pio run` and confirm clean compilation (and check RAM/Flash usage) before pausing for Andrew's manual hardware verification.
