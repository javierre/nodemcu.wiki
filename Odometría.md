# Odometría

La odometría es la estimación de la posición de un robot móvil usando para ello la información de sensores tacómetros o encoders de ruedas ([ver aquí](./tacómetro)). Si añadimos información de otros sensores estaríamos hablando de "Navegación por estima" (_Dead reckoning_), aunque habitualmente la literatura se refiera a ambos términos como odometría.

<br>
<p align="center">
<img align="center" src="https://raw.githubusercontent.com/wiki/javierre/nodemcu/cirodometry.png" alt="CIR" width="70%" ></p><br>


La odometría es ampliamente utilizada en tareas de localización y navegación, dada la importancia de conocer dónde se encuentra el robot en un determinado instante de tiempo. Si un robot realiza simultáneamente tareas de localización y mapeo (generación de un mapa), estaríamos hablando de <b>SLAM</b> o _Simultaneous Localization And Mapping_ ([ver más](http://web.eecs.utk.edu/~leparker/Courses/CS594-fall08/Lectures/Nov-13-Localization-Mapping-I.pdf)).

La estimación odométrica es teóricamente sencilla, aunque pueden existir errores debido a las irregularidades del terreno que provoquen deslizamientos en las ruedas y que no se corresponda el movimiento de las mismas con la posición del robot, siendo especialmente significativos dichos errores en los giros. Por este motivo se suelen incluir sensores que estimen estos errores y los corrijan (por ejemplo giróscopos y sensores inerciales [como éste](./imu)).

Como se ve en la imagen superior (para un robot diferencial de dos ruedas), el cálculo de la trayectoria trata de estimar la longitud recorrida por cada rueda. Con esta longitud podemos estimar el CIR-Centro Instantáneo de Rotación y conocer la trayectoria que está siguiendo el robot.