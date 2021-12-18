The liquid transfer is done using the `transferLiquid` function. It pipettes liquid of a certain `volume` from the `source` tube to the `destination` tube.

Here is the logic of the transferring liquid explained.

# Is the required volume bigger than the pipette capacity?

At first, the function will check whether it can transfer all the liquid at once.
The Bernie's pipette can only fit 200 uL of liquid at a time. If a larger volume transfer is requested, the function will automatically split the action into two or more. For example, if you need to pipette 500 uL, then the robot will do three pipettings: 200 uL, 200 uL and 100 uL. 

# Do you need to make sure no liquid remains in the tube?

Next, it checks whether you want to transfer all the liquid from the tube, or to "dry the tube".
If you want to, you need to specify the volume larger than the actual volume in the tube and specify the parameter `dry_tube=True`.

# Does the robot needs to know the Z coordinate of the bottom of the tube?

In some cases, the robot needs to pipette a little liquid from a full tube, for example, when pipetting eluent or ethanol into the sample tube. Sometimes the robot will not be able to physically reach the bottom of the tube without immersing the entire pipette tip into the liquid and therefore contaminating it.

On the contrary, sometimes the robot has to know the exact Z coordinate of the bottom of the tube. That is required when the robot has to make sure the entire liquid is removed from the tube without anything left ("dry the tube"). It is also required during mixing procedures.

In the case there is a little liquid left in the tube, the robot will insert the tip all the way in, leaving just a small gap between the bottom of the tube and the pipette tip. This gap is calculated based on the bottom coordinate. 

# Does the robot know the exact Z coordinate of the bottom of the tube?

The robot checks whether it has interacted with this particular tube before. If not, it will first attempt to touch the bottom with the pipette tip, to know its exact Z coordinate. The Z coordinate is needed in future calculations. 

The user may choose not to perform the calibration by setting the parameter 'ignore_calibration=True'.

# Is there enough liquid for the normal pipetting?

Normally, the robot calculates the liquid level Z coordinate and inserts the tip slightly below this level. This can not be done, however, if the liquid level is too low. If the robot simply inserts below the liquid level, it may crash the tip into the tube's bottom. Therefore, at a certain threshold, you need to calculate the tip insertion coordinate from the bottom, rather than from the liquid level. Likewise, to make sure the robot takes all the liquid, it will try to wiggle from the side to side.

It is NOT recommended to provide the level of the reagent that would trigger the "low-liquid" procedure. If you have to use low volume, it is better to make the robot uptake the reagent from the smaller tube. See [the example on how to supply magnetic beads in the eppendorf tube](Supplying magnetic beads in a 1.5 mL Eppendorf tube) for the detailed instructions.

# Do you need to blow the extra volume?

When dispensing the liquid, you may have a drop hanging on the pipette tip. You can blow out some extra air to get rid of it. 

# Do you need to touch the tube wall?

You may also get rid of the liquid drop by touching a wall of the tube. By default, the `transferLiquid` function will touch the wall. If you don't want, to touch the wall, provide `touch_wall=False`.