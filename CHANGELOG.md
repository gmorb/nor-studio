# Changelog

## v1.2.0

### Added
- **Phone layout.** On small screens the tabs move to a bottom bar with icons, like a phone app. Status pills sit in one scrollable row, the language picker moves to the top corner, info tables put each value under its label instead of cutting it off, the file bar stacks its buttons, dialogs stack their buttons full-width, the hardware guide's board picker scrolls sideways, the error code table wraps, and toasts no longer cover the tab bar.
- **Tab icons.** Each tab has an icon; the 1–6 numbers are gone from the labels. The keyboard shortcuts still work and show as a tooltip on each tab.
- **Traditional Chinese (`zh-TW`)** for Taiwan and Hong Kong, with the terms used there (燒錄器, 傾印檔, 晶片, 主機板, 三用電表, 韌體). Browsers set to zh-TW, zh-HK or zh-MO open in it.
- **Simplified Chinese (Mandarin, `zh`)**, using the terms Chinese repair techs use (编程器, 烧录夹, 南桥, 转储, 响三声). Browsers set to any Chinese locale open in it.
- **Latin American Spanish** (`es-419`) alongside Spain's Spanish. Any Spanish browser locale other than Spain's opens in Latin American Spanish, which uses the vocabulary repair techs there use (tarjeta madre, reporte, presiona, falla, video, socket).
- **Portuguese (Brazil) and Spanish.** The whole interface, the hardware guide, the 3 beeps and HDMI swap guides, the wiring check, the health check and the programmer and UART messages are translated. NOR Studio follows the browser's language, and a picker next to the tabs switches it at any time. Error code descriptions from the database stay in English. Translations live in `i18n/*.json` and are built into `index.html` with `tools/build_i18n.py`, so more languages can be added the same way.
- **HDMI chip swap guide** (Hardware Guide → HDMI chip swap): converting a Slim's NOR from Realtek RTD2175P to Panasonic MN864739 for converter boards such as BGA Tech's Realtek → Panasonic mod. Uses the converter maker's Panasonic base file plus Restore identity, which also copies the console's own MACs, model and Kiban ID instead of just the serial. Restore identity now treats a different HDMI chip as expected in this case, with an amber note instead of an error.
- **Identity block checksum check.** The 16-bit words from 0x1C4000 to 0x1C41FF must add up to zero; a NOR that fails this gives 3 beeps on plug-in. The health check verifies it, pinpoints a single corrupted byte when that's the cause (with a one-click fix), and can recalculate the checksum after deliberate edits. Verified on real dumps: the corrupted EDM-041 backup failed it by exactly 0x30. Writing a dump that fails it is blocked. Documented by MeoWDev-MOD's ps5-hdmi-tool.
- **No beeps and no UART: a new guide and a second real case (EDM-032).** A corrupted NOR doesn't always beep. On this board fuse F7003 was open, the NOR lost its 3.3 V and its data got corrupted; with a new fuse the console stayed completely silent, with no UART, until the NOR was rebuilt and written back. The Hardware guide's 3 beeps section has a "No beeps and no UART at all" checklist and the case, and the manual adds the case and a "Completely dead" troubleshooting row, in all six languages.
- **Fixed: later launch-model SKUs.** SKUs with a revision code after the letter, like `CFI-1216A 01Y` on EDM-03x boards, were flagged red as an invalid format, and switching Disc/Digital didn't change their A/B letter. Both work now.
- **Second identity page checksum.** The identity block has a second page, 0x1C4200–0x1C49BF, whose 16-bit words (including the checksum word at 0x1C49BE) must also add up to zero. The health check now verifies it, offers to recalculate it, and writing a dump that fails it is blocked. Verified on every real dump tested (Realtek and Panasonic, launch and Slim). The demo dump now passes it too. Documented by Felipe Calmon's PS5-HDMI-Converter (InfinityGames).
- **Credits** now also name InfinityGames' PS5-HDMI-Converter (Felipe Calmon, with HDMI offset research by TXD Games and Thiago Max), BGA Tech for the HDMI swap method, and flashrom for the CH341A USB command set, in the app's Help tab, the README, NOTICE.md and the manual.
- **HDMI chip** shown in Console information and Compare (0x1C4062: 01 Realtek RTD2175P, FF Panasonic MN864739). Restore identity warns when the donor is set for a different HDMI chip than the console's own dump.
- EDM-010 photos of the NOR (IC5001) next to its `CXD90061GG` southbridge, the IC5001 diagram in the Hardware Guide tab redrawn as it actually sits on the board (replacing the schematic-style pinout), and a southbridge versions table (EDM-010 `CXD90061GG`, EDM-041 `CXD90069GG`).
- **User manual (PDF)** in `docs/NOR-Studio-Manual.pdf`: safety, setup, every tab, step-by-step jobs, the 3 beeps troubleshooter and troubleshooting. Its source is in `docs/manual-src/` and rebuilds with `build_manual.py`.
- **The manual in every app language:** Portuguese (Brazil), Latin American Spanish, Spain's Spanish, Simplified Chinese and Traditional Chinese, each with screenshots of the app in that language and the same button names the app uses. `build_manual.py` builds all six PDFs from `manual.html` plus `docs/manual-src/i18n/*.json`.
- **3 beeps troubleshooter** in the Hardware Guide tab: the order to check things in when a console beeps three times on plug-in, the EDM-041 case it came from, how to vet a donor dump, and how to put your own identity back.
- The NOR Editor health check reads the dump's own error log. A donor whose log shows APU, power-sequence or thermal faults gets a warning, so you know that console was faulty and that those codes aren't yours.
- (Superseded by the identity block checksum above.) Health check for the identity header byte at 0x1C4000. It's 0x30 in every known-good dump. A different value usually means the chip was failing when the dump was read, and a NOR carrying it gives 3 beeps as soon as the console is plugged in. Found while reviving an EDM-041: its own backup had 0x00 there, and fixing that one byte made it boot with its own identity.
- Restore identity keeps 0x30 when the source dump has a corrupted header byte, and says so.
- UART codes that are already stored in the dump loaded in the NOR Editor are tagged "In loaded dump", with a note. After writing a donor dump, its previous owner's error history comes with it and is easy to mistake for this console's.
- **Wiring check** for the CH341A. When the chip ID fails, the app re-reads it, tries waking the chip from power-down, and says what the reading means (stuck high, stuck low, shifted by one bit, or changing between reads). "Find the bad connection" then tests each wire: GND and VCC with a multimeter, CS/CLK/MOSI by switching each pin high and low while you measure the chip's leg, and MISO live while you briefly bridge pin 2 to GND. It ends by naming the broken connection.
- The wiring check also measures HOLD (pin 7) and WP (pin 3). A low HOLD pin makes the chip ignore everything and read FF FF FF even with perfect wiring; a low WP pin blocks writes.
- Garbled IDs from an unknown maker are now diagnosed instead of being accepted as a chip.
- PS5-style light bar along the top edge: blue while reading/writing, a white flash on success, amber on errors.
- IBM Plex Mono (embedded) for hex, serials, MACs and the terminal, so they look the same on every OS.
- Snappier motion: buttons press down slightly, notifications and dialogs open with a quick ease-out, all respecting reduced-motion settings.
- Polish: hover effects only on mouse devices, themed dropdown arrows, fixed-width numbers, scroll areas don't drag the page, the tab title follows the active section.

