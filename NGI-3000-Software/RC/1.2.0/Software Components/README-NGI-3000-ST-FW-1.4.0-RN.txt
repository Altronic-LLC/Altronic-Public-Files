# NGI-3000 Logic Module Software RELEASE NOTES

README-NGI-3000-ST-FW-1.4.0-RN.txt

Copyright (c) 2026.
All rights reserved.

Altronic, LLC
712 Trumbull Avenue
Girard, Ohio 44420
United States of America

## Version 1.4.0 Files 

* NGI-3000-Logic-ST_v1.4.0.bin - Binary file used to flash the STMicro on the Logic Module.

## Release Kind

Release Candidate.

## Intended Use and Users

This is the NGI-3000 STM Logic Module firmware package. It contains code for controlling the engine and reporting diagnostics.

## What has Changed from Previous Version

Changes are listed from v1.2.7, the previous release candidate, and include those made in v1.3.0.

* Gear tooth and reset pickup signals are now filtered more strictly to reject noise
* New reset pickup input threshold setting (40150): 0 = lower threshold (default), 1 = higher threshold
* New pickup diagnostic registers:
  * Current, maximum, and initial angle error, and cam phase (30269-30272)
  * Gear tooth runts in the last cycle and since power-up, resets rejected since power-up, and pickup overcaptures since power-up (30273-30276)
* 4-cycle engines will not fire until the cam has been seen aligned with the reset at least once on the current start
* Pickup faults are now acted on whenever the engine is turning, not only while firing. A missing gear tooth pickup is also detected while ready
* The fault output is no longer activated by a stall

## What Has Been Fixed

* Fixed wrong-phase firing on 4-cycle engines, where the timing could lock on 360 degrees out
* Fixed some starts never firing with no fault shown
* Fixed the engine not being detected as rotating on a new start after rotation stopped
* Fixed false wrong number of gear teeth faults on startup and while stalling
* Fixed false missing gear tooth faults after a shutdown and at the end of a coast down
* Improved detection of missing gear tooth, missing reset, missing cam, and misaligned cam conditions, and how they are told apart from a stall
* A shutdown no longer overwrites the first fault recorded
