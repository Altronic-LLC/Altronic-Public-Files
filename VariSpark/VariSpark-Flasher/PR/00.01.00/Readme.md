# VariSpark Flasher 00.01.00 — Release Notes

> **Copyright (c) 2026. All rights reserved.**
> Altronic, LLC
> 712 Trumbull Avenue
> Girard, Ohio 44420
> United States of America

## Version 00.01.00 Files

* `VariSpark-Flasher_00.01.00.exe` — VariSpark Flasher for Windows, release build
  * SHA-256: `b1861549a16795e90ec74cbc4cd49f600fd219cdf3fcfe2da9f0a719bcfb0e84`

* `User-Guide.md` — how to use the tool

## Release Kind

Preview Release (PR). First release of the tool, for evaluation.

## Intended Use and Users

For qualified Altronic, distributor and customer personnel loading VariSpark
Slave application firmware over CAN.

## What has Changed from Previous Version

Initial release. Loads a VariSpark Slave application `.srec` through the
bootloader already on the unit, then confirms the unit is running it.

* Checks the firmware file (signature, length and CRC) before sending it.
* Step-by-step progress, transfer speed and time remaining.
* Clear "Flash complete" or "Flash failed" message when done.
* Keeps a history of every flash (date, unit serial number, firmware CRC).
* Single program: no installer and no separate key file.

## Known Issues

* After a normal power-up the unit's CAN runs at 250 kbit/s, so the tool may ask
  you to switch the unit off and on to catch it in its bootloader.
* Windows may warn about an unrecognized program until the tool is code-signed.

## Where To Find This Release

Altronic-Public-Files repository root `/VariSpark/VariSpark-Flasher/PR/00.01.00`.

## Other Software/Firmware Components Relevant This Release

* VariSpark Slave firmware: see `/VariSpark`.
* CAN adapter driver: Kvaser CANlib drivers, or PEAK PCAN-Basic.

## Load/Install/Update Instructions

Full instructions: [User-Guide.md](User-Guide.md).

1. Install the driver for your CAN adapter (Kvaser or PEAK PCAN-USB).
2. Connect the adapter to the unit's CAN port and power the unit.
3. Stop the ignition.
4. Run `VariSpark-Flasher_00.01.00.exe`. It opens in your web browser; the page
   only runs on this PC.
5. Choose **Open .srec file**, select the firmware, pick the unit's node, and
   press **Flash**. Switch the unit off and on if the tool asks.
6. Wait for **Flash complete**.

## Target, Tools, and Equipment

* Windows 10 or 11, 64-bit.
* Kvaser or PEAK PCAN-USB CAN adapter. Tested with a Kvaser Leaf Light v2 and a
  PEAK PCAN-USB (PEAK-Drivers 5.1.6).
* VariSpark Slave units with the VariSpark bootloader.

## Design Source Repository

* Source repositories are internal to Altronic.
