# Soporte MIDI

El soporte MIDI permite controlar programas de audio, video e instrumentos virtuales, las teclas están configuradas en la cuarta capa.

![MIDI Layout](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/keyboard-layout.jpg?raw=true)

El soporte MIDI puede ser desactivado en el archivo rules.mk cambiando `MIDI_ENABLE = yes` por `MIDI_ENABLE = no` y las teclas pueden ser personalizadas desde el código en el archivo `keymaps/default/keymap.c`

Se ha personalizado el funcionamiento de las teclas con notas musicales para enviar valores midi de 64 a 127 dependiendo de lo rápido que se pulse la tecla.
