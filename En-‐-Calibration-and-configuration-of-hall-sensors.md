Sensors are configurable from VIA

![VIA Miguelio Magnetic Viking hall sensor](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/via.png)

# IMPORTANT Calibration
It is important to calibrate the sensors to adapt them to the switches, the first time the PCB is connected via USB this functionality is active, follow the steps below to complete the calibration:
1. Connect the keyboard without pressing any key.
2. Enter [VIA](https://usevia.app/) and authorize the device.
3. Check if `CALIBRATE` is active, if not, activate it.
4. Press all keys all the way down to detect the magnetic forces.
5. Deactivate `CALIBRATE` to finish.

Note: If the threshold is at 50% but the keys are pressed past the halfway point, select an appropriate response curve for the switches.

### THRESHOLD
Allows you to set at which point the keys are pressed.

### FAST TRIGGER
With this option from the threshold point the key is released quickly when the key is lifted slightly.

### RESPONSE CURVE
Allows you to set a response curve, this may be necessary with switches with weak magnets so that the sensor response is linear and corresponds to the keystroke.

### CALIBRATE
Activates the calibration mode.

Additional from the LAYOUT menu you can reset all keycodes, after resetting the keycodes disconnect the keyboard from the USB and reconnect it.