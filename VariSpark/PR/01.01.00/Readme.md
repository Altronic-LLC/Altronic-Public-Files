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

Preview Release (PR). For evaluation and feedback. Not for production use.

## Intended Use and Users

For qualified Altronic, distributor and customer personnel evaluating coil kV
read-back on the VariSpark Slave ignition.

## What has Changed from Previous Version (01.00.00)

* **Coil kV auto-calibration (new).** The kV reported for each coil is now
  corrected automatically for differences between coils and units. No per-coil
  calibration is needed, including after a coil is replaced.
* **Register 40497, Coil Cal Mode** (new): `0` Off, `1` Log (calculated but not
  applied), `2` On. The unit always powers up with this **On**; a value written
  here lasts until the next power-up.
* **Register 40498, Coil Cal Max dA Change** (new): limits how far the
  correction can move a reading, in 0.1 % units. Default 200 (20 %).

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

Tested on multiple VariSpark Slave units over a range of spark voltages, with
the reported kV compared against a high-voltage probe. Coil kV auto-calibration
substantially improved the accuracy of the reported kV. Saved unit settings are
kept through the update.

## Known Issues

* Reported kV is an estimate, typically within about ±2 kV. Accuracy depends on
  the coil type, and the difference can be larger at very low and very high kV.
  Use it for trending and comparison, not as a calibrated measurement.
* Loading firmware may require switching the unit off and on when the flash tool
  asks.

## Where To Find This Release

Altronic-Public-Files repository root `/VariSpark/PR/01.01.00`.

## Other Software/Firmware Components Relevant This Release

* [VariSpark Flasher](../../VariSpark-Flasher/PR/00.01.00/Readme.md), to load
  the firmware over CAN.
* [VariSpark Monitor](../../VariSpark-Monitor/PR/00.01.00/Readme.md), to view
  live values and settings over Modbus.

## Load/Install/Update Instructions

1. Stop the ignition.
2. Connect the CAN adapter to the unit.
3. Load `ALTVS_APP_v01.01.00.srec` with the flash tool, power-cycling the unit
   when the tool asks.
4. After the update, do the Required Unit Setup above.

## Target, Tools, and Equipment

* VariSpark Slave units with the VariSpark bootloader.
* Kvaser or PEAK PCAN-USB CAN adapter; Modbus RTU access for the setup.
