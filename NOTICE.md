# Notice & attribution

**NOR Studio**: PS5 NOR editor, CH341A programmer and UART diagnostics.

- Part of this project's code and logic comes from **PS5 NOR Modifier** by **TheCod3r**
  (https://github.com/TheCod3rYouTube/PS5NorModifier), licensed under the GNU GPL v2.0.
  That includes the NOR offsets, edition flag values, the UART command format and the checksum.
- The project was rebuilt and extended **with the help of AI assistance**.
- Improvements, extra features and ideas by **The Goat Tech**.
- NOR area layout was cross‑checked against **ps5‑wee‑tools** by andy‑man (GPL‑3.0). No code was copied from it.
- The error code database is **not bundled**. The app downloads it at runtime from
  **Console Service Tool** by amoamare (https://github.com/amoamare/Console-Service-Tool).
  The error-log field meanings, OS flag offsets and UART pad positions documented by that
  project were reimplemented independently. No code or images were copied; reference
  photos are linked.
- The identity block checksum (0x1C4000–0x1C41FF sums to zero) and the HDMI chip selector at 0x1C4062 are
  documented in **ps5-hdmi-tool** by MeoWDev-MOD (https://github.com/MeoWDev-MOD/ps5-hdmi-tool). That project
  lists no license, so no code was copied: NOR Studio implements the documented facts independently and verified
  them against real dumps.
- The identity block's second page (0x1C4200–0x1C49BF, checksum word at 0x1C49BE, sums to zero) is documented in
  **PS5-HDMI-Converter** by Felipe Calmon, InfinityGames (https://github.com/InfinityGamesBetim/PS5-HDMI-Converter),
  building on HDMI offset research by TXD Games and Thiago Max. That project is "all rights reserved", so no code
  or files were copied: NOR Studio checks the documented fact independently and verified it against real dumps.
- The HDMI chip swap guide follows the method of **BGA Tech** (https://github.com/BgaTech-Brazil/Realtek-Panasonic)
  for its Realtek → Panasonic converter board, as shown in their video walkthrough. Their base files are not included.
- The CH341A USB command set used by the Programmer tab follows the documentation in the **flashrom** project's
  CH341A driver (https://www.flashrom.org, GPL-2.0). It was implemented independently.
- Hardware guide facts for EDM‑010/020 were taken from Sony board service manuals. No images
  or pages from those manuals are included in this repository.

This program is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**;
without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
See the GNU General Public License v2.0 in `LICENSE` for details.

- Embedded font: IBM Plex Mono © IBM Corp., licensed under the SIL Open Font License 1.1
  (https://openfontlicense.org).

PlayStation and PS5 are trademarks of Sony Interactive Entertainment. This project is not
affiliated with or endorsed by Sony.
