Los sensores son configurables desde VIA

![VIA Miguelio Magnetic Viking hall sensor](https://github.com/ci-bus/Miguelio-Magnetic-Viking/blob/master/documentation/via.png)

# IMPORTANTE Calibrado
Es importante calibrar los sensores para que se adapten a los switches, la primera vez que se conecta la PCB por USB esta funcionalidad está activa, sigue los siguientes pasos para completar el calibrado:
1. Conecta el teclado sin pulsar ninguna tecla.
2. Entra en [VIA](https://usevia.app/) y autoriza el dispositivo.
3. Revisa si `CALIBRATE` está activo, sino, actívalo.
4. Pulsa todas las teclas hasta el fondo para detectar las fuerzas magnéticas.
5. Desactiva `CALIBRATE` para terminar.

Nota: Si el threshold está al 50% pero las teclas se pulsan pasado la mitad del recorrido selecciona una curva de respuesta adecuada para los switches.

### THRESHOLD
Permite ajustar en que punto se pulsan las teclas.

### FAST TRIGGER
Con esta opción a partir del punto de threshold la tecla se suelta rápidamente al levantar levemente la tecla.

### RESPONSE CURVE
Permite ajustar una curva de respuesta, puede ser necesario con switches con imanes débiles para que la respuesta del sensor sea lineal y corresponda con la pulsación.

### CALIBRATE
Activa el modo calibración.

Adicional desde el menú LAYOUT se pueden resetear todos los keycodes, después de resetear los keycodes desconecta del USB el teclado y vualva a conectarlo.