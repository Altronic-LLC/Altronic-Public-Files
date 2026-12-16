# [DE-4000 Bootloader 3.2.2](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/bootloader_3.2.2.atf)

> **Copyright (c) 2026. All rights reserved.**  
> Altronic, LLC  
> 712 Trumbull Avenue  
> Girard, Ohio 44420  
> United States of America

## Release Kind: Preview Release

For demonstration and shakedown. May contain incomplete features,
bugs of various severity.

## Intended Use and Users

Early release of software intended for internal testing and evaluation. These versions are not final and may contain bugs or incomplete features. They are distributed for testing purposes and are not to be used for production environments or field deployment.

#### Versioning:
- **Web Application:** 3.2.2
- **Controller Module:** 3.2.2
- **Terminal Modules:** 3.2.2

All three must be updated together. This file updates the web application, the controller and every terminal module. After the update, Settings → System Info shows 3.2.2 on every line.

### Changelog (everything new since 3.1.10):

This list covers every change since the [3.1.10 Final Release](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/Final/3.1.10/), including the changes in the [3.1.11 Release Candidate](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/RC/3.1.11/).

#### New Features:

- **Differentials:** Up to 10 differentials, each one a High input minus a Low input (any channel or virtual channel), for example discharge minus suction pressure. Each one has its own label, units, gauge range, Low/High alarm setpoints and Low/High shutdown setpoints with a shutdown class (A, B, C or None) and time delay. Set them up under **Global → Differentials**.

  ![Global → Differentials page](3.2.2/images/differentials-page.jpg)

  Differentials can be placed on a dashboard page as gauges. A gauge turns orange on an alarm and red on a shutdown. Alarms and shutdowns are written to the event log and shown in the status bar, for example "Diff1 High Differential Shutdown: 75.7".

  ![Differential gauges on a dashboard page](3.2.2/images/differentials-dashboard-gauges.jpg)

- **Service Hourmeters:** 10 service hourmeters for maintenance reminders (oil change, spark plugs, air filter, ...). Each one has a label, service interval in hours, and an optional Service Overdue shutdown after a grace period (72 hours by default; the shutdown is off until you turn it on). Find them under the new **Tools** button in the left menu.

  ![Tools → Service Hourmeters](3.2.2/images/service-hourmeters-tools-page.jpg)

  When a hourmeter runs out, the wrench icon in the status bar turns orange and shows how many are due, and a **Service Due** window lists them. **Remind Me Later** hides it for 30 minutes; **Go to Service** opens the Tools page. If the shutdown is on, the window also shows how long until the unit shuts down. Press **Reset** on the hourmeter after the service is done.

  ![Service Due window](3.2.2/images/service-due-popup.jpg)

  Two new virtual channels, **Driver Hourmeter** and **Driven Equipment Hourmeter**, can be shown on the dashboard.

- **Lube Flow Meters:** Each Lube/No-Flow input can now also be used as a flow meter. Enter the volume per lube cycle and its unit (gal, qt, pt, L, fl oz, cc or in³) under **Global → Lube No-Flow**. Flow-Meter 1 uses the Lube/No-Flow 1 input, and so on.

  ![Flow meter setup on the Lube No-Flow page](3.2.2/images/lube-flow-meter-setup.png)

  The **Flow-Meter Consumption** section shows Used today, Used yesterday, Total, Current rate and Cycles, in the unit you pick with **Show in**. **Reset Total** starts the total over. Counts are kept by the controller and survive a power loss. Each flow meter also adds virtual channels named after its input (Used Today, Used Yesterday, Total, Current Rate) for dashboards and trends.

  ![Flow-Meter Consumption](3.2.2/images/lube-flow-meter-consumption.png)

- **Auto Restart Permission switch:** Auto Restart can now be allowed or blocked with a physical Auto/Local switch input or with a **virtual** on-screen button. Under **Global → System Timers → Auto / Local**, set **Switch Type** to Physical or Virtual. With Virtual, add a Toggle for **Auto-Restart-Permission** to a dashboard page. The permission is off at power-up. It turns off by itself after a shutdown caused by another fault, after a manual or remote Stop, and when Stop is pressed during standby. Turning it on resets the restart counter. The status bar shows **[AR Enabled]** or **[AR Disabled]**.

  ![Auto Restart stop/restart setpoints and the Auto / Local section](3.2.2/images/auto-restart-stops-and-auto-local.jpg)

