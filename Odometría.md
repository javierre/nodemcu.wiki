# Odometría

La odometría es la estimación de la posición de un robot móvil usando para ello la información de sensores tacómetros o encoders de ruedas ([ver aquí](./tacómetro)). Si añadimos información de otros sensores estaríamos hablando de "Navegación por estima" (_Dead reckoning_), aunque habitualmente la literatura se refiera a ambos términos como odometría.

<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/cirodometry.png" alt="CIR" width="50%" ></p><br>


La odometría es ampliamente utilizada en tareas de localización y navegación, dada la importancia de conocer dónde se encuentra el robot en un determinado instante de tiempo. Si un robot realiza simultáneamente tareas de localización y mapeo (generación de un mapa), estaríamos hablando de <b>SLAM</b> o _Simultaneous Localization And Mapping_ ([ver más](http://web.eecs.utk.edu/~leparker/Courses/CS594-fall08/Lectures/Nov-13-Localization-Mapping-I.pdf)).

La estimación odométrica es teóricamente sencilla, aunque pueden existir errores debido a las irregularidades del terreno que provoquen deslizamientos en las ruedas y que no se corresponda el movimiento de las mismas con la posición del robot, siendo especialmente significativos dichos errores en los giros. Por este motivo se suelen incluir sensores que estimen estos errores y los corrijan (por ejemplo giróscopos y sensores inerciales [como éste](./imu)).

Como se ve en la imagen superior (para un robot diferencial de dos ruedas), el cálculo de la trayectoria trata de estimar la longitud recorrida por cada rueda. Con esta longitud podemos estimar el CIR-Centro Instantáneo de Rotación y conocer la trayectoria que está siguiendo el robot.

El caso de un robot diferencial de dos ruedas es relativamente sencillo ([ver otras disposiciones de ruedas aquí](./Locomoción-en-robots-móviles)), ya que controlamos cada rueda de forma independiente y podemos estimar _fácilmente_ la velocidad lineal de cada una.
<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/differentialodometry.png" alt="Differential odometry" width="30%" ></p><br>


V<sub>r</sub>=2π*W<sub>r</sub>*R<sub>wheel</sub>

V<sub>l</sub>=2π*W<sub>l</sub>*R<sub>wheel</sub>



<b>Donde:</b>

V → Velocidad lineal del robot

V<sub>r</sub> → Velocidad lineal rueda derecha

V<sub>l</sub> → Velocidad lineal rueda izquierda

W → Velocidad angular del robot

W<sub>r</sub> → Velocidad angular rueda derecha

W<sub>l</sub> → Velocidad angular rueda izquierda

R → Radio de giro del robot

R<sub>wheel</sub> → Radio de la rueda

L → Distancia entre ruedas


Si volvemos a comprobar la primera imagen en esta entrada:
<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/cirodometry.png" alt="CIR" width="50%" ></p><br>

El ángulo θ recorrido por ambas ruedas (y por el centro del robot) ha de ser el mismo en un determinado tiempo _t_, para ello:

θ = W / t = V<sub>r</sub> * t / R<sub>r</sub> = V<sub>l</sub> * t / R<sub>l</sub> = V * t / R

Con: 

R<sub>r</sub> = R + L/2

R<sub>l</sub> = R - L/2



Despejando obtenemos que:

<b>R = L/2 * (V<sub>r</sub>+V<sub>l</sub>) / (V<sub>r</sub>-V<sub>l</sub>)</b>

y<sub>c</sub> = y + R * cos(θ)

x<sub>c</sub> = x + R * cos(θ)

Siendo (x,y) la posición actual del robot.

<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/CIR2.png" alt="CIR x y" width="80%" ></p><br>

<b>Por lo que: </b>

* Si V<sub>r</sub>=V<sub>l</sub>,    R → ∞  El Robot avanza/retrocede en línea recta. Esto sucede _lógicamente_ cuando ambas ruedas avanzan en el mismo sentido (aunque el sentido de giro sea contrario cuando las miramos de frente).

* Si V<sub>r</sub>=-V<sub>l</sub>,   R → 0 El Robot gira sobre _sí mismo_ (<b>realmente sobre el punto central entre las ruedas</b>) y el CIR coincide con la posición del robot. Sucede _lógicamente_ cuando una rueda trata de avanzar y otra de retroceder con la misma velocidad lineal.



Estas opciones suelen ser las más comunes en robótica diferencial, provocando que el robot se mueva en línea recta o gire sobre sí mismo (aunque con distintas velocidades lineales podría desplazarse en arco). Existen otras configuraciones que permiten otro tipo de movimientos ([ver otras disposiciones de ruedas aquí](./Locomoción-en-robots-móviles)).

Normalmente es difícil estimar las velocidades lineales del robot, por lo que se hace uso de [tacómetros o encoders](./tacómetro) para estimar cuánto está avanzando cada rueda (o incluso para calibrarlas y establecer una relación software entre velocidad estimada y velocidad real).


