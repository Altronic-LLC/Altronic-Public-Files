# NGI-3000 Display Module Software RELEASE NOTES

README-NGI-3000-Display-1.3.0-RN.txt

Copyright (c) 2026.
All rights reserved.

Altronic, LLC
712 Trumbull Avenue
Girard, Ohio 44420
United States of America

## Version 1.3.0 Files 

* NGI-3000-Display_1.3.0_arm64.deb - Debian install package for CM4

## Release Kind

Release Candidate.

## Intended Use and Users

This is the NGI-3000 CM4 Display Module Software Package. It installs software on the CM4 to configure displays, I/O, and networking.

## What has Changed from Previous Version

- Adds CAN (J1939) communication. The NGI-3000 is now published as a J1939 node on the Display Module's CAN port via MDI Gateway.
  - Supports cyclic and requested messages, configuration writes, active and previous fault messages (DM1, DM2, DM3, DM11, DM13), and address claim.
  - The node is identified by the serial number of the Display Module CM4, so each unit is unique on the bus.
  - CAN is enabled by default, using source address 52 at 500 kbps.
- New Modbus registers have been added:
  - CAN source address (43004), bitrate in kbps (43005), and enable (43006).
  - CAN online status (13002), source address in use (33012), and bus state (33013).
  - Display Module CM4 temperature (33014).
  - Display backlight timeout (43007) and load configuration command (43008), described below.
- The display backlight now dims after a period without a touch.
  - The timeout is set in seconds by register 43007. The default is 120 seconds, and 0 disables dimming.
  - The first tap on a dimmed screen only restores the brightness. It does not press anything on the screen.
- An ignition's settings can now be loaded from the Display Module into a replacement Logic Module.
  - The settings must first be backed up to the Display Module by writing 1 to register 41140 on the original Logic Module.
  - Writing 1 to register 43008 loads the backup into the connected Logic Module. The register reads 1 while the load runs, then 0 when it is done or 2 if it failed.
- The browsers are now restarted after 3 hours without a touch, rather than every 12 hours regardless of use.
- The default display brightness, used when none has been saved, is now 50%.
- The package no longer ships a Redis database. The NGI-3000 device, its device profile, and default settings are now written to Redis on each install.
  - User settings, including RS-485 and CAN settings, are kept.
  - Unused settings left over from the previously shipped database are removed.

## What Has Been Fixed

- Out-of-range RS-485 slave ID and baud rate values are now rejected before they are applied, and the register returns to the setting in use.
- The browser restart now closes the running browsers fully before starting new ones.
