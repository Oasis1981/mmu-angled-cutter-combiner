# MMU angled cutter combiner

A 6-to-1 filament combiner for multi-material units (MMUs), with a filament switch and a servo-driven cutter built in. It sits between the MMU and the toolhead, so the toolhead needs no cutter.

The cutter is a modified [EREC](https://github.com/kevinakasam/ERCF_Filament_Cutter). The combiner was redrawn for this project, inspired by the one in [EMU](https://github.com/DW-Tas/EMU). See [Credits](#credits).

The blade, rotor and gears all turn on an axis tilted by 15°. The filament is cut at an angle, leaving a pointed end that feeds back through the combiner more easily.

> **Status: working.** The cutter and the macro have been built and tested on the author's printer, a Voron Trident with an EMU MMU and Happy Hare.

![Animation: retract, stop on the switch, open, feed, cut and return](images/demo.gif)

[Watch the video (section, cut and outside views, 64 s)](video/cutter-3-views.mp4)

## Contents

| | |
|---|---|
| [Bill of materials](docs/BOM.md) | Printed parts, hardware and exploded views |
| [Printing](docs/PRINTING.md) | Orientation and what to check in the slicer |
| [Assembly](docs/ASSEMBLY.md) | Step-by-step build |
| [Wiring and setup](docs/SETUP.md) | Servo, switch, Happy Hare macro and calibration |
| [`stl/`](stl) | The four printed parts, in print orientation |
| [`cad/`](cad) | Editable CAD: STEP files and a Fusion archive |
| [`config/`](config) | Klipper / Happy Hare macro |
| [`animation/`](animation) | Interactive 3D animation |

## How it works

1. **Retract to the lane.** The whole filament leaves the toolhead and comes up through the rotor.
2. **Stop on the switch.** When the tip clears the switch in the combiner, the filament stops.
3. **The servo rotates.** The rotor opens and moves the PTFE tube to the toolhead out of the way.
4. **The filament goes out 20–30 mm,** past the blade and into free space.
5. **The servo rotates back and cuts.** The offcut drops, and the PTFE tube lines up with the combiner again.
6. **The filament goes back to its lane,** freshly cut.

| Cut view | Outside view |
|---|---|
| ![Cut view](images/cut.jpg) | ![Outside view](images/outside.jpg) |

## Where it goes in the filament path

```text
MMU lanes → combiner + switch → cutter → PSF sensor → extruder and hotend
```

If you use EMU's [Proportional Sync Feedback (PSF) sensor](<https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor>), fit it **after the cutter**, between the rotor outlet and the toolhead.

## Firmware requirements

The cutter macro needs **[Klipper](https://github.com/Klipper3d/klipper) (or Kalico) and [Happy Hare](https://github.com/moggieuk/Happy-Hare) v3**, the MMU software that drives the lanes and calls the macro. It will not work on its own.

Two settings turn it on:

1. Include the macro file in `printer.cfg`, after the Happy Hare files.
2. Set `gcode_unload_sequence: 1` in Happy Hare's `mmu_parameters.cfg`. With the default value, 0, Happy Hare ignores the macro and nothing is cut.

The full steps are in [Wiring and setup](docs/SETUP.md).

## Why cut here?

- **Simpler toolhead.** There is no blade, lever or cutting zone on the toolhead.
- **No long tube to purge.** The filament is cut only after it has left the hotend, so only the melt zone needs purging.
- **Little waste.** Each swap also drops a short offcut, about 8 mm with a 20 mm feed or 18 mm with a 30 mm feed.

The trade-off: the filament leaves the hotend uncut, so **you still need good tip forming.** A bad tip can jam in the heatbreak or extruder before it reaches the cutter.

## Main dimensions

| | |
|---|---|
| Filament | 1.75 mm |
| Inputs | 6 (5 tilted by about 17°, 1 straight in the centre) |
| Tilt of the cutting plane | 15° |
| Gear teeth (servo : rotor) | 26 : 60 |
| Servo travel (CAD) | 110° |
| Rotor travel (CAD) | 47.67° |
| Blade-to-guide clearance | 0.15 mm per side |
| Switch to blade | about 12 mm |
| Wall plate | 73 × 73 × 4 mm, holes on a 59 × 59 mm square |

## 3D animation

Download the repository and open `animation/index.html` in a browser. You can pause it, slow it down and rotate the model. It needs internet access to load the three.js library.

## Good to know

- The macro uses the values running on the author's printer: 30 mm feed and 100° servo angle. The video and animation show the CAD values: 20 mm and 110°.
- The servo angles depend on how the horn is fitted, so calibrate them on your own build.

## Credits

- **Cutter:** modified from [EREC, Enraged Rabbit Encoder Cutter](https://github.com/kevinakasam/ERCF_Filament_Cutter) by [KevinAkaSam](https://github.com/kevinakasam), [BioKeks](https://github.com/BioCookieYT) and contributors, licensed under GPL-3.0. EREC in turn credits [Filametrix](https://github.com/sorted01/Filametrix) by sorted01 for the original cutter idea.
- **Combiner:** redrawn for this project, inspired by the 8-to-1 combiner with sensor from [EMU](https://github.com/DW-Tas/EMU) by DW-Tas, igiannakas and contributors. No EMU files are included.
- **Macro:** written for [Happy Hare](https://github.com/moggieuk/Happy-Hare) by moggieuk.

**Changes from EREC (2026):**

- Cutter moved from the ERCF selector to a combiner with 6 inputs
- Blade, rotor and gears on an axis tilted by 15°
- Filament switch built in, using a D2F-L microswitch pressed by a magnet
- New frame with a wall plate, fixed cutting guide, rotor fork and servo cradle

This is an independent project. It is not an official part of EREC, EMU or Happy Hare, and is not endorsed by their authors.

## Licence

[GNU General Public License v3.0](LICENSE), the same licence as EREC.

The servo and switch shown in the animation and exploded views are third-party reference models. They are not included as printable parts and are not covered by this licence.
