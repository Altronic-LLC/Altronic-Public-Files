# VariSpark Slave Application Firmware 01.01.00 — Release Notes

> **Copyright (c) 2026. All rights reserved.**
> Altronic, LLC
> 712 Trumbull Avenue
> Girard, Ohio 44420
> United States of America

## Version 01.01.00 Files

* `ALTVS_APP_v01.01.00.srec` — VariSpark Slave (ALTVS) application firmware, release build
  * SHA-256: `bd167c8b03d5197cc9ab4e44438fc0085b1221169e73cbc821ae6aa848b8206f`
  * Image header CRC: `0xF8D9139A`

## Release Kind

Preview Release (PR). For evaluation and feedback on test engines. Not for
production use until promoted.

## Intended Use and Users

For qualified Altronic, distributor and customer personnel evaluating coil kV
read-back on the VariSpark Slave ignition.

## What has Changed from Previous Version (01.00.00)

* **Coil kV auto-calibration (new).** The kV reported for each coil is now
  corrected for coil-to-coil and unit-to-unit differences. Each coil's breakdown
  reading is rescaled by an early primary-current sample taken on every fire,
  before the existing dA→kV map lookup. One standard correction is used for all
  coils; nothing is calibrated or stored per coil, and a replaced coil is learned
  again automatically.
* **Register 40497, Coil Cal Mode** (new): `0` Off, `1` Log (computed and
  reported but not applied), `2` On. Powers up as **2 (On)**. It is not saved: a
  value written to it lasts until the next power-up.
* **Register 40498, Coil Cal Max dA Change** (new): limit on how far the
  correction can move a reading, in 0.1 % units. Default 200 (20 %).
* Version numbering now follows MM.mm.bb.

## What Has Been Fixed

Nothing beyond the changes above.

## Required Unit Setup After Updating

The correction is only valid with these settings. A firmware update keeps the
unit's saved settings, so set each unit up once after updating it:

| Register(s) | Value |
|---|---|
| 40014 Over primary limit | 300 |
| 40015 Voltage filter | 239 |
| 40109–40112 Bitstream 1 sample times (SECVOLT / SECOPEN / PRIOPEN / ZERO) | 65 / 74 / 30 / 10 µs |
| 40113–40132 Bitstream 1 pulses (duration / width × 10) | 20 49, 100 6, 45 7, 42 8, 39 9, 36 10, 33 11, 10 0, 10 0, 10 0 |
| 40301–40320 dA→kV map 1 | 470 40000, 514 35000, 530 30000, 572 25000, 596 20000, 609 15000, 629 10000, 639 5000, 645 2500, 650 0 |

With the ignition not firing:

1. Write the registers above.
2. Apply the bitstream: write 40499 = 0x0100, then 40500 = 0x01FE.
3. Save: write 40499 = 0, then 40500 = 0x04FB.
4. Power-cycle the unit and read the registers back.

A unit left on other settings still runs, but its corrected kV will be wrong.
Write 40497 = 0 on such a unit until it has been set up.

## Validation and Testing Performed

Bench test of this exact file on three production VariSpark Slave units, two
coil types, 0–100 psi chamber pressure, each output compared with a
high-voltage scope probe. Results are relative (bench ignition) and are pending
engineering review.

| | Coil Cal Off | Coil Cal On (01.01.00) |
|---|---|---|
| kV error, rms (99 points, 5–28 kV) | 10.5 kV | 2.0 kV |
| Points within ±2 kV | 0 % | 73 % |

For the two coil types the correction was developed on most closely, the error
was 1.3 kV rms with 88 % of points within ±2 kV, including above 25 kV.
Coil Cal Mode came up On after updating on all three units, and their saved
settings were kept.

## Known Issues

* One coil type (105.6 µH) reads 3–4 kV low near 5 kV and 4–5 kV high above
  20 kV with the standard correction.
* Readings above 25 kV are about 1–1.5 kV low.
* Not yet tested on an engine.
* After a normal power-up the unit's CAN runs at 250 kbit/s, so loading new
  firmware needs a power cycle to enter the bootloader (same as 01.00.00).

## Where To Find This Release

Altronic-Public-Files repository root `/VariSpark/PR/01.01.00`.

## Other Software/Firmware Components Relevant This Release

* VariSpark Slave bootloader already on the unit (unchanged).
* A CAN flash tool with the VariSpark bootloader key: the VariSpark Flasher or
  the Altronic CAN Terminal Program.

## Load/Install/Update Instructions

1. Stop the ignition.
2. Connect the CAN adapter to the unit (500 kbit/s bootloader).
3. Load `ALTVS_APP_v01.01.00.srec` with the flash tool, power-cycling the unit
   when the tool asks.
4. After the update, do the Required Unit Setup above.

## Target, Tools, and Equipment

* VariSpark Slave units with the VariSpark bootloader.
* Kvaser or PEAK PCAN-USB CAN adapter; Modbus RTU access for the setup.

## Design Source Repository

* Source repositories are internal to Altronic.
