[README (1).md](https://github.com/user-attachments/files/36838502/README.1.md)
# OrcaSlicer Profiles for Flashforge Creator 5 and Creator 5 Pro (Wipe Tower Fix)

Printer, filament and process profiles (V4.9) with a fix for wipe tower (prime tower) crashes.

Based on the Kreativling profiles for the Anycubic Kobra S1, adapted to the Creator 5 (Pro). Status: 23 December 2026.

**Download:** get the ZIP from the [latest release](../../releases/latest).

**Questions?** Ask in the [3D printing forum thread](https://forum.drucktipps3d.de/forum/thread/49762-flashforge-creator-5-pro-slicer-profile/).

<img src="multicolor-print.webp" width="600" alt="Multicolor print on the Creator 5">

## Tested with

- OrcaSlicer 2.4.2 (recommended)
- Printer firmware 1.94 (newer firmware has not been tested by me)
- Import into Flashforge Studio should work but is untested

**Warning:** newer OrcaSlicer versions (e.g. 2.5) can make fast travel moves across the wipe tower without a Z-hop. This can drag the nozzle over the tower and damage it.

## The wipe tower fix

**Problem:** the tower falls over, or the nozzle crashes into it. The "Retract at toolchange" setting ignores its unretract value and pushes the filament fully back. During long pauses filament oozes out and forms a blob, which can catch on the tower.

**Fix:** the V4.90 printer profile does not use "Retract at toolchange". It uses its own custom G-code command at the extruder end instead, which prevents the blob. The wipe tower is also deliberately less rigid, so in a collision the tower gives way before the nozzle is damaged. With this setup the problem has not occurred again. The new wipe tower also weighs only a few grams.

<img src="wipe-towers.webp" width="600" alt="Wipe towers from test prints">

<img src="wipe-tower-top.webp" width="400" alt="Top view of a wipe tower">

## Features

- Support for multiple nozzle sizes
- Purge line for every used extruder in the start G-code, so no manual loading on the display is needed (just insert the filament until the clamp lever grips it)
- Better print stability and surface quality, less ringing and VFA
- Scarf seam (almost invisible) enabled and tuned in all profiles
- Tuned bed adhesion, overhangs and bridges
- Settings for textured PEI, smooth, holographic, carbon-look and other build plates
- Fuzzy light PETG, optimized transparent PETG
- Support interface profiles using a second material
- Internal air filtering above 250 °C nozzle temperature, plus 2 minutes after the print

<img src="print-spheres.webp" width="400" alt="Printed lattice spheres with supports">

## Materials

- **Standard:** PLA, PLA Silk, PETG, PCTG
- **Flexible:** TPU 95A, PEBA 90A (e.g. airless basketball, with PLA supports), TPE 83A (eSUN)✻, TPU 70A (Recreus)✻
- **Technical:** Nylon PA12, Nylon EasyPA (SUNLU), CPE HG100 (Fillamentum), CPE HT (Fiberlogy)

✻ requires the extruder mod - included in the zip file

## Installation

1. Download and unzip the release. Start OrcaSlicer.

   <img src="1-start.png" width="600" alt="OrcaSlicer start screen">

2. Choose **File > Import > Import Configs** (German UI: *Datei > Importieren > Konfigurationen importieren*).

   <img src="2-import-menu.png" width="500" alt="Import Configs menu">

3. Open the folder for your printer (**Creator 5** or **Creator 5 Pro**). Import the printer profile:

   <img src="3-select-printer.png" width="600" alt="Printer profile file">

4. Import the filament profiles you want:

   <img src="4-select-filament.png" width="600" alt="Filament profile files">

5. Import the process profiles you want:

   <img src="5-select-process.png" width="600" alt="Process profile files">

6. Select the printer profile ending in **"V4.90 -wipetower fix"**, then your filament and process profiles.

   <img src="6-choose-profiles.png" width="800" alt="Printer, filament and process selection">

## Connect the printer

Enter host type, IP address, API key and serial number in the print host settings.
The connection data is on the printer's nameplate.

<img src="connect-printer.webp" width="600" alt="Print host settings dialog">

## Soft TPU extruder mod

The stock extruder handles TPU down to 90A. The included STP part allows TPU down to 70A. I recommend printing it in nylon (PETG also works). It may need some sanding so that it fits exactly and the gears still turn very easily after installation.

<img src="tpu-mod-1.jpg" width="300" alt="Soft TPU extruder mod"> <img src="tpu-mod-2.jpg" width="300" alt="Soft TPU extruder mod, detail"> 

## Tools

[FlashForgeUI](https://github.com/Parallel-7/FlashForgeUI-Electron) for camera view and remote control. 

## Questions and support

Please ask your questions in the [thread at the German 3D printing forum drucktipps3d.de](https://forum.drucktipps3d.de/forum/thread/49762-flashforge-creator-5-pro-slicer-profile/).

Use at your own risk and watch your first prints.
