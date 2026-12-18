# Whirlpool W10681442 push-button carrier

Replacement for the right-hand push-button set ("silver") on Whirlpool / Hotpoint / Bauknecht front-loading washing machines. It carries two buttons:

- **Start/Pause**: the pointed button
- **Drain / cancel** (Löschen/Abpumpen): the rectangular button

Also sold as **481010731859**, **C00309727** and **C00517478**.

<img src="installed.jpg" alt="Printed carrier installed in the washing machine panel" width="320">

Modelled from a broken original with calipers and scans. It isn't a copy of the moulded part, but it fits and works the same way.

## Files

- `washer-button-carrier.3mf`: the Bambu Studio project I actually printed (Bambu Lab X2D, 0.4 mm nozzle, 0.16 mm High Quality, monotonic bottom surface, textured plate). Open it and print, or switch the printer profile.
- `washer-button-carrier.stl`: the same part as a plain mesh, for any slicer
- `washer-button-carrier.f3d`: Fusion 360 source. Key dimensions are user parameters (`post_len` prong length, `cap_depth` button height, `post_w` prong width, `cap_chamfer` front edge).

## Printing

- Material: PETG (ASA or ABS also work; the original is ABS)
- Layer height: 0.16 mm
- Orientation: button faces down on the plate
- Supports: **needed**. Auto tree supports (tree hybrid, 35° threshold), everywhere, not just from the plate.
- Support interface in a second material: PLA against the PETG part, 0 mm top gap, 2 interface layers each side, so it peels off cleanly. Needs a prime tower. With only one material, use a 0.16–0.2 mm top Z distance instead.
- Set **bottom surface pattern** to monotonic. The default concentric pattern can leave a visible gap in the button faces.

## Fit notes

- Button face to prong tip: 19.75 mm
- Button pitch: 21.80 mm
- If the buttons don't press the switches, try a slightly longer `post_len`. If they rub in the panel holes, shrink the caps a little.
