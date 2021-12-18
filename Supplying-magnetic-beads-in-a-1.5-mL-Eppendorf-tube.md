By default, you should provide the magnetic beads in a 5 mL tube, [positioned near the discard tray to the left](https://github.com/cartesianrobotics/bernielib/wiki/The-Working-area-explained).
However, you can set the robot to take magnetic beads from any position.

This example will set the Bernie robot to uptake beads from the 1.5 mL Eppendorf tube, placed in the furthest position in the purification results rube array.

If you have very few beads (< 500 mL), it is better to provide them from the Eppendorf tube rather than 5 mL. Too little liquid volume in a too big tube will turn the Bernie into a "low-liquid" mode, where it will change its behavior to prevent crashing into the bottom and uptaking bubbles from the top. 

How to setup samplesheet to provide a new tube:
1. Place an Eppendorf tube with the beads into a furthermost position of the rightmost row (column 0, position 11).
2. Note the exact actual volume of the beads. 
3. Open your samplesheet.csv file
4. Set the `Beads initial volume` to the volume of the beads from step 2. If in doubt, specify slightly less (50-100 uL less). 
5. Set the `Beads tube type` to `eppendorf`.
6. Make sure the `Beads tube column` is 0.
7. Set the `Beads tube well` to 11. This number is the position of the tube in the "result" array. The closest to you is "0", the furthest is "11".

You can switch back to taking beads from a 5 mL tube by copying the samplesheet settings from the `factory_default` folder.

See also:
* [The Working area explained](https://github.com/cartesianrobotics/bernielib/wiki/The-Working-area-explained)