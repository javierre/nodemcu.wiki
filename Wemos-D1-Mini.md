TBD

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/wemosd1mini.jpg" alt="Wemos D1 mini" width="300" ></p>

Si comprobamos las indicaciones que da el fabricante, vemos que:

|Microcontrolador |	ESP-8266EX |
|-------|---------|
|Alimentación | 3.3V|
|Puertos Digitales I/O | 11|
|Puertos Analógicos de entrada | 1(Max: 3.2V)|
|Velocidad de reloj	|80MHz/160MHz|
|Flash	|4M bytes|
|Longitud|	34.2mm|
|Anchura	|25.6mm|
|Peso|	3g|


<br>

Y los pines tienen las siguientes funciones:
<br>

|Pin	|Function	|ESP-8266 Pin|
|-------|---------|---------|
|TX	|TXD	|TXD|
|RX	|RXD	|RXD|
|A0	|Analog input, max 3.3V input|	A0|
|D0	|IO	|GPIO16|
|D1	|IO, SCL	|GPIO5|
|D2	|IO, SDA	|GPIO4|
|D3	|IO, 10k Pull-up	|GPIO0|
|D4	|IO, 10k Pull-up, BUILTIN_LED	|GPIO2|
|D5	|IO, SCK	|GPIO14|
|D6	|IO, MISO	|GPIO12|
|D7	|IO, MOSI	|GPIO13|
|D8	|IO, 10k Pull-down, SS	|GPIO15|
|G	|Ground	|GND|
|5V	|5V	|-|
|3V3	|3.3V	|3.3V|
|RST	|Reset	|RST|


Para su instalación, podemos seguir los mismos pasos que en [NodeMCU](NodeMCU).