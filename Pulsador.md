# Botón-pulsador

Este botón-pulsador se puede conectar directamente a la placa sin necesidad de resistencias adicionales, ya que la tiene incorporada en su propia placa.

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/pulsador.png" alt="Pulsador" width="40%" > </p>

En función del fabricante podemos encontrar distintas configuraciones para los pines:

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/pushbuttons.png" alt="Pulsador" width="60%" > </p>


Si tomamos el modelo KY-004:

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/nodemcubutton.png" alt="Pulsador" width="90%" > </p>

```
#define ButtonP D8

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  pinMode(ButtonP, INPUT_PULLUP);
}

void loop() {
  // put your main code here, to run repeatedly:
  if(digitalRead(ButtonP)==LOW) Serial.println("Button Pressed!");
}
```
