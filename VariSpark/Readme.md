# VariSpark Slave

Firmware and Windows tools for the Altronic VariSpark Slave ignition (ALTVS),
organized by release
stage as described in the [repository README](../README.md):

| Folder | Stage |
|---|---|
| `PR` | Preview Release: for evaluation, not production |
| `RC` | Release Candidate |
| `Final` | Validated; the recommended version |
| `Archive` | Superseded versions |

A version keeps the same file name as it is promoted from PR to RC to Final.
Versions are MM.mm.bb (Major.Minor.Bugfix).

---

# [01.01.00](PR/01.01.00/ALTVS_APP_v01.01.00.srec)

**Preview Release.** Adds coil kV auto-calibration: the kV reported for each
coil is corrected for coil-to-coil and unit-to-unit differences, on by default
(register 40497). Each unit needs a one-time setup after updating. Full notes,
setup and known issues: [PR/01.01.00/Readme.md](PR/01.01.00/Readme.md).

---

# [01.00.00](Final/01.00.00/ALTVS_APP_v01.00_0xee5d022e.srec)

**Final.** The current production release. Notes:
[Final/01.00.00/Readme.md](Final/01.00.00/Readme.md).

---

# [VariSpark Flasher 00.01.00](VariSpark-Flasher/PR/00.01.00/VariSpark-Flasher_00.01.00.exe)

**Preview Release.** Windows tool that loads VariSpark Slave firmware over CAN
with a Kvaser or PEAK PCAN-USB adapter. Notes:
[VariSpark-Flasher/PR/00.01.00/Readme.md](VariSpark-Flasher/PR/00.01.00/Readme.md).

---

# [VariSpark Monitor 00.01.00](VariSpark-Monitor/PR/00.01.00/VariSpark-Monitor_00.01.00.exe)

**Preview Release.** Windows tool that shows a unit's live values and settings
in your browser over Modbus RS-485, records them to CSV, and changes settings
with confirmation. Notes:
[VariSpark-Monitor/PR/00.01.00/Readme.md](VariSpark-Monitor/PR/00.01.00/Readme.md).
