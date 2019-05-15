
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickanalogico.jpg" alt="Joystick" width="50%" ></p>

Se trata de un Joystick con dos ejes (X e Y) controlados mediante dos potenciómetros y un pulsador en el centro del Joystick. El pulsador es digital (on/off) pero el control de los ejes es analógico, por lo que en principio sólo se podría conectar uno de los ejes a NodeMCU, al tener éste sólo una entrada analógica (salvo que añadamos algo de electrónica como aparece al final de esta entrada o incluyamos un multiplexor).

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/joystickwiring.png" alt="Joystick" width="80%" ></p>

Para esta conexión el código sería:

```
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  int value=analogRead(A0);
  Serial.println(value);

}
```
[Ver código](../tree/master/sensors/analogjoystick)

[Para conectar más entradas analógicas puedes consultar este link.](https://orionrobots.co.uk/2017/05/28/joystick-attached-to-esp8266.html)