- **Auto Restart warning:** Turning on **Enable Auto Restart** now shows a warning that must be acknowledged with **I Understand - Enable**, reminding you that the unit can crank without warning and to set up a warning state with audible and visual outputs.

- **Pulse Outputs:** A digital output can now **Pulse** in any state, including Standby, for example to flash a beacon or sound a horn before an automatic restart. Set **Pulse on** and **Pulse off** times (0.2 to 3600 seconds, 1 second by default) under **Outputs → Add/Edit Output**. Pulsing outputs show as "P" in the outputs table.

  ![Output set to Pulse in Standby](3.2.2/images/output-pulse-setting.jpg)

- **Default Channel Sorting:** Choose how every channel picker opens: A-Z, Z-A or Ch Num. One setting for the whole unit (panel and every browser) under **Global → System → System Settings**. The default is A-Z, the same as before. The Sorting button in the picker still changes the order while it is open.

  ![Default Channel Sorting in System Settings](3.2.2/images/default-channel-sorting.png)

- **Automatic Save of Modbus Writes:** New setting under **Global → Network → Modbus Settings**. When On, settings changed over Modbus are saved on the unit automatically, at most once every 5 minutes. It is **Off** by default, and on units updated from 3.1.10. Do not turn it on where a SCADA system writes values continuously: every save writes to the unit's internal storage. Writing any value to register 40868 saves the settings on demand.

  ![Automatic Save of Modbus Writes](3.2.2/images/modbus-automatic-save.png)

- **Diagnostics (for Altronic support):** A **Diagnostics** button on the Events page records communication and restart information that helps Altronic support find the cause of nuisance shutdowns. Recording is **Off** by default. When it is On, diagnostic lines appear in the event log (they can be hidden with **Hide Diag**) and the records can be exported to USB. When recording is Off (Events page → **Diagnostics** → **Off**), diagnostics are completely off: nothing is recorded, and no diagnostic banners, messages or Events rows are shown. Turning recording On brings them back.

- **Script functions for channel settings (for script writers):** The Master Script can now read and change channel settings: safety setpoints, classes and timeouts, calibration, sensor and type, precision, filter time, control setpoints and outputs, gauge range, units, the channel name, and the View Only fault-clear setting (`get_channel_...` / `set_channel_...`). A change takes effect at once; call `Save()` in the script to keep it through a power cycle.
  - **Sensor and Type work like the Channels page:** `set_channel_sensor` and `set_channel_type` use the numbers of the **Sensor** and **Type** lists on the Channels page, and do what choosing them on the page and pressing Save does. Choosing a Sensor selects its first Type and loads that Type's defaults (calibration, field adjustments, filter, precision, gauge range, units, safety, alarm and control setpoints, classes, time delays and control outputs); Not Configured (0) also clears the channel's name. Choosing a Type loads its defaults but keeps the six setpoints and both classes, as the page's Apply does. A value the page doesn't offer is refused: the function returns `false` with nothing changed. `get_channel_sensor` and `get_channel_type` return the page's numbers; `get_channel_sensor_code` and `get_channel_type_code` return the controller's own codes.
  - **Units:** `set_channel_units` selects the matching item of the channel's Units list (name or text, any letter case), as choosing it on the Channels page does. As on the page, a temperature unit converts the reading, and a pressure unit changes only the units shown. Any other text selects Custom units with that text.
  - **Channel name:** `set_channel_label(term, ch, text)` renames an input channel the way typing a name on the Channels page and saving does. Fault and alarm messages use the new name at once. It is refused (returns `false`) for a channel whose Sensor is Not Configured, and for a name the controller cannot hold: more than 30 characters, or control characters, quotes or a backslash.
  - **Values with decimals:** the calibration, setpoint, control setpoint and gauge range `get_channel_...` functions return a setting with its decimals (1.123, not 1). Whole values come back as whole numbers.
  - **Flow meters and global settings:** flow meter counts can be read and set (`get_flow_cycles`, `get_flow_today`, `get_flow_yesterday`, ...). Changes a script makes to global settings now appear on open screens.

  Every channel function, its values and its limits, the Sensor and Type tables, and an example that sets up a 4-20 mA input are in [DE-4000 Lua Channel Functions.pdf](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/DE-4000%20Lua%20Channel%20Functions.pdf) (Revision C) in this folder.

#### Improvements:

- **Auto Restart status bar:** The standby banner is no longer green. While the unit waits to restart, the banner flashes amber and red and shows what it is waiting for, for example "Waiting: pressure 5.0 <= 20". A unit that faults while in standby shows a red banner.

  ![Standby banner](3.2.2/images/auto-restart-standby-banner.jpg)

  ![Waiting banner](3.2.2/images/auto-restart-waiting-banner.png)

- **Attempts Exceeded fault text:** When Auto Restart runs out of attempts, the status bar and the event log show one clear message with the value and setpoint, for example "Low Suction W/Auto Start Attempts Exceeded: 5.0 < 10.0". Long messages shrink to fit the status bar.

  ![Attempts Exceeded in the status bar](3.2.2/images/attempts-exceeded-banner.png)

  ![Attempts Exceeded in the event log](3.2.2/images/attempts-exceeded-event-log.jpg)

- **Auto Restart:** A new **Auto Restart Counter** virtual channel shows the restart count on a dashboard. The Auto Restart Low/High Stop inputs can now be virtual channels. A manual start while the switch is in Auto now returns the unit to Auto and resets the retry count.
- **Output Safe-State on Controller Fault:** When the controller latches a fault (script error, script engine failure, hardware safety circuit trip, or loss of communication with a terminal), all analog outputs (4-20 mA) and digital outputs go to 0 and the engine is commanded to stop. Press RESET to recover.
- **Fault Recovery on RESET:** RESET while a script fault is active now clears the fault and restarts the script engine, so the unit recovers without a power cycle.
- **Safe outputs on every controller restart:** The controller's digital outputs 1-4 now go to their off state on every restart, not only at power-up.
- **Channel names up to 30 characters:** The controller keeps the first 30 characters of a channel name, and that is what fault and alarm messages show. The Channels page now refuses to save a changed name longer than 30 characters. It shows, for example, "Channel label is too long: 31 characters, 30 max"; nothing is saved and the typed name stays so it can be shortened. This applies to the Save button and to the Save in the prompts shown when changing channel or leaving the page. A name that was not changed is not checked. Some characters count as two or more, for example ° counts as 2.

  ![A 31-character channel name refused on Save](3.2.2/images/channel-label-too-long.jpg)

- **State 9 countdown banner:** The banner shown during State 9 now uses the name State 9 has been given, for example "Post Lube: 120 secs remaining". When the name is blank or is CoolDown, it still says "CoolDown: ... secs remaining".
- **Live screens:** Settings changed over Modbus or by a script now show on open screens without reloading the page, and a SCADA write no longer reloads every browser. Dashboard virtual channels show right away when a page loads.
- **Debug page:** Analog and digital outputs are shown with their names, and long labels wrap or shrink to fit.
- **On-screen keyboard:** Sized for the 8" display.
- **Communication reliability:** Fewer nuisance NO COMM shutdowns (the controller now keeps retrying a terminal after the first timeout, and late or duplicate replies no longer fail a poll), and fewer controller and terminal watchdog restarts.
- **Analog input reading check (terminal):** A terminal now checks every analog reading before it uses it.
  - A reading that is incomplete, or whose values came back out of order, is discarded and taken again at once.
  - If the second reading also fails, the input keeps its previous value for that reading.
  - This is aimed at the momentary false readings seen in the field, where for a single poll a closed shutdown switch read open or a temperature jumped, and the unit shut down.
- **Terminal analog fault:** If a terminal's analog inputs stop reading for about half a second, the terminal restarts its input converter once.
  - If that does not help, the terminal stops answering the controller, and the unit shuts down with **NO COMM FROM TERM n** about 6 seconds later.
  - Before, the inputs could freeze at their last values while the unit kept running.
  - A power cycle or a terminal reset brings the terminal back.

#### Modbus:

New registers in the 32-bit table (unit ID 200). Registers above 49999 need 6-digit addressing in the SCADA or PLC. The full register list, with what each register holds and whether it can be written, is in [DE-4000 Modbus Register Map.xlsx](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/DE-4000%20Modbus%20Register%20Map.xlsx) (Revision J) in this folder.

| Registers | What |
|---|---|
| 40321-40364 | Auto Restart settings and status (40341 read only) |
| 40763-40792 | Flow meters: total, rate, cycles |
| 40868 | Write any value: save settings |
| 40870-40889 | Lube: cycle time and timer |
| 40890-40899 | Flow meter unit codes |
| 40971-40990 | Flow meters: used today, used yesterday |
| 42000 and up | Input channel settings, per terminal and channel |
| 58000-58499 | Differentials 1-10 |
| 58500-58699 | Service hourmeters 1-10, including a "service done" command |