### Fixed
- UART no longer drops the connection when the console loses power. The line interruption is noted in the terminal and the app keeps listening, so the boot banner shows up when you plug the console back in.
- If the UART connection is lost, the port is now released properly. Before, reconnecting said the port was busy until you unplugged and replugged the USB adapter.
- Switching tabs no longer makes the background flash brighter and then dim: tabs now switch instantly.
- Closing or reloading the page while the programmer is writing now asks for confirmation (a half-written NOR can stop a console booting).
- "Run list…" is locked while error codes are being read, and reading is locked while a list runs.
- Error-code rows no longer overflow the screen on phones.
- "Copied" notifications no longer flash the light bar, and at most 4 notifications stack at once.
- The health check no longer warns "WiFi MAC copies differ" on healthy dumps. The three addresses at 0x1C73C0 are a consecutive block (base, +1, +2), not copies. The check now confirms they're sequential, and editing the WiFi MAC writes base, +1 and +2 instead of the same address three times.
- **Write without reading**: Write to chip now asks whether to read first (recommended: saves a backup and rewrites only changed sectors) or write without reading. Choosing the latter shows a warning (no backup, no serial/MAC check against the chip, all 512 sectors rewritten) with Continue / Cancel. Both paths verify the whole chip afterwards.
- **Restore identity from original dump**: when rebuilding from a donor NOR, load the console's own original dump and copy serial, motherboard serial, model number, Kiban ID, WiFi MAC block, and the board ID + LAN MAC + check-byte block in one step, exactly. A checklist shows old → new for each item before applying.
- LAN MAC is no longer hand-editable. Two check bytes at 0x1C403E belong to it and can't be recalculated, and changing the MAC alone makes the console beep 3 times. Use Restore identity instead, which copies the MAC with its check bytes.
- Saved file names replace spaces from Slim model numbers with underscores.
- Model / SKU now has a real dropdown built from the loaded dump: the same series and format in every region, disc (A) and digital (B). It works for Slim model numbers like `CFI-2015 A01X` too. The old suggestion list only knew launch models and usually showed nothing.
- Programmer: the Cancel button no longer touches the progress bar, and the speed readout no longer shows a stray "…".
- Programmer: pressing Read or Write scrolls the Progress panel into view if it's off screen.
- Changing the model number to a different length (e.g. dropping the trailing letter of `CFI-2015 A01X`) now shows an amber warning and is repeated in the save confirmation, like serial-length changes.
- Slim model numbers with a space (e.g. `CFI-2015 A01X`) can be edited without the space being stripped.
- NOR editor shows all three firmware values (installed, minimum, factory) with a note on what they mean and how to reinstall system software in Safe Mode. They're read-only on purpose.
- Verified against two real EDM‑041 dumps: every field parses correctly and the health check passes cleanly.
- On phones, the background glow no longer stretches while scrolling (the backdrop is now a fixed full-height layer instead of a fixed background).

