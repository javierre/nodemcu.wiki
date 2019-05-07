# Sensor de distancia HCSR04

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/hcsr04.jpg" alt="HCSR04" width="400" >

Este sensor nos devuelve la distancia a la que se encuentra un objeto. 

 <!--
<br>
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/yl63frizting.png" alt="YL63" width="" >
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


[Códigos de ejemplo](../tree/master/sensors/ir_obstacle_sensor)-->