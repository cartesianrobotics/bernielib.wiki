This will re-flush the Arduino firmware for Bernie SN3 and SN4.

Before you begin, please make sure you followed the [Software update instructions](https://github.com/cartesianrobotics/bernielib/wiki/Software-update-instructions-for-December-1st,-2021,-for-SN3) until the "Flush the Arduino firmware" step.


1. Make sure the Arduino IDE is installed. Start Arduino IDE.
2. Within the Arduino IDE, install the HX711 library. To do that: 
    1, go to “Tools -> Manage Libraries”, or “Sketch -> Include library -> Manage Libraries”. 
    2. In the “Filter your search…” field, type “HX711”.
    3. Locate the “HX711 by Rob Tillaart” entry. Select the latest version.
    4. Press “Install”, unless already installed.
    5. Close the Library manager window
3. From within the Arduino IDE interface, open the Arduino firmware from the Bernie repository. To do that, go “File -> Open”, then locate your Bernie folder; go to “firmware_arduino”; choose the “Bernie” file. 
    1. The Arduino IDE will prompt you to move it to the sketchbook; proceed.
4. Press the “Verify” button, to make sure that the code compiles and nothing is wrong.
![Verify the firmware code](https://github.com/cartesianrobotics/bernielib/blob/master/figures/Bernie_Arduino_Firmware_1.png)
5. Connect the Bernie robot to your computer’s USB port. Power may or may not be on.
6. Choose the board and the port
    1. From the menu, go to “Tools -> Board” and choose "Arduino UNO" or “Arduino/Genuino UNO”.
    2. Go to the “Tools -> Port”. There should be at least two ports. Select the first port.
    3. Go to the “Tools -> Serial Monitor”. Wait for a few seconds. The monitor should give a welcome message.
    ![Bernie Arduino firmware greeting message](https://github.com/cartesianrobotics/bernielib/blob/master/figures/Bernie_Arduino_Greeting_Message.png)
    4. Make sure the settings at the right lower corners are set to "No line ending" and "115200 baud". Otherwise, the serial monitor will return some random letters. Please close the serial monitor and open it again.
    5. If the welcome message did not appear, select the other port from the “Tools -> Port”; then repeat the previous step.
    6. If some random letters appear, please check again the settings at the right lower corners are set to "No line ending" and "115200 baud".
7. Once the port is selected, press the “Upload” button. Wait for the compilation and upload to complete.
![Upload the code to Arduino](https://github.com/cartesianrobotics/bernielib/blob/master/figures/Bernie_Arduino_Firmware_2.png)
8. Open the Serial Monitor again, to make sure the welcome message appears.
9. Continue with the “Software update” instructions.