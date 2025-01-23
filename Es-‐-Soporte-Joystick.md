# Soporte Joystick

El soporte para joystick ha sido implementado de forma personalizada para que pueda ser configurado desde VIA en la tercera capa, ya que este no tiene soporte de forma nativa se han utilizado keycodes de teclas comunes.

Se puede activar el modo joystick con las teclas FN + G, esto se puede cambiar desde VIA en la segunda capa.

Este modo cuenta con 6 ejes que pueden funcionar como dos joystick + 2 o 4 gatillos y 12 teclas.

![Joystick keymap](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/keyboard-joystick.png?raw=true)

Para los primero dos ejes se han usado los keycodes de las teclas W S A D.

Los ejes 3 y 4 flechas de dirección ↑ ↓ ← →.

Y los ejes 5 y 6 las teclas I K J L.

Para los botones se ha usado desde la tecla F1 a la tecla F12.

La tecla TO(0) vuelve a la capa base desactivando el modo joystick.

Puedes redistribuir desde VIA las teclas mensionadas para configurarlo a su gusto.

Si desea aumetar el número de botones debe cambiar la variable `JOYSTICK_BUTTON_COUNT` en el archivo `config.h` y añadir los keycodes que se utilizarán en el archivo `mv_main.h` variable `JT_KEYCODES`, por ejemplo: `, KC_F13, KC_F14, KC_F15, KC_F16`, después asigne esos keycodes a las teclas que desee usar desde VIA o en el archivo de keymap.
