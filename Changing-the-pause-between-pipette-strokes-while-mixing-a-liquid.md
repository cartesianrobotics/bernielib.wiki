The mixing instructions are provided in a separate excel file for each tube type. The files are named `mixing_pattern_SampleType.xls`; for example, `mixing_pattern_eppendorf.xls`.

You can edit the file to modify the mixing pattern. 

There is a copy of the mixing patterns file in the `factory_default` folder; in case you want to revert your settings, just replace the modified file with the copy from the `factory_default`.

The delay between strokes is specified in the “delay” column of the mixing pattern file. Replace all the values with the desired ones.

Each row represents a pipette stroke up or down. If you want to modify only some strokes, change the delays only for those rows.

When creating a new tube type, you should create a new mixing pattern file for that tube type. For example, you are creating a new tube type called "50mL_Fisher". If you want the Bernie robot to be able to mix the liquids in this tube type, create a file `mixing_pattern_50mL_Fisher.xls`.