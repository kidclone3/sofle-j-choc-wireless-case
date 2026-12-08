# Modified Sofle-J Choc wireless case

A printable split keyboard case based on PandaKB’s Sofle-J Choc design and fitted to Hieupham0012’s Wireless Sofle Choc switch plate.

![Revised Sofle-J Choc bottom cases with the upstream switch plates seated](preview.png)

Print the [left bottom case](models/Bottom%20Case%20Left.stl) and [right bottom case](models/Bottom%20Case%20Right.stl). Use Hieupham0012’s [`plate_remake_choc.stl`](https://github.com/Hieupham0012/File-case3D-Firmware-Keyboard/blob/ceb318a732c49afb16f3a62674ef6327f8dee9ac/case%20b%C3%A0n%20ph%C3%ADm/case%20in3d%20sofle/case%20wireless%20sofle%20choc%20%2Bplate/plate_remake_choc.stl) for the left half and mirror it on the X axis in your slicer for the right half.

Download [preview.html](preview.html) and open it locally for the interactive assembly view. The preview fetches the source plate from GitHub and accepts a local copy if the download is unavailable. Select **Bottom cases** to see the battery pockets.

## Geometry

- Each bottom measures about 144.8 × 113.1 × 13.9 mm. The case outline follows the plate with a nominal 0.65 mm border along the key-side edges and thumb corners. The controller bay extends beside the plate.
- The battery pocket measures 38 × 60 × 3.67 mm. Its floor is nominally 1.2 mm thick and locally 0.6 mm over a foot recess.
- Each case has five 1.7 mm blind pilots sized for M2 threads. In the digital assembly, M2 × 10 mm screws seat directly on the plate with about 2.0 mm of insertion into each boss and 0.67 mm of clearance to the pilot floor. Measure screw length under the head.

## Printing

Both bottom cases were verified as single watertight solids and test-sliced individually in PrusaSlicer 2.9.7. Print with the flat base on the bed and the battery pocket facing up. The test used a 220 × 220 mm bed, 0.4 mm nozzle, 0.20 mm layers, 0.45 mm extrusion width, three perimeters, 15% infill and supports off.

Physical assembly fit is unverified. Dry-fit both thumb switches with the upstream plate and PCB, then test one half with the intended screws, battery and cable before printing the pair.

## Attribution and license

The base design is the [PandaKB Sofle-J ZMK Wireless Keyboard Case](https://github.com/PandaKBLab/sofle-j-keyboard-case). This adaptation changes the mounts, battery pockets, and adjacent bottom-case geometry. The adapted models are distributed under [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/), following the base design’s license.

The Wireless case and plate used as geometry references come from [Hieupham0012’s File-case3D-Firmware-Keyboard collection](https://github.com/Hieupham0012/File-case3D-Firmware-Keyboard), in the folder `case bàn phím/case in3d sofle/case wireless sofle choc +plate`.
