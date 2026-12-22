# NGI-3000 Logic Module Software RELEASE NOTES

README-NGI-3000-Logic-1.5.0-RN.txt

Copyright (c) 2026.
All rights reserved.

Altronic, LLC
712 Trumbull Avenue
Girard, Ohio 44420
United States of America

## Version 1.5.0 Files 

* NGI-3000-Logic_1.5.0_arm64.deb - Debian install package for CM4

## Release Kind

Release Candidate.

## Intended Use and Users

This is the NGI-3000 CM4 Logic Module Software Package. It installs software on the CM4 to configure software needed for configuring and monitoring the engine.

## What has Changed from Previous Version

- Adds support for configuring CAN (J1939) on the Display Module. The CAN port and J1939 node are on the Display Module.
  - The Comms page of the Config Tool can enable or disable CAN, set the source address (1-253) and bitrate (125, 250, 500, or 1000 kbps), and shows the current CAN status.
  - New Modbus registers have been added for the Display's CAN settings and status.
- The Display Module's RS-485 slave ID and baud rate can now be set from the Comms page of the Config Tool.
- The ignition's settings can now be backed up to the Display Module, so that a replacement Logic Module can be programmed from the Display.
  - Writing 1 to register 41140 (BKCONF_CMD) copies the saved configuration and the value of every user setting on the AWI to the Display Module. The register reads 1 while the backup runs, then 0 when it is done or 2 if it failed.
  - Register 43008 (LDCONF_CMD) commands the Display Module to load the backup into the connected Logic Module.
- New Modbus registers have been added:
  - Logic Module CM4 temperature (30240) and Display Module CM4 temperature (33014).
  - Pickup diagnostics (30267-30276): gear teeth since reset at the HE rising and falling edges, current, maximum, and initial angle error, cam phase, runt counts, rejected resets, and pickup overcaptures.
  - Reset pickup threshold level (40150).
  - Display backlight timeout (43007), in seconds.
- AWI screens have been updated (AWI v3.39).
  - A CAN Config screen has been added.
  - The Display backlight timeout can now be set.
  - In the CPU firing pattern screens, the Gear Tooth Info screen is now Pickup Info, and includes the reset threshold and the gear teeth since reset at each HE edge.
- The Config Tool now refers to the Logic Module as the Ignition Module.
- The package no longer ships a Redis database. The NGI-3000 device, its Modbus device profile, and default settings are now written to Redis on each install.
  - User settings, including RS-485 settings and gauge max RPM, are kept.
  - Unused settings left over from the previously shipped database are removed.

## What Has Been Fixed

- The global timing display value register (30007) now uses a scale factor of 0.1 degrees.
