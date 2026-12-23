# Wiring and setup

## Requirements

- A working MMU with **[Happy Hare](https://github.com/moggieuk/Happy-Hare) v3** on Klipper or Kalico. The macro relies on Happy Hare commands and does not work without it.
- Tested with Happy Hare v3.4.2. Later major versions, such as v4, may use different names and settings.
- A free servo output and a free endstop input.

## Wiring

**Servo**

- Give the servo its own supply, such as a step-down converter from 24 V. On an earlier build, sharing the 5 V rail with the MMU board caused voltage drops and crashed the board.
- The DS3225 is rated for 4.8–6.8 V and draws up to 2.3 A when stalled, so use a supply that can deliver at least 3 A. If you use another servo, check its datasheet.
- Connect the supply ground to the ground of the control board.
- Connect the signal wire to a free PWM-capable pin.

**Switch**

- Connect the D2F-L's common (COM) and normally open (NO) contacts to the endstop input. The circuit is then closed when filament is present.
- In Happy Hare this switch is the shared gate sensor, called `mmu_gate`. Its pin goes in `gate_switch_pin` (see below).

## Configuration

All paths are relative to your Klipper configuration folder.

**1. Copy the macro**

Copy [`config/mmu_combiner_cutter.cfg`](../config/mmu_combiner_cutter.cfg) to `mmu/mmu_combiner_cutter.cfg`, and replace `CHANGE_ME` with your servo pin.

**2. Include it in `printer.cfg`**

Put it **after** the Happy Hare files, so that this version of `_MMU_UNLOAD_SEQUENCE` replaces the default one:

```ini
[include mmu/base/*.cfg]
[include mmu/mmu_combiner_cutter.cfg]
```

**3. Set the combiner switch in `mmu/base/mmu_hardware.cfg`**

```ini
gate_switch_pin: ^PG14      # example: use your own pin
```

**4. Tell Happy Hare to use the macro, in `mmu/base/mmu_parameters.cfg`**

```ini
gcode_unload_sequence: 1    # 0 = Happy Hare ignores the macro
```

Leave `gcode_load_sequence: 0`, because loading is unchanged.

**5. Restart Klipper**

From now on, Happy Hare runs the cut on every normal unload and tool change.

> On the author's printer, each lane also has its own sensor and parks on it (`gate_homing_endstop: mmu_gear`), while `mmu_gate` is only used to stop the filament at the cutter. If your lanes have no sensors of their own, check how your MMU parks the filament before using the macro.

## Calibration

Do this **without the blade** first.

1. **Switch.** Run `QUERY_ENDSTOPS` with and without filament. `mmu_gate` should read `TRIGGERED` with filament and `open` without it.
2. **Closed angle.** Start with `SET_SERVO SERVO=combiner_servo ANGLE=0`. The rotor outlet must line up with the combiner.
3. **Open angle.** Increase the angle in small steps. The macro starts at 100°, the value used on the author's printer; the CAD model shows 110°. If the rotor turns the wrong way, swap the direction by using a high closed angle and a lower open angle.
4. **Feed length.** The macro feeds 30 mm. The blade is about 12 mm below the switch, so about 18 mm is cut off. Feed less to waste less, or more to remove a longer tip.
5. **Search distance.** `bowden_search_mm` must be longer than the path from the extruder to the combiner.

Then load filament up to the toolhead, but not into the extruder, and run `TEST_RETRACT_COMBINER`. Repeat with the blade fitted, keeping your hands clear.

## If something goes wrong

| Problem | Check |
|---|---|
| Filament unloads but nothing is cut | `gcode_unload_sequence` is 1, and the macro file is included after the Happy Hare files |
| "Filament did not reach the combiner" | The magnet moves freely, the switch is wired correctly, and `bowden_search_mm` is long enough |
| Filament bends instead of being cut | The blade is sharp and flat on its seat, the servo reaches its closed angle, and its supply doesn't sag |
| Filament catches on the way back | The closed angle lines up and the cut end is clean |
| Filament jams before reaching the cutter | Tip forming, because this happens before the cut |
| The MMU board resets when the servo moves | The servo needs its own supply |
