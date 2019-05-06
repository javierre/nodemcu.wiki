
# Pincipales modos de funcionamiento 

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/WiFiModes.png" alt="WiFi Modes" width="" >
</p>

<br>

# Access Point (AP)
<br>
Modo para que los usuarios (pc, tablets, otras placas...) se conecten a nuestro dispositivo. Actua como servidor WiFi.<br>

En el código definimos los siguientes elementos para nuestro servidor:
```  
const char ssid[] = "NodeMCU-ESP8266";    //Definimos la SSDI de nuestro servidor WiFi -nombre de red- 
const char password[] = "12345678";       //Definimos la contraseña de nuestro servidor 
WiFiServer server(80);                    //Definimos el puerto de comunicaciones
.
.
.
//IPAddress local_ip(192, 168, 1, 1);                           //Modifica la dirección IP, por defecto es http://192.168.4.1
```

Además nuestro servidor WiFi respoderá a las peticiones http, [como muestra el siguiente código](../tree/master/WiFi/nodemcu_AP). Si la respuesta es en código html, podremos visualizarla desde un navegador: 

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/WiFiAP.png" alt="WiFiAP" width="700" >
</p>

[Ver código](../tree/master/WiFi/nodemcu_AP)


# Modo Cliente

http://www.esploradores.com/practica-3-station-conexion-con-access-point/#1475595378871-052bf35c-4bdf
* <b>WiFi.begin(ssid, password);</b>

<&nbsp><&nbsp><&nbsp> a

* WiFi.config(localIP, gateway, subnet);
* WiFi.reconnect();
* WiFi.disconnect();
* WiFi.status();
* Wifi.isConnected();
* WiFi.macAddress();
* WiFi.localIP();
* WiFi.hostname();  --> Devuelve el nombre del cliente
* WiFi.hostname("mi nombre");  --> Establece el nombre del cliente
* WiFi.status(); --> Devuelve el estado de la conexión
* WiFi.SSID(); --> Devuelve el SSID de la red a la que está conectado
* WiFi.BSSIDstr(); --> Devuelve la MAC del equipo al que está conectado
* WiFi.RSSI(); --> Indica la intensidad en dB de la señal


