This will update the Bernie robot software. Valid only for SN3 and SN4.

1. Backup of your previous Bernie installation, to save your parameters, protocols, or modifications.
2. Manually delete the previous Bernie installation. Make sure the backup is saved.
3. Using Git, pull or clone the Bernie GitHub repository.
4. [Flush the Arduino firmware](https://github.com/cartesianrobotics/bernielib/wiki/Arduino-firmware-flush) (see the separate instructions).
5. Remove all the tubes from the working area. Keep the tip rack (with or without the tips)
6. Perform the calibration routine. Run “python calibrate.py”
7. If calibration was successful, the robot is ready to work.