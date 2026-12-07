# Modified Sofle-J Choc wireless case

A printable split keyboard case based on PandaKB’s Sofle-J Choc plate 2 and bottom cases. This variant uses the Wireless Sofle Choc mounting pattern and a mirrored battery pocket in each half.

![Preview of the modified case and switch plates](preview.png)

For a full keyboard, print the [left capless plate](models/Switch%20Plate%20Left%20Capless.stl), [right capless plate](models/Switch%20Plate%20Right%20Capless.stl), and both [bottom cases](models/). The capless plates are 2.2 mm thick and follow the Wireless controller-bay recess, including its 15.61 × 12.89 mm rectangular opening. The outer seating edge fits the Sofle-J case. GitHub can preview each STL individually. For an interactive assembly view, download [preview.html](preview.html) and open it locally. Select **Bottom cases** to see the battery pockets.

## Geometry

- Each switch plate has four round mounting holes around 2.5 mm in diameter and one elongated opening around 2.5 × 3.9 mm.
- Each bottom has five blind screw holes and five shallow floor recesses copied from the Wireless case.
- The battery pocket measures 38 × 60 × 3.67 mm. Its position and orientation follow the Wireless mounting pattern. The adjacent case wall was reshaped for clearance.
- Each bottom measures about 143.5 × 118.4 × 17.3 mm. The battery-pocket floor is nominally 1.2 mm thick and locally 0.6 mm over a foot recess.

### Bottom cases for the upstream plate

The [upstream-plate bottom cases](models/upstream-plate/) use Hieupham0012’s `plate_remake_choc.stl`. Use the source plate for the left half and mirror it on the X axis for the right half. The case outline follows the plate with a nominal 0.65 mm border along the key-side edges and thumb corners. The controller bay extends beside the plate.

Each case has five 1.7 mm blind pilots sized for M2 threads. The digital assembly uses M2 × 10 mm screws measured under the head, with the heads seating directly on the plate. This gives about 2.0 mm of insertion into each boss and 0.67 mm of clearance to the pilot floor. Both cases sliced individually with supports off. Verify the physical screw fit and PCB layout before printing the pair. Two thumb-switch centers on the upstream plate differ from the capless plate by 1.42 mm and 3.94 mm.

## Printing

The four models were verified as single watertight solids and test-sliced individually in PrusaSlicer 2.9.7 on a 220 × 220 mm bed. The test used a 0.4 mm nozzle, 0.20 mm layers, 0.45 mm extrusion width, three perimeters and 15% infill.

| Parts | Tested setup |
| --- | --- |
| Bottom cases | Flat base on the bed, battery pocket facing up. Both sliced without a stability warning with supports off. |
| Capless switch plates | Flat in the supplied orientation. Both sliced in 11 layers with supports off and no stability warning. |

Physical print and assembly fit are unverified. Test one half with the intended PCB, switches, screws, battery, and cable before printing the pair.

## Attribution and license

The base design is the [PandaKB Sofle-J ZMK Wireless Keyboard Case](https://github.com/PandaKBLab/sofle-j-keyboard-case). This adaptation changes the mounts, battery pockets, and adjacent bottom-case geometry. The adapted models are distributed under [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/), following the base design’s license.

The Wireless case and plate used as geometry references come from [Hieupham0012’s File-case3D-Firmware-Keyboard collection](https://github.com/Hieupham0012/File-case3D-Firmware-Keyboard), in the folder `case bàn phím/case in3d sofle/case wireless sofle choc +plate`.
