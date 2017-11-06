**el programa no se abre**

Abra en la línea de comandos y vea qué errores aparecen aquí.

**error de librerías**

No tiene la versión correcta de las librerías instaladas en su sistema. Una solución es la actualización de los repositorios oficiales o descargar la última de [qt.io](www.qt.io) y apuntar a la instalación del directorio de esta manera:

`LD_LIBRARY_PATH=/home/$USER/.Qt5.8.0/5.8/gcc_64/lib /usr/bin/ubunsys`

Esto es sólo un ejemplo

**no hay mensajes en el log de actualización de scripts**

Desinstalar y reinstalar la app.