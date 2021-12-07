The default settings are stored in the `factory_default` folder. Do not modify those settings, all the modifications will be discarded at the next Bernie library update.

All Bernie scripts and the library are using the settings from the `Bernielib `root folder. They are not changed during updates, so the robot settings can be preserved.

All the `.json` and `.csv` files from the `Bernielib` root folder can be safely deleted. 

When a script is run and requires a setting, it will first look at the `Bernielib` root folder. If not found, it will look in the `factory_default` folder. It will then copy the required setting into the root folder.

The `purify.py` settings are stored in the `samplesheet.csv` file. Those are protocol-specific settings.

The robot-specific settings are stored in the `robot.json` file. 

The workspace-specific settings for the robot are stored in the files `reagents.json`, `samples.json`, `waste.json`, `tips.json`. For example, the approximate X,Y center of the racks and workspace is stored there and can be modified.

The sample-specific settings are in the `.json` files with the corresponding name, such as `eppendorf.json` or `25ml.json`. Use the same name in the `samplesheet.csv` file to specify the tube. You can create your own tube by copying the file, renaming it, and modifying the necessary settings.

Some settings are still hardcoded in the library code or the scripts. If you need to modify them, either locate them in the code or contact Sergii s.pochekailov@gmail.com