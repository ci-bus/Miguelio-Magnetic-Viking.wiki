MIDI support allows you to control audio programs, video and virtual instruments, the keys are configured in the fourth layer.

![MIDI Layout](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/keyboard-layout.jpg?raw=true)

MIDI support can be disabled in the rules.mk file by changing `MIDI_ENABLE = yes` to `MIDI_ENABLE = no` and the keys can be customized from the code in the `keymaps/default/keymap.c` file.

The operation of the keys with musical notes has been customized to send midi values from 64 to 127 depending on how fast they are pressed.