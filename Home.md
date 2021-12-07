# Bernie Bot, the DNA purification robot

A fully automated, open source robot for DNA purification. It uses SPRI beads, also known as magnetic beads.

Check the [Manuals](https://github.com/cartesianrobotics/bernielib/wiki/Manuals).

## What exactly does it do?

It can run two protocols for purifying DNA. 

First is the removal of small DNA (primers, short strands), small molecules or proteins from the sample. 

The second removes small DNA as well as large DNA fractions.

## How does it work?

It adds magnetic beads to the sample. The desired DNA absorbs to the beads, while undesired impurities stay in solution. Then, robot moves magnets to the samples. Beads with DNA get trapped near the wall of the tube. The pipette removes the liquid with impurities, washes beads with ethanol and adds the eluent. The eluent dissolves the DNA, removing it from the beads. Then the beads are again pulled to the walls, and the solution with clean DNA is moved to a fresh tube.

In the case when a large sized DNA needs to be removed, purification is performed in two stages. First, large DNA get absorbed to the beads. The liquid is transferred to a new tube, where the small fraction is removed in the same way as in the previous paragraph.

## How to use the robot?

1. Make sure the robot has tip box with enough tips and the trash box is empty
2. Place the reagents: beads, 80% ethanol, water or another eluent.
3. Place the samples to purify and empty tubes
4. Using the supplied software tool, specify parameters of purification (sample volume, desired DNA size or amount of beads to add, etc.)
5. With the software tool, start the protocol

Robot will test the provided parameters for errors. Then, if necessary, it will calibrate the pipette tip rack, to make sure it properly picks up the tips. After that, it will perform the purification.

Depending on the number of samples and the protocol, the purification will take 20-45 minutes.

Robot will remember the amounts of reagents in the tubes, as well as which tips were used. You can perform next purification without the need to specify amounts of reagents (assuming you do not use them for some other purposes).

## What are the specifications?

1. Width: 54 cm (1 ft 9 in) 
2. Height: 53 cm (1 ft 8 1/2 in)
3. Depth: 57 cm (1 ft 10 in)
4. Number of purified samples: 12 samples when removing small DNA, 6 samples when removing both small and large DNA.
5. Pipette volume: 250 uL (0.25 mL)
6. Pipette standard: 250 uL LTE ("green" Rainin pipettes)
7. Sample tubes: 1.5 mL "Eppendorf" tubes
8. Reagent tubes: 50 mL or 5 mL tubes
9. Electronics: Arduino-based
10. Firmware: Marlin-based, modified
11. Software: Python 3.x

# Detailed description

Hardware:
* Frame
* X-axis
* Y-axis
* Z-axis
* Working area
* Magnetic rack
* Pipette
* Z pressure sensing

Electronics:
* Motors and accessories
* Controller electronics
* Power supply

Software:
* Firmware
* Python library
* Command line tool
* Experiment spreadsheet
* Graphic user interface

Extra:
* CAD models
* Bill of materials
* Troubleshooting

# Assembling instructions

- Will be added later, with the DIY kit release.

