# OLED 0.96"

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oled.png" alt="OLED 0.96" width="40%" ></p>

Se trata de una pequeña pantalla de 128×64 pixeles

La pantalla tiene algunos pines especiales, que obligan a conectarse en pines específicos de NodeMCU (como se menciona en [la sección de pines de NodeMCU](NodeMCU#nodemcu-motor-shield-pinout).

|NodeMCU | OLED |
 | :-------------: |:-------------:| 
| 3V3 |  VCC|
| GND |  GND|
| D3 |  SDA|
| D5 |  SCL|

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/oledfritzing.png" alt="OLED 0.96" width="80%" ></p>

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