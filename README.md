# MMU angled cutter combiner

A 6-to-1 filament combiner for MMUs with a filament switch and a servo-driven cutter in one unit. It sits between the MMU and the toolhead, so the toolhead needs no cutter.

The blade, rotor and gears turn on an axis tilted 15°, so the filament is cut at an angle and gets a pointed end that feeds back more easily.

> **Status: prototype.** The motion has been checked in CAD. The cut has not been validated on the bench yet.

![Section view](images/section.jpg)

[Watch the video (3 views, 64 s)](video/cutter-3-views.mp4)

## How it works

1. **Retract to the lane.** The whole filament leaves the toolhead and comes up through the rotor.
2. **Stop on the switch.** The tip clears the magnet in the combiner and the filament stops.
3. **The servo rotates.** The rotor opens and moves the PTFE tube aside.
4. **The filament goes out 20 mm,** past the blade level into free space.
5. **The servo rotates back and cuts.** The piece drops and the PTFE lines up with the combiner again.
6. **The filament goes back to its lane** with a clean, angled end.

| Cut view | Outside view |
|---|---|
| ![Cut view](images/cut.jpg) | ![Outside view](images/outside.jpg) |

### Good to know

- The filament is cut only after it has left the hotend. There is no long tube to purge, but you still need a decent tip so it leaves the hotend without clogging.
- In the model the switch sits about 12 mm above the blade, so a 20 mm feed cuts off about 8 mm.

## Main dimensions

| | |
|---|---|
| Inputs | 6 (5 tilted, 1 straight in the centre) |
| Cut angle | 15° |
| Rotor travel | 47.67° |
| Servo travel | 110° |
| Gear ratio | 26:60 |

## Parts

Printed, in `stl/` (exported in the assembly position: orient them before printing):

- `combiner.stl`
- `frame.stl` (wall plate, cutting guide, rotor fork and servo cradle)
- `rotor.stl`
- `servo_gear.stl`

Hardware:

- DS3218 servo (180°) with its round metal horn, 4 × M2x12
- X-Acto #11 blade, 1 × M2x5
- Omron D2F-L microswitch, 2 × M2 screws
- Magnet, 6 × 3 mm
- M3x30 screw as rotor pivot
- M3 screws and heat-set inserts for the frame, combiner and servo
- ECAS04 fittings for 4 mm PTFE

## 3D animation

Open `animation/index.html` in a browser (it needs internet for the three.js library). You can pause it, slow it down and rotate the model.

## Credits

This design started from an existing combiner with a filament cutter, "Combiner-8x-Sensor-FilamentCutter", and its switch layout comes from the "Hub-6" design. Authors, links and licences: **to be completed before publishing**.
