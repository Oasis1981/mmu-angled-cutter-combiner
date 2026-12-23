# Bill of materials

The numbers in the tables match the exploded views below.

### Combiner and switch

![Exploded view of the combiner and switch](../images/exploded-combiner.png)

### Rotor and blade

![Exploded view of the rotor and blade](../images/exploded-rotor.png)

### Servo and gear

![Exploded view of the servo and gear](../images/exploded-servo.png)

## Printed parts

| # | Part | File | Qty | Size as printed (mm) | Solid volume |
|---|---|---|---|---|---|
| 1 | Combiner | `stl/combiner.stl` | 1 | 37.6 × 37.6 × 56.5 | 42.3 cm³ |
| 2 | Frame | `stl/frame.stl` | 1 | 94.5 × 78.8 × 75.7 | 45.4 cm³ |
| 3 | Rotor | `stl/rotor.stl` | 1 | 41.0 × 48.1 × 14.8 | 10.4 cm³ |
| 4 | Servo gear, 26 teeth | `stl/servo_gear.stl` | 1 | 28.0 × 28.0 × 7.2 | 3.2 cm³ |

## Hardware

| # | Part | Qty | Used for |
|---|---|---|---|
| 5 | DS3225 servo, 25 kg·cm, 180° version ([manufacturer datasheet, PDF](https://www.dsservo.com/d_file/DS3225%20datasheet.pdf)); [the one used here](https://it.aliexpress.com/item/1005006896206485.html), option **DS3225-180** | 1 | Drives the rotor |
| 6 | Round metal servo horn, Ø20.65 mm, 2.13 mm thick | 1 | Carries the servo gear |
| 7 | X-Acto #11 blade | 1 | Cutting |
| 8 | M2×5 screw | 1 | Blade |
| 9 | Omron D2F-L microswitch (with lever) | 1 | Filament detection |
| 10 | Disc magnet, 6 × 3 mm | 1 | Moved by the filament, presses the switch |
| 11 | M3×30 screw | 1 | Rotor pivot |
| 12 | M3 washer, 0.5 mm, max. Ø6 mm | 4 | 2 beside the rotor, 1 under the screw head, 1 under the nut |
| 13 | M3 lock nut | 1 | Rotor pivot |
| 14 | M3×10 screw | 4 | Servo |
| 15 | M3 washer, 0.5 mm, max. Ø6 mm | 4 | Servo |
| 16 | M3 heat-set insert (threaded brass insert), for a Ø4.6 mm hole | 6 | 4 for the servo, 2 for the combiner |
| 17 | M3×12 screw | 2 | Joins combiner and frame |
| 18 | M2×12 screw | 4 | Servo gear to horn |
| 19 | M2 washer | 4 | Servo gear to horn |
| 20 | M2 nut | 4 | Servo gear to horn |

Not shown in the exploded views:

| Part | Qty | Used for |
|---|---|---|
| M2 self-tapping screw, length to suit the switch | 2 | Switch (Ø1.9 mm holes) |
| ECAS04 push-fit fitting | 7 | 6 inputs and 1 on the rotor (Ø8.35 mm bores) |
| EMU [PSF sensor](<https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor>) (optional) | 1 | Sync feedback; goes after the cutter |
| PTFE tube, 4 mm outside diameter | as needed | Lanes and toolhead |
| Screw for a Ø4.5 mm hole, head up to Ø8.5 mm | 4 | Wall plate; choose the type and any plug for your surface |
| Servo power supply | 1 | See [Wiring and setup](SETUP.md) |

A list for spreadsheets is in [`bom.csv`](bom.csv).

> **Check before ordering:** the insert pockets are about 5 mm deep, so measure your inserts first. The 20 kg·cm [DS3218](https://www.dsservo.com/d_file/DS3218%20datasheet.pdf) has the same dimensions, so it should also fit, but with less torque. Servos sold under these names can differ between makers: the frame needs mounting holes on a pattern of about 50 × 10 mm.
