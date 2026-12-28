# iPod 5G-7G Clickwheels and Center Buttons

3D printable replacement clickwheels and center buttons for the iPod Classic (5th, 6th and 7th Gen). Print your own custom parts at home instead of sourcing expensive and often low quality aftermarket ones.

## Compatibility

- Supported models: iPod 5th Gen (Video), 5.5 Gen, 6th Gen and 7th Gen (Classic).
- Fully interchangeable with original Apple parts. You can pair a printed clickwheel with an OEM center button, or a printed center button with an OEM clickwheel, inside original faceplates.

## Files

Separate files are included for the 5th Gen and 7th Gen front plates.

| Part | 5th Gen Video | 7th Gen Classic |
|---|---|---|
| Clickwheel, labelled | `5G_Clickwheel_Label.stl` | `7G_Clickwheel_Label.stl` |
| Clickwheel, no label | `5G_Clickwheel.stl` | `7G_Clickwheel.stl` |
| Center button, flat | `5G_Center_Button_Flat.stl` | `7G_Center_Button_Flat.stl` |
| Center button, concave | `5G_Center_Button_Concave.stl` | `7G_Center_Button_Concave.stl` |

A STEP file is included: `iPod_Clickwheels_Center_Buttons.step`

## Print settings (OrcaSlicer / Klipper)

These parts match original factory tolerances, so printer calibration is critical, especially X/Y dimensional accuracy and flow rate. A poorly calibrated printer will produce parts that bind or feel sticky.

| Setting | Value |
|---|---|
| Layer height | 0.10 mm |
| Line width (0.4 mm nozzle) | 0.40 mm outer wall, 0.42 mm inner wall and infill |
| Wall loops | 3 |
| Infill | 100% (monotonic or rectilinear) |
| Elephant foot compensation | 0.15 to 0.20 mm (stops a flared edge binding in the faceplate) |
| Supports | None |
| Clickwheel orientation | Front face down |
| Center button orientation | Backside down |

## Translucent / clear PETG

For a clear look with a continuous light refracting spiral effect, I used:

| Setting | Value |
|---|---|
| Infill pattern | 100% Archimedean chords |
| Top and bottom surface pattern | Archimedean chords |
| Wall loops | 1 |
| Nozzle temperature | 255°C |
| Layer height | 0.10 mm |
| Flow ratio | 1.01 to 1.02 |
| Print speed | 20 to 30 mm/s on all surfaces |
| Part cooling fan | 0% |
| Orientation | Same as above |

## Installation

Separating the original plastic face from the sensor pad takes some patience to avoid damaging the internals.

1. Heat the original clickwheel slightly to soften the factory adhesive.
2. Apply a few drops of isopropyl alcohol around the edges to further weaken the glue.
3. Carefully use a thin blade (like a razor) to split the plastic wheel from the sensor pad. Be very careful not to cut into the FPC (flexible printed circuit).
4. Once separated and cleaned, align your new clickwheel onto the pad. I use B6000 glue for a strong, permanent hold, but thin double sided 3M tape also works.
