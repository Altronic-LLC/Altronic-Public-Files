# [ACM-ExpandedComms 1.0.2](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/ACM4000_Releases/PR/acm-ExpandedComms/1.0.2/acm-ExpandedComms-1.0.2.atf)

> **Copyright (c) 2026. All rights reserved.**  
> Altronic, LLC  
> 712 Trumbull Avenue  
> Girard, Ohio 44420  
> United States of America

## Release Kind: Preview Release

For demonstration and shakedown. May contain incomplete features,
bugs of various severity.

## Intended Use and Users

An early release intended for internal testing and evaluation. Not
validated for deployment on production systems; not for sale or general
distribution.

This release supersedes the [ACM-ExpandedComms 1.0.1](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/ACM4000_Releases/RC/acm-ExpandedComms/1.0.1/) release candidate. It updates both the Cat CDL software on the ACM-4000 and the firmware of the Cat interface processor (the "Cat micro") inside the ACM-4000.

#### Versioning:
- **ACM-ExpandedComms:** 1.0.2
- **Cat micro firmware:** 1.0.2 (reported by the micro as `1.0.2-g9d76a59`)
- **Cat CDL reader:** 1.0.2

#### Updates from:
- ACM-ExpandedComms 1.0.0 (the Cat package inside acm-core 1.0.0 and acm-core 1.0.1)
- ACM-ExpandedComms 1.0.1 (release candidate)

---

## What's New in 1.0.2

**Cat data no longer stops on its own**
- The Cat micro now recovers by itself after any communication error with the ACM-4000. On 1.0.0 and 1.0.1, a single error could leave it deaf until the unit was power-cycled.
- After the ACM-4000 restarts, or after the micro restarts, the ACM-4000 sends the Cat register list again automatically.
- The micro reports how many register requests it stored, and the ACM-4000 checks that the whole list arrived. If it did not, the list is sent again.
- A register list that stops arriving part way is dropped and asked for again, instead of leaving the micro waiting.
- Saving the Cat device in the MDI while Cat data is running no longer leaves two copies of the Cat reader fighting over the micro.

**Safer updates**
- The Cat micro is reprogrammed only when it needs it. Installing 1.0.2 again on a unit that already has it does not touch the micro.
- Before reprogramming, the update checks which firmware the micro runs and refuses anything it cannot reprogram safely.
- The update can no longer hang when a Cat device is configured. With 1.0.1, the update could wait forever on such units, the page stayed on "Update in Progress" and the unit never restarted.
- If the micro stops answering during reprogramming, the update gives up after 30 seconds instead of waiting forever, and the micro keeps a state that a second install can finish.

## Where To Find This Release

### ACM-ExpandedComms update version 1.0.2

[ACM-ExpandedComms 1.0.2](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/ACM4000_Releases/PR/acm-ExpandedComms/1.0.2/acm-ExpandedComms-1.0.2.atf)

## Update Instructions

### From the MDI page (MDI 1.7.2 or later)

1. **Download ACM-ExpandedComms 1.0.2**: [Download from GitHub](https://github.com/Altronic-LLC/Altronic-Public-Files/raw/refs/heads/main/ACM4000_Releases/PR/acm-ExpandedComms/1.0.2/acm-ExpandedComms-1.0.2.atf?download=)
2. **Open the MDI**: in a browser on a PC connected to the ACM-4000, or on the ACM-4000 screen
3. **Access Menu**: Click the Hamburger button on the MDI
4. **Navigate to System**: Click System Info
5. **Select the file**: Under Upload Firmware, click Select file... and choose `acm-ExpandedComms-1.0.2.atf`
6. **Check it**: Click Send to unit. The page shows "Ready to install" and lists `acm-4000-catcdl 1.0.2`
7. **Install**: Click Install and restart
8. **Finalize**: Keep the power on. When the update is complete, the ACM-4000 restarts automatically. System Info then shows Expanded Comms Version 1.0.2

### From a USB drive

1. **Download ACM-ExpandedComms 1.0.2** (link above) and copy it onto a USB flash drive
2. **Connect USB**: Insert the USB flash drive into the ACM-4000
3. **Access Menu**: Click the Hamburger button on the MDI, then System Info
4. **Locate Update File**: Under Update from USB Drive, click Check for drive and select the file
5. **Install** and keep the power on until the ACM-4000 restarts automatically

## Target, Tools, and Equipment

### Required Hardware
- ACM-4000 device
- PC on the ACM-4000's network, or a USB Flash Drive (≥ 2GB)

### Build

| File | SHA-256 |
|---|---|
| `acm-ExpandedComms-1.0.2.atf` | `686acff23dd9a77c6948c45a293bad8db90a17545ddaeae0eae028ed1cc276bf` |
| `ACM-4000-CATCDL_1.0.2-1_arm64.deb` | `ec7161dd7c8ea521084b0894a1c0bc9bd9f195a408dc2c4b03df5595582e5978` |

Built from MDI-CDL-GO `2d8670b`, ACM4000-CatComs-STM32 `9d76a59`, MDI-Gateway (micro flasher) `30f53ae` and CM4_Core `54dd3ac`.
