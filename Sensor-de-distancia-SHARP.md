# Sensor de distancia SHARP 2y0a21

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharp.jpg" alt="SHARP" width="50%" ></p>

Este sensor óptico tiene un rango de 10-80cm (aunque modelos similares tienen otros rangos).


<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharppinout.png" alt="SHARP Pinout" width="40%" ></p>

Es importante saber que SHARP devuelve la distancia en valores analógicos, <b>por tanto es importante que el pin de datos esté conectado a un pin analógico</b>. En el caso de NodeMCU sólo existe un pin analógico: A0.

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharpfritzing.png" alt="SHARP Fritzing" width="100%" ></p>

```
/*
 * getDistance
 *
 * Example of using SharpIR library to calculate the distance beetween the sensor and an obstacle
 *
 * Created by Giuseppe Masino, 15 June 2016
 *
 * -----------------------------------------------------------------------------------
 *
 * Things that you need:
 * - Arduino
 * - A Sharp IR Sensor
 *
 *
 * The circuit:
 * - Arduino 5V -> Sensor's pin 1 (Vcc)
 * - Arduino GND -> Sensor's pin 2 (GND)
 * - Arduino pin A0 -> Sensor's pin 3 (Output)
 *
 *
 * See the Sharp sensor datasheet for the pin reference, the pin configuration is the same for all models.
 * There is the datasheet for the model GP2Y0A41SK0F:
 *
 * http://www.robotstore.it/open2b/var/product-files/78.pdf
 *
 */

//import the library in the sketch
#include <SharpIR.h>

//MODELS

//GP2YA41SK0F
//GP2Y0A21YK0F
//GP2Y0A02YK0F


//Create a new instance of the library
//Call the sensor "sensor"
//The model of the sensor is "GP2Y0A21YK0F"
//The sensor output pin is attached to the pin A0
SharpIR sensor( SharpIR::GP2Y0A21YK0F, A0 );

void setup()
{
  Serial.begin( 9600 ); //Enable the serial comunication
}

void loop()
{
  int distance = sensor.getDistance(); //Calculate the distance in centimeters and store the value in a variable

  Serial.println( distance ); //Print the value to the serial monitor
}

```


[Ver código](../tree/master/sensors/sharp)

Este sensor requiere de la instalación de la siguiente librería:
* SharpIR <p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharplibrary.png" alt="Instalar librería" width="700" ></p>
<br>


[Más información](http://www.sharp-world.com/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf)