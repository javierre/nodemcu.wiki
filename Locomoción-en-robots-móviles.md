# Tipos de configuraciones de ruedas:
  * [Diferencial Clástico](#diferencial-clásico)
  * [Triciclo](#Triciclo)
  * [Ackerman](#ackerman)
  * [Skid Steer](#skid-steer)
  * [Caterpillar u oruga](#caterpillar-u-oruga)
  * [Síncrono](#síncrono)
  * [Omnidireccional de 3 ruedas](#omnidireccional-de-3-ruedas)
  * [Omnidireccional de 4 ruedas](#omnidireccional-de-4-ruedas)


# Diferencial Clásico

Usa dos motores independientes. Asignando distintas velocidades a cada unoconseguimos el movimiento del robot. [Odometría descrita aquí.](./Odometría)

<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/differentialodometry.png" alt="Differential odometry" width="30%" ></p><br>




# Triciclo

Disponde de una rueda delantera direccional y dos ruedas motrices traseras síncronas.
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/tricicleodometry.png" alt="Differential odometry" width="30%" ></p><br>



# Ackerman

Similar al triciclo, pero con dos ruedas directrices.
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/ackermanodometry.png" alt="Differential odometry" width="30%" ></p><br>


# Skid Steer
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/skidodometry.png" alt="Differential odometry" width="30%" ></p><br>

Mismo planteamiento para la odometría que el robot diferencial ([ver aquí](./Odometría)), pero tomando como distancia entre las ruedas la diagonal máxima entre las ruedas dispuestas. Todas las ruedas en el mismo lateral deben ir con la misma velocidad.

# Caterpillar u oruga
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/caterpillarodometry.png" alt="Differential odometry" width="30%" ></p><br>

Mismo planteamiento para la odometría que el robot diferencial ([ver aquí](./Odometría)), pero tomando como distancia entre las ruedas la diagonal máxima entre las orugas. Se trata de dos únicas ruedas pero con orugas similar a un tanque.



# Síncrono
Las dos ruedas motrices ejercen a la vez de directrices.
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/sincronousodometry.png" alt="Differential odometry" width="30%" ></p><br>


# Omnidireccional de 3 ruedas

Usa ruedas omnidireccionales o suecas.

| Rodillos rectos | Rodillos inclinados|
|------------------|------------------|
|<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/omniwheel1.jpg" alt="Omni wheel" width="200" ></p>|<p align="center"><img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/omniwheel2.jpg" alt="Omni wheel" width="200" ></p>|


<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/omniwheelodometry3.png" alt="Omni wheel robot" width="30%" ></p><br>


# Omnidireccional de 4 ruedas
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/omniwheelodometry4.png" alt="Omni wheel robot" width="30%" ></p><br>

[Ejemplo de control](../tree/master/omniRobot)


