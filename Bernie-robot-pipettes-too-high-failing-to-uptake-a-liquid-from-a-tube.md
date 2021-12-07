1. Make sure the actual liquid level is the same or above the level provided in your `samplesheet.csv` file. Some liquid could evaporate over time.
2. Make sure the tube is properly measured
    1. Go to the `./bernielib` folder.
    2. Find the `.json` file for your specific tube. For example, if you are using 25 mL tubes, the file will be called `25ml.json`. Open the file with your text editor.
    3. In the `.json` file, find the parameter `depth_to_vol_dict`. The parameter value is the dictionary of tube volume (uL) versus distance to the liquid from the top rim (mm).
    4. Measure those values manually and compare them with the dictionary values. Use the calipers for more precise measurement.
    5. If measured values are different from the ones stored in your `.json` file, edit them with the newly measured values. Consider creating a new tube type instead.
    6. Do not modify the files in the `factory_default` folder, since they will be replaced at the next update.
3. If the values you just measured are the same as stored in the `.json` file, edit the immersion depth instead. To do that, find the parameter `extra_immersion_volume` in that same file and increase its value. For example, instead of `2500`, enter `3000` or so.
4. If you source your tubes from different manufacturers, the tubes may be somewhat different. In this case, create a separate tube type for each manufacturer. Please refer to the “Creating new tube” guide.