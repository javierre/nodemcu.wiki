
# Monitor Serie

Con el monitor serie podemos comunicar nuestra placa con nuestro ordenador (o nuestro móvil o tablet!) mediante un cable usb (en NodeMCU micro-usb).

Si probamos alguno de los códigos de esta wiki, como el de los servo de rotación continua FS90R, vemos que debemos especificar en el código los baudios (velocidad de transmisión de símbolos por segundo) a los que nos queremos comunicar <b>Serial.begin(9600);</b> y especificar la misma velocidad en el monitor serie:

```
#include <Servo.h>
Servo servo1;
 
void setup() { 
  Serial.begin(9600);
  servo1.attach(D6);
  servo1.writeMicroseconds(1500);  // Stop 
} 

void loop() { 
  Serial.println("Moving Clockwise");
  servo1.write(1700); //C-Clockwise - Antihorario
  delay(1000);
    Serial.println("Stop");
  servo1.write(1500); //Stop
  delay(2000);
} 
```

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/monitorserie.png" alt="Serial Monitor" width="90%" ></p>

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/salidamonitorserie.png" alt="Serial Monitor" width="90%" ></p>



Además, podemos usar un móvil con capacidad OTG para conectar un cable desde el móvil a nuestra placa. A continuación descargamos la aplicación [Serial Monitor desde Google Play](https://play.google.com/store/apps/details?id=de.kai_morich.serial_usb_terminal), seleccionamos el dispositivo conectado y los baudios correspondientes y comenzaremos a ver los datos que mande la placa.


<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/monitorandroid.jpg" alt="Serial Monitor" width="60%" ></p>