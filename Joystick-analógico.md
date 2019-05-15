
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickanalogico.jpg" alt="Joystick" width="50%" ></p>

Se trata de un Joystick con dos ejes (X e Y) controlados mediante dos potenciómetros y un pulsador en el centro del Joystick. El pulsador es digital (on/off) pero el control de los ejes es analógico, por lo que en principio sólo se podría conectar uno de los ejes a NodeMCU, al tener éste sólo una entrada analógica (salvo que añadamos algo de electrónica como aparece al final de esta entrada o incluyamos un multiplexor).

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickwiring.png" alt="Joystick" width="100%" ></p>

Para esta conexión el código sería:

```
#define X_axis A0
#define ButtonP D6

void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  pinMode(ButtonP, INPUT_PULLUP);
  pinMode(X_axis, INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  int value=analogRead(X_axis);
  Serial.println(value);
  
  if(digitalRead(ButtonP)==LOW) Serial.println("Button Pressed!");

}
```

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickmonitor.png" alt="Joystick" width="90%" ></p>


Cuando el Joystick esté en reposo nos dará una lectura cercana a 512, ya que mide entre 0 y 1023 (valores mínimos y máximo del Joystick).

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickcenter.png" alt="Joystick" width="90%" ></p>


[Ver código](../tree/master/sensors/analogjoystick)

[Para conectar más entradas analógicas puedes consultar este link.](https://orionrobots.co.uk/2017/05/28/joystick-attached-to-esp8266.html)