# Wiring and setup

The example uses Klipper with [Happy Hare](https://github.com/moggieuk/Happy-Hare) v3. Names and options can change between versions, so compare it with your own configuration first.

## Wiring

**Servo**

- Give the servo its own supply, such as a step-down converter from 24 V. On an earlier build, sharing the 5 V rail with the MMU board caused voltage drops and crashed the board.
- Choose a voltage and current that match your servo's datasheet, including its stall current.
- Connect the supply ground to the ground of the control board.
- Connect the signal wire to a free PWM-capable pin.

**Switch**

- Connect the D2F-L's common (COM) and normally open (NO) contacts to the endstop input. The circuit is then closed when filament is present.
- In Happy Hare, use it as the shared gate sensor (`mmu_gate`).

## Configuration

1. Copy [`config/mmu_combiner_cutter.cfg`](../config/mmu_combiner_cutter.cfg) to your printer and include it in `printer.cfg`.
2. Set the servo pin.
3. In `mmu_parameters.cfg`, set `gcode_unload_sequence: 1`.
4. Make sure no other file defines `_MMU_UNLOAD_SEQUENCE` with your own changes, because one would override the other.
5. Restart Klipper.

## Calibration

Do this **without the blade** first.

1. **Switch.** Run `QUERY_ENDSTOPS` with and without filament. `mmu_gate` should read `TRIGGERED` with filament and `open` without it.
2. **Closed angle.** Start with `SET_SERVO SERVO=combiner_servo ANGLE=0`. The rotor outlet must line up with the combiner.
3. **Open angle.** Increase the angle in small steps. The CAD model needs 110° of travel. If the rotor turns the wrong way, swap the direction by using a high closed angle and a lower open angle.
4. **Feed length.** The macro feeds 20 mm. The blade is about 12 mm below the switch, so about 8 mm is cut off. To remove more of the tip, feed more: 32 mm cuts off about 20 mm. Check that the longer piece has room to drop.
5. **Search distance.** `bowden_search_mm` must be longer than the path from the extruder to the combiner.

Then load filament up to the toolhead, but not into the extruder, and run `TEST_COMBINER_CUT`. Repeat with the blade fitted, keeping your hands clear.

## If something goes wrong

| Problem | Check |
|---|---|
| "Filament did not clear the combiner switch" | The magnet moves freely, the switch is wired correctly, and `bowden_search_mm` is long enough |
| Filament bends instead of being cut | The blade is sharp and flat on its seat, the servo reaches its closed angle, and its supply doesn't sag |
| Filament catches on the way back | The closed angle lines up and the cut end is clean |
| Filament jams before reaching the cutter | Tip forming, because this happens before the cut |
| The MMU board resets when the servo moves | The servo needs its own supply |
