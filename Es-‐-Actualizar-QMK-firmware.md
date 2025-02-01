Cuando se compila el firmware QMK se crea un archivo .uf2, en este mismo repositorio puedes encontrar los archivos compilados en la carpeta [QMK/compiled](https://github.com/ci-bus/Miguelio-Magnetic-Viking/tree/master/QMK/compiled).

Para cargar el archivo sigue los siguientes pasos:

1. Desconecta el teclado del USB.
2. Une los pads cercanos al chip con unas pinzas, vea la imagen:

![Miguelio Magnetic Viking flash QMK uf2](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/flash-pads.png)

3. Conecta el teclado al USB y espera un segundo.
4. Suelta las pinzas para desunir los pads.

Esto hará que aparezca una unidad de memoria flash, similar a conectar un pendrive.

Copia el archivo .uf2 en ella para cargarlo en el teclado, al terminar se desconectará automáticamente.

En sistemas operativos como mac puede salir una alerta diciendo que el dispositivo se desconectó, se puede ignorar.