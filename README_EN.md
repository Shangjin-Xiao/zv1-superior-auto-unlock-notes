中文版：[README.md](README.md) ｜ Technical Notes (Chinese — fingerprints, mechanism & pitfalls): [docs/technical-notes.md](docs/technical-notes.md)

# Sony ZV-1 Superior Auto Coexistence Unlock — On-Device Verification & Pitfall Notes

Verified on real hardware on 2026-12-20 on a China-market Sony ZV-1 running firmware 2.01. This repository contains **documentation only**—no one-click scripts and no patched firmware binaries.

> ⚠️ **Stacking notice (persistent LUT packages)**: The author has **not** installed [MaxDYF/ZV1-Custom](https://github.com/MaxDYF/ZV1-Custom)'s persistent LUT package on this camera. Only the coexistence of **5 GHz Wi-Fi, ISO AUTO Min SS, FTP transfer, and Superior Auto** has been verified on this unit. Cameras with persistent LUT mods have a different library baseline—verify your live file state before referencing these notes. Stacking is at your own risk.

## Verified Results

Sony ZV-1 firmware 2.01 ships with the stock Intelligent Auto / Superior Auto selection UI (`ViewAutoSelection`) and the underlying multi-frame compositing pipeline intact, hidden only by a model-pattern check in the mode-guide handler. After a single 4-byte in-place patch at offset `0x352d8` in `/usr/lib/viewUnified8.so` and a cold boot:

![Intelligent Auto and Superior Auto selection screen](zv1-enhanced-auto.jpg)

*On-camera screen: Intelligent Auto (green) and Superior Auto (gold iAuto+) selection restored, with Superior Auto selected.*


1. **Native Coexistence (Intelligent Auto + Superior Auto)**: In AUTO mode, the stock two-way selection popup opens and lets you switch freely between Intelligent Auto (green) and Superior Auto (gold `iAuto+`) without losing stock Intelligent Auto.
2. **Real Multi-Frame Compositing in JPEG**: Shooting in low light and high-contrast scenes with pure JPEG triggers multi-frame burst capture and in-camera compositing as expected; playback and EXIF are normal.
3. **Automatic Single-Frame Fallback Under RAW**: Tested with RAW enabled in Superior Auto—the camera automatically skips multi-frame compositing and captures a normal single frame with no hang, error, or file corruption. (For daily use, keep pure JPEG in Superior Auto and use P mode with Min SS when shooting RAW.)
4. **Clean Coexistence With Prior Unlocks**: Only `/usr/lib/viewUnified8.so` (4 bytes at `0x352d8`) is touched—zero overlap with the libraries modified by 5 GHz Wi-Fi, ISO AUTO Min SS, or FTP. All four features were regression-tested and confirmed working together.

## Patch Summary (Firmware 2.01)

- **Target file**: `/usr/lib/viewUnified8.so` (`274,480` bytes, permissions `0555`)
- **Patch site**: file offset `0x352d8` (decimal `217816`), 4 bytes: `ff f7 c9 bf` → `01 20 70 47` (Thumb-2: `movs r0, #1; bx lr`)
- **Stock SHA-256**: `16d442c1d5eb1e27b4621d10cacbe8115c8e49f348e11073c5c3a502614b4128`
- **Patched SHA-256**: `94d278be3a343fa825746cbfc2365ab62e658b17b7fb50bb6c2556460d53edf3`

See [docs/technical-notes.md](docs/technical-notes.md) for full fingerprints, live read-back values, and stack-balance details.

## Why Stock Hides It & 3 Pitfalls Confirmed on Hardware

Before landing on the 4-byte gate, offline analysis plus real-hardware tests eliminated three dead ends worth documenting:

1. **Pitfall 1 — Patching `CautionConfig.so` mode-tree gates has no effect**
   - Offline disassembly makes it look as if relaxing `_getSubNode` model gates for `ShootingMode`, `ExposureMode`, and `IntelligentAutoMode` in `CautionConfig.so` would expose Superior Auto.
   - **Hardware result**: Patching those gates passed hash/read-back checks and cold boot, yet the MODE menu did not change at all. Call-graph tracing confirmed the AUTO selection popup does not read the `CautionConfig` tree.
2. **Pitfall 2 — Backup property `0x0107010b` is Panorama, not Intelligent/Superior Auto**
   - Writing `0x0107010b = 0x01` survived a cold boot without being reset, yet the AUTO icon stayed unchanged. Disassembling `ViewRootPowerSw` and `ViewRootSelector` confirmed `recView = 8` routes to `ViewPanoramaStl`; `0x0107010b` selects the 2D/3D panorama sub-mode, not Intelligent vs. Superior Auto.
3. **Pitfall 3 — Backup-only writes (zero `.so` edits) cannot hold Superior Auto**
   - On dial-less soft-mode bodies (`TARGET_SETS_val[0x15] = 3`), current software mode is stored in `0x010708bf` (mirrored at `0x01071a8e`) and AUTO sub-mode in `0x01070a5e` (`0x06` = Intelligent Auto, `0x07` = Superior Auto).
   - **Hardware result**: Writing `0x01070a5e = 0x07` briefly flashed the gold Superior Auto icon at boot, then initialization reverted it to `0x06` (green). Writing `0x010708bf = 0x12` (dedicated Superior Auto dial position) was treated as an invalid mode on ZV-1 and reset at boot without even flashing gold.
4. **Actual Gate**
   - `ViewAutoSelection` (runtime view ID `14`) has no greyout callback and is opened directly by `ViewModeDialGuide` in `viewUnified8.so`.
   - Before generating the open action, a predicate tail-calls a pattern gate checking `FeatureManager::TARGET_SETS_val[0x74]` (measured `18` on live ZV-1) and `[0x2f]` (measured `2`). When `[0x2f] != 1`, the gate blocks `pattern == 18`. Bypassing that 4-byte tail branch restores the stock coexistence UI.

## Backup, Patching & Rollback Notes

- **Back up first**: Complete dual-pass hash-verified partition backups before modifying `/usr`, and archive a stock copy of `/usr/lib/viewUnified8.so` along with its 64-character SHA-256.
- **Verify stack balance on live bytes**: Read back 64 bytes around `0x352d8` from the live library and disassemble every instruction to confirm registers and `lr` are already popped at `0x352d4` before replacing the tail branch.
- **In-place 4-byte write only**: Assert the stock full-file SHA-256 and original bytes (`ff f7 c9 bf`) at `0x352d8` before writing; patch only the 4 bytes in place (never overwrite a live mmapped `.so` on unjournaled ext2); run `fsync` + `sync`, restore `0555` permissions and read-only `/usr` mount, and verify file size, target bytes, and patched SHA-256 before pulling the battery for a cold boot.
- **Rollback**: To restore the stock library, assert the patched state and write the original 4 bytes (`ff f7 c9 bf`) back in place at `0x352d8`, run `fsync` + `sync`, restore `0555` permissions and read-only `/usr` mount, confirm the full-file SHA-256 returns to `16d442c1d5eb1e27b4621d10cacbe8115c8e49f348e11073c5c3a502614b4128`, and cold-boot.

## Risks & Disclaimer

- **Trademarks**: Personal technical notes only. Sony and ZV-1 are trademarks of their respective owners.
- **No brick recovery net**: Modifying system libraries can void warranty, cause data loss, or brick the camera; no verified BootROM recovery path exists on this unit. These notes document one successful test on one camera and carry no warranty for any other device. Proceed entirely at your own risk.
- **Official firmware updates**: Official updates overwrite `/usr` modifications.

## Related Projects

Other verified unlocks coexisting on the same Sony ZV-1 (China-market, firmware 2.01):

- [zv1-5ghz-wifi-unlock-notes](https://github.com/Shangjin-Xiao/zv1-5ghz-wifi-unlock-notes) — Native 5 GHz Wi-Fi unlock notes
- [zv1-minss-ftp-unlock-notes](https://github.com/Shangjin-Xiao/zv1-minss-ftp-unlock-notes) — ISO AUTO Minimum Shutter Speed (Min SS) & FTP transfer unlock notes

## Acknowledgements

- Offline binary analysis, disassembly verification, and drafting were assisted by AI tools; all on-device operations and verification tests were performed by the author.
- Thanks to the wider Sony BIONZ X reverse-engineering community for prior groundwork.

## License

This document is released under CC BY 4.0. See `LICENSE` in the repository root for details.