The 40017 status register has two new codes for the Auto Restart Attempts Exceeded faults: 16764 (low stop input) and 16765 (high stop input).

#### Bug Fixes:

- **Custom fault text in the Events log:** A fault raised by a script with `customFault()` could show a wrong channel name or random characters in front of its message, for example "Fault RPM BLOWDOWN VALVE FAILED TO OPEN". Some calls left no row in the Events log at all. The Events log now shows the message as written: "Fault BLOWDOWN VALVE FAILED TO OPEN".
- **False "failed" message when updating through an ACM-4000:** When the DE-4000 screen is viewed through an ACM-4000, a Web Application update could end with "has failed with error" followed by web page code, although the update had finished. The update screen now waits for the DE-4000 and reports the result. Updates started from 3.1.10 never showed this message. An update started from a 3.2.0 or 3.2.1 Preview through an ACM-4000 still can: reload the page afterwards and check Settings → System Info.
- **Virtual channels on the dashboard:** Fixed virtual channels missing from the dashboard after a power cycle or a configuration load.
- **PID settings:** Fixed an Internal Fault caused by saving a PID setting left blank.
- **Event log:** Fixed duplicate events in the event log.
- **Modbus TCP:** Fixed a connection leak that could stop Modbus TCP and the script server from answering.
- **eRCM license:** Fixed "Internal Server Error" when uploading an eRCM license.
- **Terminal 5 update:** Fixed the firmware update of Terminal 5.
- **Wi-Fi:** Fixed the Wi-Fi IP address not showing on units with the newer Wi-Fi module.
- **Lube flow:** Fixed the flow meter counting twice per lube cycle. The lube cycle time is now shown with decimals instead of whole seconds.
- **Fault and alarm messages after renaming a channel:** After a channel was renamed on the Channels page and saved, fault and alarm messages kept using the old name until the unit was power cycled. They now use the new name at once, and so does `get_channel_label`.
- **Long channel names:** A channel name longer than 30 characters could overwrite the next channel's name in fault and alarm messages after a power cycle or a configuration load. Fixed.
- **Blank Cal Adjust or Cal Endpoint:** Clearing Cal Low/High Adjust or Cal Low/High Endpoint on the Channels page left the old adjustment running while the box showed blank. A blank box now means 0: the box shows 0 and 0 is saved.
- **Input Volts on the Channels page:** After a script or a configuration import changed an input's calibration, Low/High Input Volts (dc) on the Channels page still showed the old values. The page now always shows the calibration the controller runs. `set_channel_cal_low_input` and `set_channel_cal_high_input` also update Input Volts.

### Before You Update From 3.1.10

Some things work differently after this update:

- **Update every board.** The web application, the controller and all terminals must run 3.2.2. A unit with mixed versions shows **FIRMWARE MISMATCH** and may refuse to start.
- **RESET after a restart while running.** If the controller restarts while the engine is running, the unit does not accept START, RUN or a remote/Modbus start until RESET has been pressed once. A PLC that only writes the run register (40701) will need to send a reset as well.
- **Updates need the engine stopped.** A firmware update starts only with the unit in state 0 and every speed input reading 0.
- **Restart on Any Fault** is no longer on the System Timers page. A unit that already has it on shows a read-only notice; it can only be changed by script. Register 40341 is now read only.
- **Attempts Exceeded** is now a panel fault: register 40017 reports 16764 (low) / 16765 (high) instead of 16394, and the terminal and channel registers (40007/40008, 40012/40013) read 0 for this fault. Update SCADA tags that decode 40017.
- **Standby banner** text and colours have changed (see Improvements).
- **Lube flow meters:** totals start again from 0 after the update. Each flow meter now uses the matching Lube/No-Flow input; check the flow meter inputs after updating. A Lube/No-Flow time of 0 now means no fault (before, 0 faulted at once).
- **Service Overdue:** with the shutdown turned on, a Service Overdue shutdown comes back after RESET until the hourmeter is reset on the Tools page.
- **Gauges:** an analog channel with no gauge range now shows 0-100.
- **Channel names over 30 characters** stay as they are until they are edited, and fault and alarm messages show their first 30 characters. A changed name must be 30 characters or fewer to save.
- **Custom state scripts:** a unit running a site-customised state script keeps it during the update, so it does not get the 3.2.2 features until the script is updated.

