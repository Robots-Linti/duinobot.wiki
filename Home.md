## Conexión inalámbrica ESP8266-v01

[ESP8266 Datasheet](http://www.esp8266.com/wiki/lib/exe/fetch.php?media=esp8266_specifications_english.pdf)

Este módulo nos brinda la posibilidad de una conexión WiFi <-> Serie con la placa Arduino Leonardo que posee el robot Multiplo N6. La característica principal es la capacidad de transmisión de datos desde una PC directamente hacia el cliente, sin necesidad de un intermediario (router) pero aún así se puede utilizar este ultimo para diferentes aplicaciones.
Otra ventaja por sobre cualquier otro tipo de conexión wireless, es el precio.

### Objetivo

Idealmente nuestro principal objetivo es poder lograr un control remoto del robot mediante una conexión WiFi, sin necesidad de depender de protocolos de radiofrecuencias específicos o propios de marcas como XBee.

El módulo posee un puerto serial con sus dos pines (Rx - Tx) respectivamente, los cuales se conectan al puerto UART (Universal Asynchronous Receiver/Transmitter) del arduino.

Una ves conectados al módulo desde la PC, y habiendo modificado la librería pyFirmata para poder comunicarnos con el mismo, enviaríamos los comandos deseados para controlar el robot.

### Lo investigado 

El ESP8266 si bien es un pequeño chip, no deja de ser potente. Con un procesador RISC corriendo a 80MHz y con 96KB de RAM, más los puertos de comunicación (GPIO, I2C, ADC, SPI, PWM) nos permite desarrollar infinidad de aplicaciones. Es un módulo pensado en función de la nueva tendencia IoT (Internet of things) por lo tanto hay muchos proyectos en los que se desarrollan firmwares especiales para correr, por ejemplo, interpretes de lenguajes como LUA.

Luego de habernos planteado las diferentes opciones, decidimos mantener el firmware original en su última versión (v0.95) el cual nos probee de un estándar llamado [AT](http://www.pridopia.co.uk/pi-doc/ESP8266ATCommandsSet.pdf)

Con el mismo podemos conectarnos a una red, ver los AP que nos rodean, enviar y recibir datos entre otras cosas.

### Problemáticas

* La conexión a nivel hardware

Uno de los primeros problemas que encontramos fue la conexión física del módulo a la protoboard, ya que el ESP-01 posee un header de 8 pines que no es compatible con la misma.
Esto se resolvió usando un cable de motherboard de PC, el mismo que conecta el audio al panel frontal.

*  La interfaz electrónica

Muchos de los pines del módulo deben ser conectados de modo que queden como pullup o pulldown para que el mismo funcione. La manera que encontramos para que todo funcione correctamente se detalla a continuación:

![ESP8266 Pinout](https://dl.dropboxusercontent.com/u/13507878/img/esp8266/esp8266_pinout_h-569x236.png)

Los terminales principales son cuatro; VCC, GND, TX y RX. 

GPIO 0: N/C
RESET: Conectado a +3.3v, cuando se lo conecta a masa el módulo se reinicia.
CH_PD: Conectado a +3.3v habilita el chip para que funcione en modo de operación normal.
GPIO 2: N/C

* Niveles lógicos

--En edición--