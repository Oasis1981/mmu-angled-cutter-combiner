# Printing

The STL files are in millimetres and already in print orientation.

| Part | Orientation | Why |
|---|---|---|
| Combiner | Base on the bed, inputs up | Keeps the filament channels upright |
| Frame | Wall plate on the bed | Large, flat first layer |
| Rotor | Blade face on the bed | Gives the blade a flat seat |
| Servo gear | Flat face on the bed | Prints without tilting |

## Suggested starting settings

These are general suggestions, not tested values for this design.

| | |
|---|---|
| Material | ASA or ABS in a heated chamber, PETG elsewhere |
| Nozzle | 0.4 mm |
| Layer height | 0.2 mm; 0.12–0.16 mm for the rotor and gear |
| Walls | 4 or more |
| Infill | 40 % or more |

## Check in the slicer

- **Frame supports.** The arms, pivot fork and servo cradle stand out from the plate. Preview them and add supports where needed.
- **Keep supports out of the filament path,** the magnet slot and the screw holes.
- **Elephant's foot.** Use compensation for the rotor and gear, because the first layer includes the teeth.

## Check after printing

- 1.75 mm filament slides freely through all six inputs. Ream the channels if needed.
- The magnet moves freely in its slot. It must not stick.
- The gears mesh and turn without tight spots.
- The ECAS fittings snap into place.
