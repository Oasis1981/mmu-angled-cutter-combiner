# Assembly

> **Careful: the blade is very sharp, and the servo is strong enough to injure you.** Fit the blade last, and disconnect the servo power whenever your fingers are near the rotor.

This order was worked out from the CAD model, so adapt it if another order suits you better. Numbers in brackets refer to the [bill of materials](BOM.md).

## 1. Prepare the printed parts

1. Press the four brass servo inserts [16] into the frame [2] from below.
2. Press the two remaining inserts [16] into the back of the combiner [1].
3. Fit the ECAS fittings into the six inputs and the rotor outlet.

## 2. Fit the rotor

![Exploded view](../images/exploded-rotor.png)

1. Slide the rotor [3] into the open side of the fork, along its tilted plane. Keep it slightly low, then lift it about 0.4 mm to line up the pivot hole.
2. Place one washer [12] above the rotor and one below it, between the rotor and the fork.
3. Insert the M3×30 screw [11] from above, with a washer under its head.
4. Add the last washer and the lock nut [13] from below. Tighten only until the play is gone: **the rotor must still turn freely.**

## 3. Fit the switch, magnet and combiner

![Exploded view](../images/exploded-combiner.png)

1. Fix the switch [9] to the combiner with two M2 self-tapping screws.
2. Put the magnet [10] in its slot. A small shelf on the frame holds it in once the parts are joined, so support it until then.
3. Place the combiner on the frame, with its tongue in the slot between the two screw holes.
4. Fix it from the back of the plate with two M3×12 screws [17].
5. Push filament through an input. The switch should click when the filament passes and release when you pull it out.

## 4. Mount the frame

Fix the plate to the wall or panel now, before fitting the servo. The combiner screws are on the back and can't be reached afterwards.

## 5. Fit the servo and gear

![Exploded view](../images/exploded-servo.png)

1. Insert the servo [5] from below, along its tilted axis.
2. Fix it from below with four M3×10 screws [14] and washers [15].
3. Join the gear [4] to the horn [6] with the M2×12 screws [18], washers [19] and nuts [20]. Leave them slightly loose.
4. **Before fitting the horn,** power the servo and move it to its closed angle (see [Wiring and setup](SETUP.md)). Then disconnect the power.
5. Turn the rotor to its closed position, with its outlet in line with the combiner. Fit the horn on the servo shaft, with the gears meshed.
6. Tighten the horn's centre screw and the M2 screws. The slotted holes allow a small adjustment.

## 6. Connect the PTFE tubes and the PSF sensor

```text
MMU lanes → combiner + switch → cutter → PSF sensor → extruder and hotend
```

1. Connect the lanes to the six inputs of the combiner.
2. Connect a PTFE tube to the rotor outlet.
3. If you use EMU's [PSF sensor](<https://github.com/DW-Tas/EMU/tree/main/STL/Tension-compression-sensor>), fit it on this tube, **after the cutter** and before the toolhead. Do not put it between the lanes and the combiner.
4. Leave enough slack in the tube, and don't clamp the tube or the sensor close to the rotor. The outlet moves with the rotor at every cut.

## 7. Test, then fit the blade

1. Without the blade, move the servo slowly between closed and open. Nothing should rub or stall.
2. Check that filament passes straight through when closed, and has at least 30 mm of free space below when open.
3. Disconnect the servo power. Fit the blade [7] flat on its seat with the M2×5 screw [8].
4. Turn the rotor through its travel again. The blade must not touch the guide.
