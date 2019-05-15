## Índice de algunos problemas con NODEMCU

- [Cómo usar NODEMCU con Arduino IDE](#cómo-usar-NODEMCU-con-Arduino-IDE)
- [Blink test](#blink-test)
- [Posibles errores](#posibles-errores)
- [Wiki de Placas, sensores y actuadores](Hardware)
<!-- - [Error de compilación](#error-de-compilación)-->

### Cómo usar NODEMCU con Arduino IDE
1. Debemos acudir a nuestro software de programación Arduino IDE y entrar en Archivo->Preferencias. 
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/preferencias.png" alt="Preferences" width="600" ></p>
<br>

A continuación, en el recuadro de "Gestor de URLs Adicionales de Tarjetas" copiamos los siguientes enlaces (uno en cada línea):<br>
* http://arduino.esp8266.com/stable/package_esp8266com_index.json<br>
* https://dl.espressif.com/dl/package_esp32_index.json<br><br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/preferences_sp.png" alt="Preferences" width="600" ></p>
<br>
2. Ahora que Arduino ya sabe dónde buscar las placas que queremos usar, debemos instalar la placa en cuestión, para ello pulsamos en Herramientas->Placa->Gestor de Tarjetas.
<br><br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/boards1_sp.png" alt="Boards" width="600" ></p>
3. Ahora buscamos "nodemcu", pinchamos sobre el texto y le damos a instalar (si ya está instalado aparecerá la opción de eliminar, pero no lo elimines!).
<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/boards2_sp.png" alt="Nodemcu" width="600" ></p>
<br>
4. Ya podemos seleccionar nuestra placa. Para ello pulsamos en Herramientas->Placa->Nodemcu 1.0<br><br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/boards_nodemcu.png" alt="Nodemcu" width="600" ></p>
<br>
<a name="lineports">Por último debemos seleccionar el puerto en el que está nuestra placa</a>. Deberá ser <b>/dev/ttyUSB0</b> si estamos trabajando en Guadalinex o Linux. En MAC será <b>/dev/cu.SLAB_USBtoUART</b>.<br><br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/ttyusb0.png" alt="Port" width="600" ></p>
<br>
<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/port.png" alt="Port" width="600" ></p>
<br>

## Blink test
Este código permite que el led interno parpadee. Copialo en tu Arduino IDE y dale a subir a la placa.
```
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);     // Initialize the LED_BUILTIN pin as an output
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, LOW);   // Turn the LED on (Note that LOW is the voltage level
  // but actually the LED is on; this is because
  // it is active low on the ESP-01)
  delay(1000);                      // Wait for a second
  digitalWrite(LED_BUILTIN, HIGH);  // Turn the LED off by making the voltage HIGH
  delay(2000);                      // Wait for two seconds (to demonstrate the active low LED)
}
```
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/subir_sp.png" alt="Subir" width="600" ></p>
<br>

## Posibles errores
- ## Error de puerto
Arduino IDE nos dice que no se ha podido subir el código. Puede que <a href="#lineports"> no hayamos puesto correctamente el puerto</a> o que la placa no esté conectada por cable al ordenador.
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/error_puerto_sp.png" alt="Error puerto" width="600" ></p>
<br>

- ## Error de compilación
Arduino IDE nos indica que el código que estamos subiendo a la placa tiene errores. Además podrá indicarnos de qué error se trata y dónde se encuentra (normalmente falta algún caracter como ; o } o alguna palabra está mal escrita o no respeta las mayúsculas).
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/error_compilacion_sp.png" alt="Error compilación" width="700" ></p>
<br>

- ## Error de compilación-faltan librerías
Algunas funciones o sensores necesitan de librerías especiales. Las librerías nos permiten usar dichos sensores (o funciones) sin necesidad de programar todo. Arduino nos va a decir que no la encuentra:
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/error_library.png" alt="Error librería" width="700" ></p>
<br>
Para instalarlas nos vamos a Programa->Incluir Librería->Gestionar Librerías:
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/addlibrary.png" alt="add library" width="700" ></p>
<br>
A continuación escribimos nuestra librería en el recuadro, cuando aparezca en el listado hacemos click y le damos a instalar.
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/installing_library.png" alt="Instalar librería" width="700" ></p>
<br>
Existen librerías, como DHT, que requieren de otras. En este caso habrá que instalar también la librería "Adafruit Unified". ¡Ten cuidado! Al buscarla saldrán varias, es necesario instalar la que se ve en la siguiente imagen:
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/adafruitsensors.png" alt="Adafruit Unified" width="700" ></p>



<br><br>




<br>