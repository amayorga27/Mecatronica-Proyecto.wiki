# Crawll-e

El Robot en el que hemos decidido basarnos para este proyecto lo hemos encontrado [aquí](https://www.instructables.com/Critter-3D-Printed-Crawling-Arduino-Robot/).
Este es un proyecto basado en arduino desarrollado y explicado por [LittleBots](https://www.instructables.com/member/LittleBots/). La página principal hasta el momento de esta última edición está caída y hemos realizado el proyecto sin tener acceso a ella. Lo único que hemos cogido de este proyecto han sido los modelos 3D que los hemos encontrado [aquí](https://grabcad.com/library/critter-1).

Por otro lado el proyecto original también esta pensado para controlarlo por bluetooth desde el móvil, pero nosotros aunque nos lo llegamos a plantear, no llegamos a hacerlo de esa forma.


Hemos decidido bautizar a este robot con el nombre de [Crawll-e](https://github.com/amayorga27/Mecatronica-Proyecto/wiki/Home) como referencia a su capacidad motriz de arrastrase (crawl en inglés) y all conocido robot de la película de de Pixar [Wall-e](https://es.wikipedia.org/wiki/WALL%C2%B7E)

<table>
<tbody>
<tr>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/Critter.png" alt="Generic version" width="400"></a>
</td>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/Logo.jpeg" alt="Generic version" width="400"></a>
</td>
</tr>
</tbody>
</table>

---


## Elementos

Para comenzar expondremos los elementos que necesitaremos para realizar este robot:

- [x] 4 Micro Servos
- [x] Piezas impresas en 3D (Más adelante se explicarán con detalle)
- [x] Placa controladora (En nuestro caso arduino nano)
- [x] Sensor Ultra Sonidos
- [x] Más sensores (opcional)

<p align="center">
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/piezas.jpg" alt="Generic version"></a>
</p>

---


## Sensores Adicionales

En cuanto a los sensores extras que hemos añadido al robot para extender sus capacidades han sido un [buzzer](https://www.arduino.cc/reference/en/libraries/buzzer/) y un sensor [infrarrojo](https://www.arduino.cc/reference/en/libraries/infrared/).

El uso de estos sera, el del buzzer para realizar sonidos y el del sensor infrarrojo para cambiar entre comportamientos del robot.
En primera instancia nos planteamos hacerlo con un botón o incluso por comunicación bluetooth como lo hacen en el [diseño original](https://www.instructables.com/Critter-3D-Printed-Crawling-Arduino-Robot/), pero tras varias vueltas decidimos realizar el cambio de comportamiento de esta forma, ya que ponerle un botón a un robot móvil no es una muy buena idea ya que al ser tan dinámico se hace mas complicado, y de esta manera es simplemente pasar la mano por encima sin tener que hacer fuerza y posiblemente desequilibrarlo.




<table>
<tbody>
<tr>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/infrarrojo.jpg" alt="Generic version" width="400"></a>
</td>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/buzzer_image_bq.jpg" alt="Generic version" width="400"></a>
</td>
</tr>
</tbody>
</table>

---


## Placa Controladora

Para controlar el robot, pese a que en clase nos han proporcionado la placa [FPGA Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki), en un principio nos planteamos utilizar la misma placa que utilizaron en el proyecto original, pero dado que era muy especifica y cara y complicada de conseguir abandonamos inmediatamente esa opción y decidimos intentarlo con una placa [Arduino Uno](https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardUno) ya que teníamos una en casa.
A medida que avanzaba el proyecto nos dimos cuenta que el volumen que ocupa la placa dentro del robot era demasiado grande y en términos de espacio iba a ser demasiado costoso sobre todo con los sensores nuevos que queríamos implementarle, de modo que decidimos utilizar un [Arduino Nano](https://www.arduino.cc/en/pmwiki.php?n=Main/ArduinoBoardNano) con el que finalmente conseguimos cumplir los requisitos tanto de espacio como de cómputo que necesitábamos para el proyecto.

<p align="center">
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/arduino_nano.png" alt="Generic version" width="400"></a>
</p>

