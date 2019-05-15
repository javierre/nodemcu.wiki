# Sensor infrarrojo de obstáculos (YL63)

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/yl63.JPG" alt="YL63" width="400" >

Este sensor es binario, nos detecta si hay obstáculo o no. Para ello se selecciona la distancia de detección mediante un destornillador, girando el potenciómetro que tiene el sensor. Por tanto no se puede determinar esta distancia mediante el código.

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/irsensor.jpg" alt="YL63" width="80%" >

Tiene un rango de medición entre 2 y 30cm, pudiéndose alimentar a 3,3V o 5V.
 
<br>
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/yl63frizting.png" alt="YL63" width="100%" >
</p>

```
// IR Obstacle Collision Detection Module
// Henry's Bench

int LED = LED_BUILTIN; // Use the onboard Uno LED
int isObstaclePin = D6;  // This is our input pin
int isObstacle = HIGH;  // HIGH MEANS NO OBSTACLE

void setup() {
  pinMode(LED, OUTPUT);
  pinMode(isObstaclePin, INPUT);
  Serial.begin(9600);
  
}

void loop() {
  isObstacle = digitalRead(isObstaclePin);
  if (isObstacle == LOW)
  {
    Serial.println("OBSTACLE!!, OBSTACLE!!");
    digitalWrite(LED, HIGH);
  }
  else
  {
    Serial.println("clear");
    digitalWrite(LED, LOW);
  }
  delay(200);
}

```


[Códigos de ejemplo](../tree/master/sensors/ir_obstacle_sensor)