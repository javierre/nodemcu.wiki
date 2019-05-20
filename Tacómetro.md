TBD

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/tachometro.jpg" alt="Tacho" width="40%" > </p>



<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/tachowiring.png" alt="Tacho wiring" width="40%" > </p>


```
const int sensorPin = D6;

int cuenta=0;
int last_=0;
 
void setup() {
  Serial.begin(9600);   //iniciar puerto serie
  pinMode(sensorPin , INPUT);  //definir pin como entrada
}
 
void loop(){
  int value = 0;
  value = digitalRead(sensorPin );  //lectura digital de pin
 
  if (value == LOW) {
      Serial.println("Optointerruptor activado");
      if(last_==0) cuenta++;
      last_=1;
  }
  else last_=0;
  delay(1000);
}
```