# Tasks 043: Gateway & LoRaNetLibrary RX Buffer Bounds and CRC Hardening

- [x] Analyze crash log and decode backtrace against production ELF
- [x] Create feature branches (`043-gateway-rx-bounds-fix` and `fix/lora-rx-bounds-and-crc`)
- [x] Create GitHub issues (`toogooda/LoRaFarmNet#43` and `toogooda/LoRaNetLibrary#4`) and spec files
- [x] Implement bounds and CRC hardening in `Libraries/LoRaNetLibrary`
- [x] Implement RX buffer bounds, stack allocation, and `messageValid()` guard in `Gateway/LoRaNetGateway`
- [x] Verify builds (`gateway-test` and `gateway-release`)
- [x] Flash Test Gateway (`COM17`) and run automated verification harness + edge-case tests
- [x] Pause for user manual verification
- [x] Commit, push, and open PRs (after user approval)
- [ ] Merge PRs (`LoRaNetLibrary` first, then `LoRaNetGateway` & `LoRaFarmNet`), publish `v1.7.6` release, and clean up branches
