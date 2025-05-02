Joystick support has been custom implemented so that it can be configured from VIA on the third layer, since it is not natively supported common keycodes have been used.

Joystick mode can be activated with the FN + G keys, this can be changed from VIA in the second layer.

This mode has 6 axes that can function as two joysticks + 2 or 4 triggers and 12 keys.

![Joystick keymap](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/keyboard-joystick.png?raw=true)

For the first two axes the keycodes of the keys W S A D have been used.

The axes 3 and 4 direction arrows ↑ ↓ ↓ ← →.

And axes 5 and 6 the keys I K J L.

For the buttons has been used from the F1 key to the F12 key.

The TO(0) key returns to the base layer disabling the joystick mode.

You can redistribute from VIA the mentioned keys to configure it as you like.

If you want to increase the number of buttons you must change the `JOYSTICK_BUTTON_COUNT` variable in the `config.h` file and add the keycodes to be used in the `mv_main.h` variable `JT_KEYCODES`, for example: `, KC_F13, KC_F14, KC_F15, KC_F16`, then assign those keycodes to the keys you want to use from VIA or in the keymap file.