# VariSpark Monitor — User Guide

VariSpark Monitor shows a VariSpark Slave's live values and settings in your web
browser, over the unit's Modbus RS-485 port. It can also change settings, with a
confirmation step before anything is written.

## What you need

* A Windows 10 or 11 PC (64-bit).
* A USB to RS-485 converter (2-wire), with its Windows driver installed.
* The VariSpark Slave powered, with its Modbus RS-485 terminals wired to the
  converter.
* `VariSpark-Monitor_00.01.00.exe`. There is nothing to install.

The unit's Modbus port runs at 38400 baud, 8 data bits, no parity, 1 stop bit
(8N1). The tool uses node 1 unless you tell it otherwise (see Advanced options).

## Starting the tool

1. Plug in the USB RS-485 converter.
2. Double-click `VariSpark-Monitor_00.01.00.exe`. If Windows shows "Windows
   protected your PC", click **More info**, then **Run anyway**.
3. A small window opens. If the PC has one USB serial port, the tool uses it.
   If it has more than one, the window lists them: type the number of the
   RS-485 converter and press Enter.
4. The page opens in your web browser. Leave the small window open while you
   use the page; closing it stops the tool.

The page only runs on this PC (http://127.0.0.1:8080). It is not reachable from
the network.

## Reading the page

The top line shows the connection:

| Shows | Meaning |
|---|---|
| **unit responding** | The unit is answering. Values update about 4 times a second. |
| **COM port open, unit not answering** | Check the wiring, the unit's power, the node number and that the A and B wires are not swapped. |
| **COM port not open** | The converter was unplugged or another program is using it. |

The sections below show:

* **Ignition**: whether the unit is firing, why not if it is not, and its
  status and alarm flags.
* **Power and timing**: supply and rail voltage, temperature, speed and profile.
* **Cylinders**: per-output values (spark voltage, current and diagnostics).
* **Trend**: a short live graph.
* **Reset and fire pulses** and **Events** (status changes and messages).
* **All input registers**: every live value, with a filter box.
* **Settings**: every setting (holding registers 40001-40500) with its current
  value, limits and whether it can be changed.

## Recording

Type a label and click **Record CSV** to log the live values to a file; click
again to stop. **Add note** puts a line of text in the event log and the
recording. Recordings go to `Documents\VariSpark Monitor` in your user folder.

## Changing settings

Each setting is marked:

* **Open**: can be changed at any time.
* **Stopped**: can be changed only while the ignition is not firing. The tool
  checks this again just before writing and then applies the change.
* **Locked**: cannot be changed with this tool (factory calibration, CAN
  settings and similar).

To change settings:

1. Type the new values in the Settings table. Changed values are highlighted
   and listed in a bar at the bottom of the page.
2. Click **Preview and confirm…**. The dialog shows each change, old and new.
3. Click **Write to unit**. The tool writes the values and reads them back.
4. Changes are lost at the next power-up unless you save them: click **Save
   config to flash** and confirm.

The command buttons above the table (reset min/max, reset counts, clear and
acknowledge alarms, reload saved config, save config to flash) each ask for
confirmation first. Every write is listed in the **Write journal** at the
bottom of the page.

Only change settings you understand. Wrong values can stop the ignition firing
or damage coils and spark plugs.

## Coil kV calibration (firmware 01.01.00 and later)

* **Coil Cal Mode** (40497): 0 Off, 1 Log, 2 On. On by default at power-up.
* **Coil Cal Max dA Chg** (40498): the largest correction step, 0.1% units.
* The calibration state and the largest correction are in the input registers
  30235-30237 (filter for "Coil Cal").

## Closing the tool

Close the small window, or press Ctrl+C in it. Any recording in progress is
closed first. Closing the browser tab alone leaves the tool running.

## Troubleshooting

| Problem | What to do |
|---|---|
| "open COMx: ... is another program using it?" | Close other programs that use the converter, then start the tool again. |
| "page address 127.0.0.1:8080 ... already open?" | The tool is already running; use the page it opened, or close the other window first. |
| "no COM ports found" | Plug in the converter and check its driver in Device Manager. |
| Unit not answering | Check power and wiring; try swapping A and B; check the node with `-unit`. |
| Values freeze | Look at the small window and the Events list for errors; unplugging the converter stops updates until it is reconnected and the tool restarted. |

## Advanced options

Run the tool from a command prompt to choose these:

| Option | Default | Meaning |
|---|---|---|
| `-port COM5` | asks | COM port of the RS-485 converter |
| `-unit 2` | 1 | Modbus node of the unit |
| `-baud 38400` | 38400 | RS-485 baud rate |
| `-listen 127.0.0.1:8081` | 127.0.0.1:8080 | page address (use another port to run two copies) |
| `-logdir <folder>` | Documents\VariSpark Monitor | where recordings go |
| `-no-browser` | off | do not open the browser |
