# OLED 0.96"

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oled.png" alt="OLED 0.96" width="40%" ></p>

Se trata de una pequeña pantalla de 128×64 pixeles. Algunos fabricantes tienen como primer pin Vcc y otros GND, por lo que hay que extremar la precaución a la hora de conectar los pines.


<!--La pantalla tiene algunos pines especiales, que obligan a conectarse en pines específicos de NodeMCU (como se menciona en [la sección de pines de NodeMCU](NodeMCU#nodemcu-motor-shield-pinout).

|NodeMCU | OLED |
 | :-------------: |:-------------:| 
| 3V3 |  VCC|
| GND |  GND|
| D3 |  SDA|
| D5 |  SCL|-->

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oledfritzing.png" alt="OLED 0.96" width="80%" ></p>

El siguiente código muestra cómo usar la pantalla:

```
/* Hello World OLED Test */

#include "SSD1306.h" // alias for `#include "SSD1306Wire.h"`
SSD1306  display(0x3c, D1, D2); // Initialise the OLED display using Wire library
void setup() 
{
  Serial.begin(115200);
  display.init(); // Initialising the UI will init the display too.
  display.flipScreenVertically();
  
  display.clear();
  drawHelloWorld(); 
  display.display();
}
void loop() 
{
  
}
void drawHelloWorld() 
{
    display.setTextAlignment(TEXT_ALIGN_LEFT);
    display.setFont(ArialMT_Plain_10);
    display.drawString(0, 0, "Hello world---");
    display.setFont(ArialMT_Plain_16);
    display.drawString(0, 10, "Hello world");
    display.setFont(ArialMT_Plain_24);
    display.drawString(0, 26, "Hello world");
}
```
[Ver código](../tree/master/sensors/oled)

El código requiere instalar las siguientes librerías:

* Adafruit_GFX <p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oledlibrary.png" alt="Instalar librería" width="700" ></p>
<br>

* Adafruit_SSD1306 <p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oledlibrary2.png" alt="Instalar librería" width="700" ></p>
Además, habrá que modificarse el archivo Adafruit_SSD1306.h:
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oledlibrary3.png" alt="Instalar librería" width="700" ></p>
<br>