When the QMK firmware is compiled, a .uf2 file is created, in this repository you can find the compiled files in the folder [QMK/compiled](https://github.com/ci-bus/Miguelio-Magnetic-Viking/tree/master/QMK/compiled).

To upload the file follow the steps below:

1. Disconnect the keyboard from the USB.
2. Join the pads close to the chip with tweezers, see image:

![Miguelio Magnetic Viking flash QMK uf2](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/flash-pads.png)

3. Connect the keyboard to the USB and wait a second.
4. Release the clamps to detach the pads.

This will bring up a flash drive, similar to plugging in a flash drive.

Copy the .uf2 file into it to load it into the keyboard, when finished it will automatically disconnect.

On operating systems such as mac you may get an alert saying that the device has been disconnected, you can ignore it.