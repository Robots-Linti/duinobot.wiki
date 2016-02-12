## Conexión inalámbrica ESP8266-v01

[ESP8266 Datasheet](http://www.esp8266.com/wiki/lib/exe/fetch.php?media=esp8266_specifications_english.pdf)

Este módulo nos brinda la posibilidad de una conexión WiFi <-> Serie con la placa Arduino Leonardo que posee el robot Multiplo N6. La característica principal es la capacidad de transmisión de datos desde una PC directamente hacia el cliente, sin necesidad de un intermediario (router) pero aún así se puede utilizar este ultimo para diferentes aplicaciones.
Otra ventaja por sobre cualquier otro tipo de conexión wireless, es el precio.

***

### Objetivo

Idealmente nuestro principal objetivo es poder lograr un control remoto del robot mediante una conexión WiFi, sin necesidad de depender de protocolos de radiofrecuencias específicos o propios de marcas como XBee.

El módulo posee un puerto serie con sus dos pines (Rx - Tx) respectivamente, los cuales se conectan al puerto UART (Universal Asynchronous Receiver/Transmitter) del arduino.

Una ves conectados al módulo desde la PC, y habiendo modificado la librería pyFirmata para poder comunicarnos con el mismo, enviaríamos los comandos deseados para controlar el robot.

***

### Lo investigado 

El ESP8266 si bien es un pequeño chip, no deja de ser potente. Con un procesador RISC corriendo a 80MHz y con 96KB de RAM, más los puertos de comunicación (GPIO, I2C, ADC, SPI, PWM) nos permite desarrollar infinidad de aplicaciones. Es un módulo pensado en función de la nueva tendencia IoT (Internet of things) por lo tanto hay muchos proyectos en los que se desarrollan firmwares especiales para correr, por ejemplo, interpretes de lenguajes como LUA o Python.

Luego de habernos planteado las diferentes opciones, decidimos mantener el firmware original en su última versión (v0.95) el cual nos probee de un estándar llamado [AT](http://www.pridopia.co.uk/pi-doc/ESP8266ATCommandsSet.pdf).

Con el mismo podemos conectarnos a una red, ver los AP que nos rodean, enviar y recibir datos entre otras cosas.

***

### Problemáticas

* **La conexión a nivel hardware**

Uno de los primeros problemas que encontramos fue la conexión física del módulo a la protoboard, ya que el ESP-01 posee un header de 8 pines que no es compatible con la misma.
Esto se resolvió usando un cable de motherboard de PC, el mismo que conecta el audio al panel frontal.

*  **La interfaz electrónica**

Muchos de los pines del módulo deben ser conectados de modo que queden como pullup o pulldown para que el mismo funcione. La manera que encontramos para que todo funcione correctamente se detalla a continuación:

![ESP8266 Pinout](http://i.imgur.com/soqJQSg.png)

Los terminales principales son cuatro; VCC, GND, TX y RX. 

1. **VCC**  +3.3v
2. RESET    +3.3v
3. CH_PD    +3.3v
4. **TX**   
5. **RX**
6. GPIO 0   N/C
7. GPIO 2   N/C
8. **GND**

Quedando el routeado de esta forma:

![ESP8266 + Arduino + Level shifter](http://i.imgur.com/BTYngX3.png)

* **Niveles lógicos**

El módulo es alimentado por 3.3v y el puerto serie del mismo trabaja a dicho voltaje. El valor HIGH o '1' es representado con +3.3v mientras que en el lado del Arduino es representado con +5v.
Para que la comunicación funcione, hay que adaptar estas señales. La forma más simple es reduciendo el voltaje usando un divisor de tensión con dos resistencias en serie como se detalla en la imagen:

![Divisor de tensión](http://i.imgur.com/I7AdXC3.png)

Sin embargo esta no es la mejor manera para que el sistema funcione. Al tratarse de una comunicación serie, la velocidad es importante, por lo tanto implementamos un circuito basado en transistores [2n7000](https://www.fairchildsemi.com/datasheets/2N/2N7000.pdf) que son mosfets de baja potencia. 

El circuito implementado es el siguiente:

![2n7000 Level shifter](http://i.imgur.com/9wq1VQ9.png)

De esta manera logramos una mejor estabilidad en la comunicación y podemos aislar mejor las señales.


* **Alimentación**

Debido a que este chip tiene un consumo relativamente alto de unos ~700ma durante la transmisión de datos, lo recomendable es poseer de una alimentación independiente. Para hacer pruebas utilizamos una fuente de 5v @ 2A y mediante el circuito que aparece en la siguiente imagen, regulamos la tensión a 3.3v

![Regulador de tensión 3.3v](http://i.imgur.com/GklbOMK.png)

Esta es una buena alternativa para la instalación final en los robots, pero para las pruebas usamos una fuente de 600 watts de una PC de escritorio, la cual posee lineas de 3.3v, 5v, y 12v.


--En edición--