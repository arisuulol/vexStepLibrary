# VEX V5 parts as STEP files

1,515 VEX V5 robotics parts as STEP files, ready for any CAD program, with a searchable index. Converted from the [VEX-CAD Inventor library](https://github.com/VEX-CAD/VEX-CAD-Inventor) 1.4.2.

## What is here

| | files | what |
|---|---|---|
| [`parts/`](parts) | 1,371 | Everything you build a robot from. Start here. |
| [`sub-parts/`](sub-parts) | 64 | Pieces of other parts, such as a wheel without its shaft insert. |
| [`field/`](field) | 80 | The 2024-25 High Stakes field and its game objects. |
| [`index.csv`](index.csv) | | Size, origin, volume, mass and material of every file. |
| [`AGENTS.md`](AGENTS.md) | | How to search and load the library from code. Give this to an AI agent. |

Inside `parts/`: `Structure` (C-channel, angle, plate, gussets, screws, standoffs), `Motion` (gears, sprockets, chain, wheels, shafts, bearings, pneumatics), `Electronics` (brain, motors, sensors) and `Miscellaneous`.

## Get a part

**One part:** open [`index.csv`](index.csv) on GitHub, type in its search box, then open that file and press the download button.

**Everything** (about 675 MB to download, 3.2 GB on disk):

```
git clone https://github.com/arisuulol/vexStepLibrary.git
```

The full field file is stored with [Git LFS](https://git-lfs.com). Without Git LFS, or if you use "Download ZIP", you may get a small text file in its place. All other files work normally.

**Open it:** use Insert, Import or Open in Fusion, Onshape, SolidWorks, Inventor, FreeCAD or any other program that reads STEP.

## Good to know

- Names count holes: `Alu C 1x2x1x35` is a 1x2x1 aluminum C-channel, 35 holes long.
- Many masses are estimates or unknown. `mass_basis` in the index says which. Do not use them for a weight limit without checking.
- 18 files (2.75 in omni wheels, 2 in mecanum wheels, 5.5 W motor) have small surface errors. They are fine to place, but cutting or joining them may fail.
- These files are static. They do not have Inventor's size options, so each size is its own file.

## Credits and rights

The models were made by the [VEX-CAD team and its contributors](https://github.com/VEX-CAD/VEX-CAD-Inventor#inventor-library-contributors). This repo only converts them to STEP and adds the index.

This is an unofficial community copy. It is not affiliated with or endorsed by VEX Robotics, Innovation First or the VEX-CAD team. VEX and the product names belong to their owners.

The original library has no licence file, so this repo cannot grant you one. If you own any of this work and want it changed or removed, please open an issue.
