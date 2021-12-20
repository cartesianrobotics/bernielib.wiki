The Bernie robot working area is logically separated into 4 "racks":
* Samples rack
* Reagents rack
* Tips rack
* Waste rack

# Samples rack
Has 2 columns (0 and 1) and 12 rows (rows 0-11). Designed to hold 1.5 mL "Eppendorf" tubes.

![Workspace - samples rack explained](https://github.com/cartesianrobotics/bernielib/blob/master/figures/workspace_samples_rack.png)

The leftmost column is next to the magnets. Here should be all non-purified samples.

The rightmost column is for the purified product and optionally for some reagents that the user wants to provide in Eppendorf tubes instead of the larger 5 or 25 mL tubes.

# Reagents rack
Has 5 positions (positions 0-4). In the settings, each position is technically represented as (column, row). However, the column is always "0" for the reagents rack. 

![Workspace - reagents rack explained](https://github.com/cartesianrobotics/bernielib/blob/master/figures/workspace_reagents_rack.png)

By default, the positions are assigned as follows:
0. (0,0) Eluent, 25 mL tube
1. (1,0) Liquid waste, 25 mL tube
2. (2,0) Ethanol 80% (or the other washing solution), 25 mL tube
3. (3,0) Empty, 25 mL tube
4. (4,0) Magnetic beads in a 5 mL tube