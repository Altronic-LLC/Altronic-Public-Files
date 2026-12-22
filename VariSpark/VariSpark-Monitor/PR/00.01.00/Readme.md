# VariSpark Monitor 00.01.00 — Release Notes

> **Copyright (c) 2026. All rights reserved.**
> Altronic, LLC
> 712 Trumbull Avenue
> Girard, Ohio 44420
> United States of America

## Version 00.01.00 Files

* `VariSpark-Monitor_00.01.00.exe` — VariSpark Monitor for Windows, release build
  * SHA-256: `233269e172ec7267642e351fd0905ffe249035520b318d4f23b0f0f0bff1ba40`

* `User-Guide.md` — how to use the tool

## Release Kind

Preview Release (PR). First release of the tool, for evaluation.

## Intended Use and Users

For qualified Altronic, distributor and customer personnel checking and setting
up VariSpark Slave units over Modbus RS-485.

## What has Changed from Previous Version

Initial release.

* Live view of the unit's status, alarms, supply, timing and per-output values,
  with a trend graph and event log.
* Every live value and every setting, with names, limits and current values.
* Changes settings with a preview and confirmation; settings that need the
  ignition stopped are refused while it is firing.
* Records live values to CSV files.
* Talks to the unit through a USB RS-485 converter; no other software needed.

## Known Issues

* Windows may warn about an unrecognized program until the tool is code-signed.
* Some values (spark voltage, current, angle) are shown in the firmware's raw
  units.
* The tool must be restarted if the converter is unplugged.

## Where To Find This Release

Altronic-Public-Files repository root `/VariSpark/VariSpark-Monitor/PR/00.01.00`.

## Other Software/Firmware Components Relevant This Release

* VariSpark Slave firmware: see `/VariSpark`. Coil kV calibration settings need
  firmware 01.01.00 or later.
* USB RS-485 converter driver from the converter's maker.

## Load/Install/Update Instructions

Full instructions: [User-Guide.md](User-Guide.md).

1. Wire a USB RS-485 converter to the unit's Modbus terminals and plug it in.
2. Run `VariSpark-Monitor_00.01.00.exe` and choose the converter's COM port if
   asked. The page opens in your web browser; it only runs on this PC.
3. Leave the tool's window open while using the page.

## Target, Tools, and Equipment

* Windows 10 or 11, 64-bit.
* USB RS-485 converter (2-wire). Tested with a B&B Electronics isolated USB
  RS-485 converter.
* VariSpark Slave, Modbus RTU at 38400 8N1, node 1.

## Design Source Repository

* Source repositories are internal to Altronic.
