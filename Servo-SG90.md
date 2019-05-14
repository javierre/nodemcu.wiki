# Servo SG90

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/servosg90.jpg" alt="SG90" width="40%" ></p>

Los servomotores son motores que, normalmente, se mueven en un rango de 180º, permitiendo cierta precisión en el movimiento. Para ello desde nuestra placa indicamos al motor la posición a la que debe moverse mediante el comando <b>servoMotor.write(angulo);</b>. No podemos controlar la velocidad de movimiento. Para indicar en qué pin se encuentra el motor debemos indicarlo mediante <b>servoMotor.attach(pin);</b>.

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/servowiring.png" alt="SG90" width="40%" ></p>

```

/*
  Creado: Luis del Valle (ldelvalleh@programarfacil.com)
  https://programarfacil.com
*/
 
// Incluímos la librería para poder controlar el servo
#include <Servo.h>
 
// Declaramos la variable para controlar el servo
Servo servoMotor;
 
void setup() {
  // Iniciamos el monitor serie para mostrar el resultado
  Serial.begin(9600);
 
  // Iniciamos el servo para que empiece a trabajar con el pin D7
  servoMotor.attach(D0);
}
 
void loop() {
  
  // Desplazamos a la posición 0º
  servoMotor.write(0);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 90º
  servoMotor.write(90);
  // Esperamos 1 segundo
  delay(1000);
  
  // Desplazamos a la posición 45
  servoMotor.write(45);
  // Esperamos 1 segundo
  delay(1000);
}

```


[Código de ejemplo para servomotor](../tree/master/sensors/servo)<br><br>

[Código de ejemplo para servomotor paso a paso](../tree/master/sensors/servo_paso_a_paso)<br><br>

