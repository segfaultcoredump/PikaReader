# PikaReader Roadmap:

## Pending Verification
These are in place, but still need to be checked on real hardware or a live system.

- PikaRelay: validate against a live PikaRelay install (secure mode, a long outage, a multi-day rewind on a Pi)
- Storage card: try compacting and removing reads on a Pi with a full SD card (how long it takes, and that a unit out of inodes can recover by removing reads), and removing reads on Windows
- Impinj readers:
    - R700: region detection from the reader, and that the profile modes (4/5/2, and static modes 141, 288, 380) are accepted
    - R720: confirm it accepts the same modes as the R700, including the static modes (141, 288, 380)
    - R420 outside FCC: confirm which Max Miller mode (4 or 5) the reader accepts
    - R220: record which reader modes it accepts, and compare reads per pass with an R420 on the same side-panel or split layout
- Zebra readers:
    - Confirm the reader keeps the MotoAntennaConfig A/B flip settings (logged after ADD_ROSPEC) and that bibs are read repeatedly with it
    - FX7400, FX9500 and FXR90: record which Zebra extensions each accepts (logged as the ROSpec attempts), and confirm the standard fallbacks (Select reset, one AISpec per antenna) give repeated reads with a bib parked over a mat
    - FX7400 and FX9500: check which link the nearest rule picked against the reader's mode table, and compare reads per pass with an FX7500/FX9600 on the same layout
    - FX7400 on the ETSI band: it stops continuous RF after 20 s with no tags seen. At a sparse split, confirm the first runner after a long gap is still read
    - Model numbers: note the LLRP model number each model reports (logged on connect), so "Model" could be detected automatically
    - Finish mats in FCC: compare the 640 kHz m4_fast link against m4_mid_alt (mode 21) and keep whichever gives more reads per pass
    - ETSI: check whether the reader offers faster M4 links than Zebra's guide shows (rows 35-38 look misprinted)
    - FX7500 in Japan: confirm its mode table
- UART readers: test the TSL, ThingMagic and Chafon drivers with real modules on a Pi (list in Gory Details)

## v1.2 Web Config
- Add to the readers on the Settings page (config file only for now):
    - Set the port
    - Enable / disable antenna ports

## v1.3+ (or whenever)
- Bug Fixes and general cleanup
- Optional per-reader channel plans for ETSI LB / Japan / ETSI HB (reader-profiles.json regional_notes, e.g. finish mats on 865.7/866.3 MHz, side panels on 866.9/867.5 MHz)
