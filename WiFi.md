
# Pincipales modos de funcionamiento

- [Access Point (AP)](#access-point-ap)
- [Modo Cliente o Station](#Modo-Cliente-o-Station)
- [Access Point+Station (WiFi bridge)](#access-pointstation-wifi-bridge)
- [Códigos WiFi](../tree/master/WiFi)

Las placas como Wemos o NodeMCU vienen equipadas con funcionalidades WiFi. A continuación vemos una tabla con sus modos de funcionamiento.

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

Además nuestro servidor WiFi respoderá a las peticiones HTTP iniciando un servidor en un determinado puerto, [como muestra el siguiente código](../tree/master/WiFi/nodemcu_AP).

```
WiFiServer server(80);
.
.
.
server.begin();

```

Si la respuesta es en código html, podremos visualizarla desde un navegador entrando en la IP del servidor (en este código entrando en 192.168.1.1):

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/WiFiAP.png" alt="WiFiAP" width="700" >
</p>

[Ver código](../tree/master/WiFi/nodemcu_AP)


# Modo Cliente o Station

http://www.esploradores.com/practica-3-station-conexion-con-access-point/#1475595378871-052bf35c-4bdf

En este caso la placa se conectará como cliente a una red WiFi externa. 


<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/wifiSTA.png" alt="WiFi Station" width="700" >
</p>


Algunas funcionalidades en modo cliente son:
* <b>WiFi.begin(ssid, password);</b>

    Establece la WiFi a la que conectarse.

* <b>WiFi.config(localIP, gateway, subnet);</b>

    Configura la red.

* <b>WiFi.reconnect();</b>

    Vuelve a conectarse a la WiFi (WiFi.setAutoReconnect(true);)

* <b>WiFi.disconnect();</b>

    Se desconecta de la WiFi.

* <b>WiFi.status();</b>

    Devuelve el estado de la conexión:

    WL_IDLE_STATUS	= 0	La red WiFi está en proceso de cambio de estado.<br>
    WL_NO_SSID_AVAIL	= 1	No detecta en nombre de red WiFi configurada (SSID).<br>
    WL_CONNECTED	= 3	ESP8266 conectado con el punto de acceso.<br>
    WL_CONNECT_FAILED	= 4	Conexión errónea. Clave incorrecta.<br>
    WL_DISCONNECTED	= 6	ESP8266 desconectado del punto de acceso.

* <b>WiFi.isConnected();</b>

    Booleano que indica si está conectado o no.

* <b>WiFi.macAddress();</b>

    Devuelve la dirección MAC de la placa.

* <b>WiFi.localIP();</b>

    Devuelve la IP del dispositivo.

* <b>WiFi.hostname();</b>

    Devuelve el nombre del cliente.

* <b>WiFi.hostname("mi nombre");</b>

    Establece el nombre del cliente.

* <b>WiFi.SSID();</b>

    Devuelve el SSID de la red a la que está conectado.

* <b>WiFi.BSSIDstr();</b>

    Devuelve la MAC del equipo al que está conectado.

* <b>WiFi.RSSI();</b>

    Indica la intensidad en dB de la señal.


[Ver código](../tree/master/WiFi/nodemcu_STA)

(El código indica la IP de la placa mediante el monitor serie).


# Access Point+Station (WiFi bridge)

En este caso nuestra placa puede conectarse a una red WiFi (como cliente) a la vez que crea la suya propia.

```
WiFi.mode(WIFI_AP_STA); 
WiFi.softAP(ssid_AP, password_AP); // Para la red generada por nodemcu
WiFi.begin(ssid_STA, password_STA);// Para conectarse a la WiFi externa
```



[Ver código](../tree/master/WiFi/nodemcu_AP_STA)
