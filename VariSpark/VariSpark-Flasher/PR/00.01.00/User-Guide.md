# VariSpark Flasher — User Guide

The VariSpark Flasher loads new application firmware into a VariSpark Slave
ignition over CAN. It is one Windows program: no installer and no key file.
It runs on your PC and shows its screen in your web browser.

## What you need

* A Windows 10 or 11 PC (64-bit).
* A CAN adapter, with its driver installed:
  * Kvaser (Leaf, USBcan): Kvaser CANlib drivers, or
  * PEAK PCAN-USB: PEAK PCAN-Basic driver.
* A CAN connection to the unit's CAN port, with the bus correctly terminated.
* The firmware file (`.srec`) from the `/VariSpark` folder of this repository.

## Before you start

1. **Stop the ignition.** Do not flash a unit while it is firing.
2. Connect the CAN adapter to the PC and to the unit, and power the unit.
3. Plan to keep the unit powered and connected until the flash finishes.

## Flashing a unit

1. **Start the tool.** Run `VariSpark-Flasher_00.01.00.exe`. A small console
   window opens and the tool's page opens in your browser at
   `http://127.0.0.1:8765`. If the page does not open, type that address into
   your browser. If Windows warns about an unrecognized program, choose
   **More info → Run anyway** (the tool is not yet code-signed).
2. **Check the status bar** under the title:

   | Status | Meaning |
   |---|---|
   | UNIT ONLINE | The adapter is working and a unit is talking on the bus. Ready. |
   | BUS TRAFFIC | The adapter sees CAN traffic but not a VariSpark unit. Check the node and wiring. |
   | NO TRAFFIC | The adapter works but sees nothing. Check power, wiring and termination. |
   | NO ADAPTER | No adapter found. Check the USB cable and the adapter driver. |
   | IN USE | A flash is running. |

3. **Open the firmware.** Click **Open .srec file…** and choose the firmware
   file. The **Firmware build** box shows the file and checks it: the
   signature must read **ALVS** and the Image CRC must match the CRC in that
   firmware's release notes (for 01.01.00: **F8D9139A**). A damaged or wrong
   file is marked invalid and cannot be flashed.
4. **Pick the unit's node** (Node 1 or Node 2) under **Unit**. Most single
   units are Node 1.
5. **Press FLASH.** The Progress list ticks off each step, and a bar shows the
   download with speed and time left. A full flash takes about 1½ minutes.
6. **Power-cycle the unit if asked.** If a red banner says *Power-cycle the
   unit now*, switch the unit off and back on. The tool catches it in its
   first few seconds after power-up. This is normal after the unit has been
   running.
7. **Wait for the result.** When it is done the progress bar disappears and a
   box appears, with a short chime:
   * **✓ Flash complete**: the unit is running the new firmware. The box shows
     the unit's serial number and the firmware CRC. Press **OK**.
   * **✕ Flash failed**: the box gives the reason. Check the connection and
     power and press **FLASH** again.
8. After updating to a new firmware version, do any unit setup listed in that
   firmware's release notes. For 01.01.00 see *Required Unit Setup After
   Updating* in `/VariSpark/PR/01.01.00/Readme.md`.

To flash more units, connect the next unit and repeat from step 2. You do not
need to reopen the file.

The firmware list keeps the last 5 files you opened; older ones drop off on
their own, and opening the same file again replaces its earlier entry. To
take a file off the list, select it and click **Remove from list**.

## If something goes wrong

* **Do not press Cancel during the download** unless you must. A stopped
  download, or power lost during it, leaves the unit without working firmware.
  The unit is not damaged: its bootloader stays in place, and flashing again
  restores it.
* **The unit is not found:** check the node number, CAN wiring and
  termination, and that the unit is powered. Power-cycle the unit when the
  tool asks.
* **The page stops updating:** close the browser tab and open
  `http://127.0.0.1:8765` again. If the status bar says *TOOL STOPPED*, the
  program was closed. Start it again.
* **The page will not open, or says the tool is already running:** only one
  copy can run at a time. Close the other copy's console window first.

## Flash history

The **History** table on the page lists every flash on this PC with the date,
result, unit serial number and firmware CRC. It is also saved as
`%USERPROFILE%\.vsflash\history.csv` for your records. Firmware files you open
are copied to `%USERPROFILE%\.vsflash\uploads`.

## Closing the tool

Close the browser tab and then the tool's console window. Closing only the
browser tab leaves the tool running.

## Advanced options

Start the program from a command prompt to use these:

| Option | Use |
|---|---|
| `-adapter kvaser` or `-adapter pcan` | Use only that adapter type (default: Kvaser first, then PEAK). |
| `-channel N` | Adapter channel, if the PC has more than one. |
| `-no-browser` | Do not open the browser automatically. |
| `-sim` | Practice with a simulated unit. No hardware is used. |
