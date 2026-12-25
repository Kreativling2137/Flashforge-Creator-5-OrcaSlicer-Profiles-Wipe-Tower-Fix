
# OrcaSlicer Profiles for Flashforge Creator 5 and Creator 5 Pro (Wipe Tower Fix)

Printer, filament and process profiles (V4.9) with a fix for wipe tower (prime tower) crashes.

**Download:** get the ZIP from the [latest release](../../releases/latest).

**Questions?** Ask in the [3D printing forum thread](https://forum.drucktipps3d.de/forum/thread/49762-flashforge-creator-5-pro-slicer-profile/).

<img src="images/multicolor-print.webp" width="600" alt="Multicolor print on the Creator 5">

## Tested with

- OrcaSlicer 2.4.2 (recommended)
- Printer firmware 1.94 (newer firmware has not been tested by me)
- Import into Flashforge Studio should work but is untested

**Warning:** newer OrcaSlicer versions (e.g. 2.5) can make fast travel moves across the wipe tower without a Z-hop. This can drag the nozzle over the tower and damage it.

## The wipe tower fix

**Problem:** the tower falls over, or the nozzle crashes into it. The "Retract at toolchange" setting ignores its unretract value and pushes the filament fully back. During long pauses filament oozes out and forms a blob, which can catch on the tower.

**Fix:** a custom G-code command at the end of the extruder G-code. The wipe tower is also deliberately less rigid, so in a collision the tower gives way before the nozzle is damaged.

<img src="images/wipe-towers.webp" width="600" alt="Wipe towers from test prints">

<img src="images/wipe-tower-top.webp" width="400" alt="Top view of a wipe tower">

## Features

- Support for multiple nozzle sizes
- Purge line for every used extruder in the start G-code, so no manual loading on the display is needed (just insert the filament until the clamp lever grips it)
- Better print stability and surface quality, less ringing and VFA
- Tuned seams, bed adhesion, overhangs and bridges
- Settings for several build plate types
- Fuzzy light PETG, optimized transparent PETG
- Support interface profiles using a second material
- Internal air filtering above 250 °C nozzle temperature, plus 2 minutes after the print

<img src="images/print-spheres.webp" width="400" alt="Printed lattice spheres with supports">

## Materials

PLA, PLA Silk, PETG, PCTG, TPU 95A, PEBA 90A (with PLA support), TPE 83A*, TPU 70A*, Nylon PA12, Nylon EasyPA, CPE HG100, CPE HT

\* requires the extruder mod

## Installation

1. Download and unzip the release. Start OrcaSlicer.

   <img src="images/1-start.png" width="600" alt="OrcaSlicer start screen">

2. Choose **File > Import > Import Configs** (German UI: *Datei > Importieren > Konfigurationen importieren*).

   <img src="images/2-import-menu.png" width="500" alt="Import Configs menu">

3. Open the folder for your printer (**Creator 5** or **Creator 5 Pro**). Import the printer profile:

   <img src="images/3-select-printer.png" width="600" alt="Printer profile file">

4. Import the filament profiles you want:

   <img src="images/4-select-filament.png" width="600" alt="Filament profile files">

5. Import the process profiles you want:

   <img src="images/5-select-process.png" width="600" alt="Process profile files">

6. Select the printer profile ending in **"V4.90 -wipetower fix"**, then your filament and process profiles.

   <img src="images/6-choose-profiles.png" width="800" alt="Printer, filament and process selection">

## Connect the printer

Enter host type, IP address, API key and serial number in the print host settings.

<img src="images/connect-printer.webp" width="600" alt="Print host settings dialog">

## Soft TPU extruder mod

The stock extruder handles TPU down to 90A. The included STP part allows TPU down to 70A. I recommend printing it in nylon (PETG also works). It may need some sanding to fit.

<img src="images/tpu-mod-1.jpg" width="300" alt="Soft TPU extruder mod"> <img src="images/tpu-mod-2.jpg" width="300" alt="Soft TPU extruder mod, detail">

## Tools

[FlashForgeUI](https://github.com/Parallel-7/FlashForgeUI-Electron) for camera view and remote control. The connection data is on the printer's nameplate.

## Questions and support

Please ask your questions in the [thread at the German 3D printing forum drucktipps3d.de](https://forum.drucktipps3d.de/forum/thread/49762-flashforge-creator-5-pro-slicer-profile/).

Use at your own risk and watch your first prints.
