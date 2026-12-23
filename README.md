# MMU angled cutter combiner

A 6-to-1 filament combiner for multi-material units (MMUs), with a filament switch and a servo-driven cutter built in. It sits between the MMU and the toolhead, so the toolhead needs no cutter.

It is based on the [EMU](https://github.com/DW-Tas/EMU) combiner and the [EREC](https://github.com/kevinakasam/ERCF_Filament_Cutter) filament cutter. See [Credits](#credits).

The blade, rotor and gears all turn on an axis tilted by 15°. The blade is meant to cut the filament at an angle, leaving a pointed end that feeds back through the combiner more easily.

> **Status: prototype.** The motion and clearances were checked in CAD. This version has not been validated on the bench: print fit, strength and cut quality are still to be tested.

![Section view](images/section.jpg)

[Watch the video (section, cut and outside views, 64 s)](video/cutter-3-views.mp4)

## Contents

| | |
|---|---|
| [Bill of materials](docs/BOM.md) | Printed parts, hardware and exploded view |
| [Printing](docs/PRINTING.md) | Orientation and what to check in the slicer |
| [Assembly](docs/ASSEMBLY.md) | Step-by-step build |
| [Wiring and setup](docs/SETUP.md) | Servo, switch, Happy Hare macro and calibration |
| [`stl/`](stl) | The four printed parts, in print orientation |
| [`config/`](config) | Klipper / Happy Hare macro |
| [`animation/`](animation) | Interactive 3D animation |

## How it works

1. **Retract to the lane.** The whole filament leaves the toolhead and comes up through the rotor.
2. **Stop on the switch.** When the tip clears the switch in the combiner, the filament stops.
3. **The servo rotates.** The rotor opens and moves the PTFE tube to the toolhead out of the way.
4. **The filament goes out 20 mm,** past the blade and into free space.
5. **The servo rotates back and cuts.** The offcut drops, and the PTFE tube lines up with the combiner again.
6. **The filament goes back to its lane,** freshly cut.

| Cut view | Outside view |
|---|---|
| ![Cut view](images/cut.jpg) | ![Outside view](images/outside.jpg) |

## Why cut here?

- **Simpler toolhead.** There is no blade, lever or cutting zone on the toolhead.
- **No long tube to purge.** The filament is cut only after it has left the hotend, so only the melt zone needs purging.
- **Little waste.** Each swap also drops a short offcut, about 8 mm with a 20 mm feed.

The trade-off: the filament leaves the hotend uncut, so **you still need good tip forming.** A bad tip can jam in the heatbreak or extruder before it reaches the cutter.

## Main dimensions

| | |
|---|---|
| Filament | 1.75 mm |
| Inputs | 6 (5 tilted by about 17°, 1 straight in the centre) |
| Tilt of the cutting plane | 15° |
| Gear teeth (servo : rotor) | 26 : 60 |
| Servo travel | 110° |
| Rotor travel | 47.67° |
| Blade-to-guide clearance | 0.15 mm per side |
| Switch to blade | about 12 mm |
| Wall plate | 73 × 73 × 4 mm, holes on a 59 × 59 mm square |

## 3D animation

Download the repository and open `animation/index.html` in a browser. You can pause it, slow it down and rotate the model. It needs internet access to load the three.js library.

## Known limits

- An earlier version, with only the blade tilted, bent the filament instead of cutting it cleanly. This version tilts the whole mechanism and guides the filament close to the blade. Whether that solves the problem still has to be proven.
- The macro is adapted from one used with an earlier cutter. The values for this version are starting points.

## Credits

This project combines and modifies two open designs:

| Original | Authors | Used for | Licence |
|---|---|---|---|
| [EMU](https://github.com/DW-Tas/EMU), 8-to-1 combiner with sensor | DW-Tas, igiannakas and contributors | Combiner | CC BY-NC-SA 4.0 |
| [EREC, Enraged Rabbit Encoder Cutter](https://github.com/kevinakasam/ERCF_Filament_Cutter) | [KevinAkaSam](https://github.com/kevinakasam), [BioKeks](https://github.com/BioCookieYT) and contributors | Cutter | GPL-3.0 |

EREC in turn credits [Filametrix](https://github.com/sorted01/Filametrix) by sorted01 for the original cutter idea. The macro is written for [Happy Hare](https://github.com/moggieuk/Happy-Hare) by moggieuk.

**Changes made in this project (2026):**

- Combiner redesigned with 6 inputs instead of 8
- Filament sensor changed to a D2F-L microswitch pressed by a magnet
- Cutter moved from the ERCF selector to the combiner, with the blade, rotor and gears on an axis tilted by 15°
- New frame with a wall plate, fixed cutting guide, rotor fork and servo cradle

This is an independent project. It is not an official part of EMU, EREC or Happy Hare, and is not endorsed by their authors.

## Licence

The two originals use different licences, so each part keeps the licence of the design it comes from:

| Files | Licence |
|---|---|
| `stl/combiner.stl` | [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt) |
| `stl/frame.stl`, `stl/rotor.stl`, `stl/servo_gear.stl`, `config/` | [GPL-3.0](LICENSES/GPL-3.0.txt) |
| Documentation, images, video and animation | [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt) |

The combiner may not be used commercially, so the complete unit may not be sold without permission from the EMU authors.

The servo and switch shown in the animation and exploded view are third-party reference models. They are not included as printable parts and are not covered by these licences.