### Updating From a 3.2.0 or 3.2.1 Preview

Units on a 3.2.0 or 3.2.1 Preview already have most of the changes above. Before updating:

- **Update every board,** as above.
- **From 3.2.0 only: change scripts that set Sensor or Type before you update.** The numbers overlap, so an old call doesn't fail, it does something else:

  | Old call | Meant in 3.2.0 | Does in 3.2.2 |
  |---|---|---|
  | `set_channel_type(t, c, 1)` | analog input | **K Thermocouple** |
  | `set_channel_type(t, c, 2)` | thermocouple input | J Thermocouple |
  | `set_channel_sensor(t, c, 0)` | normally open switch | **Not Configured** (also clears the channel's name) |
  | `set_channel_sensor(t, c, 4)` | K thermocouple | Voltage |
  | `set_channel_sensor(t, c, 9)` | voltage / 4-20 mA | refused (`false`, nothing changes) |

  To make an input 4-20 mA, call `set_channel_type(t, c, 27)`; for 0-5 V, `set_channel_type(t, c, 22)`. Scripts that compare `get_channel_sensor` or `get_channel_type` with the old codes must use `get_channel_sensor_code` / `get_channel_type_code` instead.
- **From 3.2.0 only:** the item on channel names over 30 characters above also applies.

## Files In This Release

- [`bootloader_3.2.2.atf`](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/bootloader_3.2.2.atf): DE-4000 update file (USB update; see instructions below)
- [`3.2.2.zip`](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/3.2.2.zip): ST-Link programming bundle containing `CONTROL_3.2.2.s19`, `TERMINAL_3.2.2.s19` and `update.atf`
- [`DE-4000 Lua Channel Functions.pdf`](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/DE-4000%20Lua%20Channel%20Functions.pdf): script functions for reading and changing channel settings from the Master Script, Revision C (for 3.2.1 and later; no script function changed in 3.2.2)
- [`DE-4000 Modbus Register Map.xlsx`](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/DE-4000%20Modbus%20Register%20Map.xlsx): Modbus register map, Revision J (16-bit and 32-bit tables; the revision history is inside the workbook)

## Where To Find This Release

### DE-4000 bootloader update version 3.2.2

# [DE-4000 Bootloader 3.2.2](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/bootloader_3.2.2.atf)

## Update Instructions

### For DE-4000 with Version >= 3.0.0
1. **Download DE-4000 Bootloader Version 3.2.2**: [Download from GitHub](https://github.com/Altronic-LLC/Altronic-Public-Files/blob/main/DE4000_Firmware_Releases/PR/3.2.2/bootloader_3.2.2.atf?download=)
2. **Prepare USB**: Copy the file onto a USB Flash Drive (FAT32)
3. **Prepare Device**: Power on the DE-4000 you would like to update. The engine must be stopped (State = 0, RPM = 0)
4. **Connect USB**: Insert the USB Flash Drive into the DE-4000
5. **Access Menu**: Click Settings (gear icon)
6. **Navigate to System**: Click System Info. The file list is read from the USB drive; this takes up to a minute (click Refresh if needed). Each module shows **Firmware Available**
7. **Update each module from the bottom up**: Terminal Module 4 (or your highest terminal) down to Terminal Module 1, then the Controller Module, then the Web Application. For each one:
   - Click **Firmware Available** on its line and check the file shown (`TERMINAL_3.2.2.bin`, `CONTROL_3.2.2.bin` or `WEBAPP_3.2.2`). If the USB drive also holds update files of other versions, click the 3.2.2 file
   - Click **Proceed to Update**, then **Proceed**, then **Begin Update**
   - Wait for "The firmware update ... has successfully completed" (about 2 minutes per board, about 5 minutes for the Web Application) and click **Close**
8. **Finalize**: Open System Info again and check that every line shows 3.2.2. Press RESET to clear the Fault Power Up message

### For DE-4000 With Version < 3.0.0
https://www.altronic-llc.com/wp-content/uploads/DE-4000_QSG_07-25.pdf

### Required Hardware
- DE-4000 Controller Board
- DE-4000 Terminal Board
- USB Flash Drive (≥ 2GB, FAT32)
- HMI or PC

---
---
