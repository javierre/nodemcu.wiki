# Sensor de distancia SHARP 2y0a21

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharp.jpg" alt="SHARP" width="50%" ></p>

Este sensor óptico tiene un rango de 10-80cm (aunque modelos similares tienen otros rangos).


<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharppinout.png" alt="SHARP Pinout" width="40%" ></p>

Es importante saber que SHARP devuelve la distancia en valores analógicos, <b>por tanto es importante que el pin de datos esté conectado a un pin analógico</b>. En el caso de NodeMCU sólo existe un pin analógico: A0.

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharpfritzing.png" alt="SHARP Fritzing" width="80%" ></p>

```
/*SHARP GP2Y0A21YK0F IR sensor with Arduino and SharpIR library example code. More info: https://www.makerguides.com */

//Include the library
#include <SharpIR.h>
//Define model and input pin
#define IRPin A0
#define model 1080
/*Model :
GP2Y0A02YK0F --> 20150
GP2Y0A21YK0F --> 1080
GP2Y0A710K0F --> 100500
GP2YA41SK0F --> 430
*/
//Setup the sensor object
SharpIR IR_Sensor_1(IRPin, model);
void setup()
{
  //Begin serial communication at a baud rate of 9600
  Serial.begin(9600);
}

void loop()
{
  delay(1000);   
  int distance_cm = IR_Sensor_1.distance();  // this returns the distance to the object you're measuring
  Serial.print("Mean distance: ");  // returns it to the serial monitor
  Serial.print(distance_cm);
  Serial.println(" cm");
}
```


[Ver código](../tree/master/sensors/sharp)

Este sensor requiere de la instalación de la siguiente librería:
* SharpIR <p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sharplibrary.png" alt="Instalar librería" width="700" ></p>
<br>


[Más información](http://www.sharp-world.com/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf)