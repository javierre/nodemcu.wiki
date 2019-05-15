
# Led superlumínico Keyestudio

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/keyestudiosbled.png" alt="keyestudiosbled" width="80%" >
</p>

Con este módulo podemos controlar un led directamente, sin necesidad de conectar ninguna resistencia. Además, si hacemos uso de <b>analogWrite</b> podemos encenderlo con distintas intensidades.

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/keyeswiring.png" alt="keyestudiosbled" width="100%" >
</p>

```

#define Pinled D0

void setup() {
  // put your setup code here, to run once:
  pinMode(Pinled, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(Pinled, LOW);
  delay(1000);
  digitalWrite(Pinled, HIGH);
  delay(1000);

  digitalWrite(Pinled, 0);
  delay(1000);
  analogWrite(Pinled, 100);
  delay(1000);  
}
```

[Código de ejemplo](../tree/master/sensors/keyesled)<br><br>