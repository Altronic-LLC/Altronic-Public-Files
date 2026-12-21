# NGI-5000 DCPM Package RELEASE NOTES

README-NGI-5000-DCPM-1.3.0-RN.txt

Copyright (c) 2026.
All rights reserved.

Altronic, LLC
712 Trumbull Avenue
Girard, Ohio 44420
United States of America

## Version 1.3.0 Files

* NGI-5000-DCPM_1.3.0_arm64.deb - Debian install package for the DCPM CM4

## Release Kind

Release Candidate.

## Intended Use and Users

This is the NGI-5000 DCPM package. It installs the scanner software on the DCPM CM4. The scanner communicates with the CIUs and the DCPM power board connected to the DCPM, and passes their data to the Logic Module.

It is for use by customers.

## What has Changed from Previous Version

Changes are since version 1.2.3.

* Communication with the CIUs is more reliable. The DCPM now limits how many CIU outputs it communicates with at the same time, which prevents the communication loss fixed below. With 20 CIUs connected, each CIU is read about every 2.4 seconds.
* The scanner now recovers by itself. If it stops responding, or the DCPM's CIU outputs stop working, it restarts automatically, usually within 90 seconds, so communication returns without power cycling the DCPM. CIUs that are disconnected or powered off do not cause a restart.
* Added support for updating CIU and DCPM power board firmware through the Logic Module. The DCPM reports each device's firmware version, update progress and any update errors to the Logic Module.
* Only one firmware update of each device type can run at a time. A second update is refused while one is in progress.
* Improved Modbus communication. A late reply from a device is no longer mistaken for the answer to the next request.
* Communication delays are now recorded in the DCPM's system log, to help Altronic diagnose communication problems.

## What Has Been Fixed

* Fixed an issue where the DCPM could stop communicating with every CIU and the DCPM power board until it was power cycled. When this happened, the DCPM's Rx/Tx lights stayed off, the values on the display stopped updating, and the ignition went only to TRYING when the engine was restarted.
* Fixed CIU and DCPM power board firmware updates that failed partway through being reported as successful. Each retry now writes the whole firmware file again, and the update is reported as failed after three attempts.
* The firmware file is now checked before a device is placed in update mode.
* A DCPM power board that cannot be updated because it has no bootloader is now reported as the reason the update failed.

## Where To Find This Release

Altronic Public Files repository root /NGI-5000-Software/RC/2.3.4

## Other Software/Firmware Components Relevant This Release

This DCPM package is intended to be installed and used with the Logic Module package on the NGI-5000 Logic Module. In this release it is intended for use with Logic Module CM4 package v2.3.2, Logic ST firmware v2.2.1 and CIU firmware v1.1.0.

## Load/Install/Update Instructions:

* Stop the engine before updating.
* Use the update manager on the NGI-5000 configuration tool to install the NGI-5000 DCPM package.
* After the installation has finished, reboot the DCPM. Communication with the CIUs may pause briefly during the installation.

## Target, Tools, and Equipment:

Any NGI-5000 DCPM in a system with Logic Module software 2.X.X can be updated using the configuration tool.

Updating requires a computer and a Wi-Fi or Ethernet connection to the NGI-5000 Logic Module.

## Design Source Repository:

This DCPM release package is based on code from repositories internal to Altronic.


-30-
