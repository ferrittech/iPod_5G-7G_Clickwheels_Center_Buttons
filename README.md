# iPod 5G–7G Clickwheels and Center Buttons

3D-printable replacement plastic clickwheel covers and center buttons for the iPod Video and Classic (5th–7th Gen).

Designed to reuse the original Apple clickwheel's capacitive sensor pad FPC. Transfer the original sensor assembly to your newly printed Clickwheel to create custom replacement parts at home without relying on often low-quality aftermarket alternatives.

- Fits iPod 5th/5.5th Gen (Video) and 6th/6.5th/7th Gen (Classic).
- Fully interchangeable with original Apple parts, so you can mix printed and OEM clickwheels and buttons.
- Works with original and aftermarket faceplates.

## Files

| Part | 5th Gen (Video) | 7th Gen (Classic) |
|---|---|---|
| Clickwheel, labelled | `5G_Clickwheel_Label.stl` | `7G_Clickwheel_Label.stl` |
| Clickwheel, blank | `5G_Clickwheel.stl` | `7G_Clickwheel.stl` |
| Center button, flat | `5G_Center_Button_Flat.stl` | `7G_Center_Button_Flat.stl` |
| Center button, concave | `5G_Center_Button_Concave.stl` | `7G_Center_Button_Concave.stl` |

Use the included STEP file if you need to modify the designs to suit your needs: `iPod_Clickwheels_Center_Buttons.step`.

## Printing

These parts are modelled to factory tolerances, so printer calibration matters, especially X/Y dimensional accuracy. A poorly calibrated printer can produce parts that bind or feel sticky. Minor fitment issues can usually be corrected by sanding or scraping the edges.

These settings work well on my setup (OrcaSlicer / Klipper) and can be used as a starting point.

| Setting | Value |
|---|---|
| Layer height | 0.10 mm |
| Line width (0.4 mm nozzle) | 0.40 mm outer wall, 0.42 mm inner wall and infill |
| Wall loops | 3 |
| Infill | 100% (monotonic or rectilinear) |
| Elephant foot compensation | 0.20 mm |
| Supports | None |
| Clickwheel orientation | Front face down |
| Center button orientation | Back face down |

### Clear PETG

For a translucent finish with a light-refracting spiral effect:

| Setting | Value |
|---|---|
| Infill pattern | 100% Archimedean chords |
| Top and bottom surface pattern | Archimedean chords |
| Wall loops | 1 |
| Nozzle temperature | 255°C |
| Flow ratio | 1.02 |
| Print speed | 20 to 30 mm/s on all surfaces |
| Part cooling fan | 0% |

## Installation

Take your time during this process. The original capacitive sensor pad is delicate and can be easily damaged.

The factory adhesive between the sensor pad and plastic clickwheel cover needs to be softened before removal. Heating the original clickwheel on a print bed set to approximately 90°C for a few minutes works well. Once heated, apply a few drops of isopropyl alcohol (IPA) around the edges to further loosen the adhesive.

Using a thin blade, such as a razor, carefully separate the plastic clickwheel cover from the capacitive sensor pad. Take extra care not to cut or damage the FPC sensor pad.

Once separated, clean away any remaining adhesive with IPA. Transfer the original sensor assembly to the new printed clickwheel using B-6000 adhesive or thin double-sided 3M tape.

Double-sided tape can leave small air bubbles between the layers. These won't affect functionality, but may be visible through translucent prints.