### Hardware guide
- NOR chip diagrams (EDM‑010/020 and EDM‑041) show the CH341A pin for every chip pin (CS, MISO, MOSI, CLK, GND, 3.3V), color-coded to match the wiring guide, with a toggle to hide them.
- New "CH341A wiring" guide: direct wiring from the programmer header to the chip (MISO→DO, MOSI→DI), alias names, chip-ID troubleshooting, and when to leave the 3.3 V wire off (powered-board method).
- EDM‑041 NOR confirmed: Winbond W25Q16JV (3.3 V, SOIC‑8) next to the southbridge, with location and pinout diagram and board photos.
- The empty tag next to "Advanced" in the NOR editor no longer shows.

## v1.1.0

### Added
- UART: decodes every error‑log field (power state, OS state, boot cause, active devices, SoC and ambient temperature, time between entries).
- UART: console detection from the ready banner, a "Detect console" serial break, and a command‑list runner (.txt).
- UART: reads up to 64 log slots, with hex slot indexes from 10 upwards.
- Database: code‑family pattern matching (e.g. `8005xxxx`, `C001xxxx`) with a "family match" badge.
- NOR: OS flags (IDU, manufacturing mode, boot message mode, ABL debug print, BIOS and MP memory tests) shown and editable in both NVS copies.
- NOR: motherboard serial, LAN MAC and Wi‑Fi MAC editing (all 3 copies), behind an Advanced section with warnings.
- NOR: health check for SLB2 firmware containers (EMC IPL A/B, USB PDC A/B), Wi‑Fi MAC copies and OS flag copies.
- Hardware Guide: EDM‑010/020 UART map in real board orientation (JL5109 = GND), plus new EDM‑03x and EDM‑04x+ (Slim) UART pinouts.

### Fixed
- Error codes stored as patterns in the database were never matched.

## v1.0.0: first release

### Added
- NOR Editor: console info (serial, motherboard serial, SKU, region, board, MACs, firmware, slot, IDU), MD5/SHA‑256, health check, Disc ↔ Digital, serial/SKU editing with a byte diff, compare two dumps.
- CH341A Programmer (WebUSB): chip detection with voltage hints, read twice and compare, automatic backup, sector‑level smart write, full verify, write‑protect detection, demo mode.
- UART (Web Serial): full error log read, decoded descriptions, clear log, terminal with auto‑checksum and history, report export, demo mode.
- Error code database: HTTPS download, offline cache, import of `errorDB.xml`, CST JSON or CSV, personal notes.
- Hardware Guide: EDM‑010/020 NOR pinout and UART pad map, in‑circuit vs chip‑off guidance, Slim tips.
- Voltage safety checks and 3.3 V‑mod warnings for the CH341A and UART adapters.

### Fixed (compared with PS5 NOR Modifier)
- Database download error: the dead plain‑HTTP source was replaced, and real errors are shown.
- Board variant change never applied (region text was appended before the search).
- Digital edition detection read the wrong offset.
- `.BIN` uppercase extension rejected.
- UART reads could hang with no timeout.
- Whole‑file find/replace narrowed to the NVS area.
