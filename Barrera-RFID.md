TBD

Para este proyecto tendremos por un lado un NodeMCU conectado a un [servo SG90](./Servo-SG90), a un lector [RFID 522](./RFID522) y a un led [RGB WS2811](./WS2811) y por otro lado otro NodeMCU o un Wemos D1 Mini conectado a otro lector [RFID 522](./RFID522) con dos [botones-pulsador](./pulsador) y un led [RGB WS2811](./WS2811):

<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/rfidservonodemculeds.png" alt="RFID Servo" width="100%" ></p>


<br><br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/rfidbuttonsnodemculeds.png" alt="NODEMCU RFID pinout" width="" >
</p>


El primer circuito actuará directamente en la barrera, mediante el motor servo SG90. La idea es que un usuario que quiera abrirla pase una tarjeta o llavero por el lector RFID y la placa NodeMCU de dicho circuito mande una consulta al segundo circuito para comprobar si la tarjeta en cuestión es válida. El segundo circuito contestará afirmativamente o negativamente y, en consecuencia, la barrera se levantará o no.

El segundo circuito tiene dos botones, para almacenar o eliminar las tarjetas deseadas. Actuará como servidor WiFi para que el primer NodeMCU se conecte y pueda consultar si una tarjeta en concreto es válida.
