[ESP8266 Datasheet](http://www.esp8266.com/wiki/lib/exe/fetch.php?media=esp8266_specifications_english.pdf)

Este módulo nos brinda la posibilidad de una conexión WiFi <-> Serie con la placa Arduino Leonardo que posee el robot Multiplo N6. La característica principal es la capacidad de transmisión de datos desde una PC directamente hacia el cliente, sin necesidad de un intermediario (router) pero aún así se puede utilizar este ultimo para diferentes aplicaciones.
Otra ventaja por sobre cualquier otro tipo de conexión wireless, es el precio.

***

### Objetivo

Idealmente nuestro principal objetivo es poder lograr un control remoto del robot mediante una conexión WiFi, sin necesidad de depender de protocolos de radiofrecuencias específicos o propios de marcas como XBee.

El módulo posee un puerto serie con sus dos pines (Rx - Tx) respectivamente, los cuales se conectan al puerto UART (Universal Asynchronous Receiver/Transmitter) del arduino.

Una ves conectados al módulo desde la PC, y habiendo modificado la librería pyFirmata para poder comunicarnos con el mismo, enviaríamos los comandos deseados para controlar el robot.

Para esto vamos a basarnos en un [firmware](https://github.com/rodibot/ESP8266-transparent-bridge) en especial, que nos permite hacer un puente transparente entre la conexión WiFi y el puerto serie. 

***

### Lo investigado 

El ESP8266 si bien es un pequeño chip, no deja de ser potente. Con un procesador RISC corriendo a 80MHz y con 96KB de RAM, más los puertos de comunicación (GPIO, I2C, ADC, SPI, PWM) nos permite desarrollar infinidad de aplicaciones. Es un módulo pensado en función de la nueva tendencia IoT (Internet of things) por lo tanto hay muchos proyectos en los que se desarrollan firmwares especiales para correr, por ejemplo, interpretes de lenguajes como LUA o Python.

***

### Problemáticas
En esta sección voy a detallar los problemas con los que nos fuimos encontrando y resolviendo, para llegar a la meta original de poder controlar al robot N6 vía WiFi.

* **La conexión a nivel hardware**

Uno de los primeros problemas que encontramos fue la conexión física del módulo a la protoboard para hacer testeos, ya que el ESP-01 posee un header de 8 pines que no es compatible con la misma.

*  **La interfaz electrónica**

Muchos de los pines del módulo deben ser conectados de modo que queden como pullup (+3.3v) o pulldown (GND) para que el mismo funcione. La manera que encontramos para que todo funcione correctamente se detalla a continuación:

![ESP8266 Pinout](http://i.imgur.com/soqJQSg.png)

Los terminales principales son cuatro; VCC, GND, TX y RX. 

1. **VCC**  +3.3v
2. RESET    +3.3v
3. CH_PD    +3.3v
4. **TX**   
5. **RX**
6. GPIO 0   +3.3v
7. GPIO 2   N/C
8. **GND**

Quedando un posible routeado de esta forma:

![ESP8266 + Arduino + Level shifter](http://i.imgur.com/BTYngX3.png)

* **Niveles lógicos**

El módulo es alimentado por 3.3v y el puerto serie del mismo trabaja a dicho voltaje. El valor HIGH o '1' es representado con +3.3v mientras que en el lado del Arduino es representado con +5v.
Para que la comunicación funcione, hay que adaptar estas señales. La forma más simple es reduciendo el voltaje usando un divisor de tensión con dos resistencias en serie como se detalla en la imagen:

![Divisor de tensión](http://i.imgur.com/I7AdXC3.png)

Sin embargo esta no es la mejor manera para que el sistema funcione. Al tratarse de una comunicación serie, la velocidad es importante, por lo tanto implementamos un circuito basado en transistores [2n7000](https://www.fairchildsemi.com/datasheets/2N/2N7000.pdf) que son mosfets de baja potencia. 
Lo ideal es usar alguna placa pre-ensamblada que cumpla la misma función.

El circuito implementado es el siguiente:

![2n7000 Level shifter](http://i.imgur.com/9wq1VQ9.png)

De esta manera logramos una mejor estabilidad en la comunicación y podemos aislar mejor las señales.


* **Alimentación**

Debido a que este chip tiene un consumo relativamente alto de unos ~300ma durante la transmisión de datos, lo recomendable es poseer una alimentación independiente. Para hacer pruebas utilizamos una fuente de PC y utilizamos las líneas de 3.3v y 5v ya estabilizadas.
Descubrimos también que el chip es muy susceptible a los cambios de tensión y si no se provee la adecuada, no funciona como debería.


***

### Firmwares

Para grabar los mismos en el ESP, usamos la herramienta llamada [esptool.](https://github.com/themadinventor/esptool/)
De la siguiente forma:

`./esptool.py write_flash 0x00000 mi_app_0x00000.bin 0x40000 mi_app_0x40000.bin -p /dev/ttyUSB0 -b 576000`

* **Firmware AT**

Este es el firmware que viene por defecto en la memoria del chip. Nos provee un set de instrucciones básico con el que podemos, mediante un monitor serie, enviarle comandos para conectarnos a redes y enviar datos.
[Lista de comandos disponibles](http://www.pridopia.co.uk/pi-doc/ESP8266ATCommandsSet.pdf)<br/>
Por ejemplo, podemos enviar (desde el microcontrolador via puerto serie) el comando <br/>
`AT+CWJAP="SSID","Contraseña"`<br/>
Para conectarnos con esa red. Luego podemos enviarle<br/>
`AT+CIPSTART=Canal,"TCP","IP",Puerto`<br/>
Para crear una conexión,  y luego<br/>
`AT+CIPSEND=Canal,Largo del mensaje (entero)`<br/>
Para enviar esa cantidad de caracteres.

El problema es que no es una forma práctica de controlar los robots y hacer la interfaz con pyFirmata simple.

* **Firmware Puente Transparente**

Como el nombre lo indica, la función principal es de replicar los datos que ingresen por wifi hacia el puerto serie y viceversa.
Usando '+++' podemos acceder a un set reducido de comandos AT para poder configurar el módulo: <br/>

`+++AT                                     # No hace nada, imprime OK` <br/>
`+++AT MODE                                # Imprime el modo de operación actual.` <br/>
`+++AT MODE <mode: 1= STA, 2= AP, 3=both>  # Setea modo de operación`<br/>
`+++AT STA                                 # Imprime SSID y contraseña del AP conectado.`<br/>
`+++AT STA <ssid> <password>               # Setea SSID y contraseña del AP a conectar.`<br/>
`+++AT AP                                  # Imprime el estado actual del AP`<br/>
`+++AT AP <ssid>                           # Setea el AP con una conexión abierta, con dicho SSID.`<br/>
`+++AT AP <ssid> <pw> [<authmode> [<ch>]]] # Setea AP con el SSID y contraseña. authmode: 1=WEP,2=WPA,3WPA2`<br/>
`+++AT BAUD                                # Imprime el estado actual del puerto UART. `<br/>
`+++AT BAUD <baud> [data [parity [stop]]]  # Configura el puerto UART.`<br/>
`+++AT PORT                                # Imprime puerto actual usado para escuchar sobre TCP.`<br/>
`+++AT PORT <port>                         # Setea el puerto a ser usado para conexiones TCP`<br/>
`+++AT FLASH                               # Imprime configuración actual en la memoria FLASH`<br/>
`+++AT FLASH <1|0>                         # 1:La configuración UART se guarda. 0:No se guarda nada.`<br/>
`+++AT RESET                               # Reinicia el modulo`<br/>
`+++AT GPIO2 <0|1|2 100>                   # Hace pulls  y resets sobre GPIO2`<br/>

Una ves grabado y luego de bootear, el chip crea una red a la que tenemos que conectarnos. Luego podemos iniciar una sesión telnet de la siguiente forma: <br/>

`user@host:~$ telnet 192.168.4.1 1234`<br/>
`Trying 192.168.4.1...`<br/>
`Connected to 192.168.4.1.`<br/>
`Escape character is '^]'.`<br/>
`+++AT`<br/>
`OK`<br/>
`^]`<br/>
`telnet> c`<br/>
`Connection closed.`<br/>

En este punto, con el módulo conectado al puerto serie del robot, podríamos iniciar una sesión telnet y enviar un string especifico del protocolo Firmata para que el robot nos responda. Ya que estaríamos ubicados en el medio de la antigua comunicación que funcionaba con los Xbee's.

También se puede lograr lo mismo usando Python:

`python -c "import sys; sys.stdout.write('\xF0\x01\x46\x0F\xF7')" | telnet 192.168.4.1 1234`

Donde '\xF0\x01\x46\x0F\xF7' es un string previamente codificado en Sysex (la forma en la que el robot interpreta las instrucciones).


***

### Sockets

* **Modificando pyFirmata**
