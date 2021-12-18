# Mecatronica-Proyecto
En este repositorio iremos desarrollando nuestro proyecto de la asignatura de Mecatrónica sobre la creación de un robot.
El Robot que hemos decidido realizar para este proyecto lo hemos encontrado [aquí](https://www.instructables.com/Critter-3D-Printed-Crawling-Arduino-Robot/).
Este es un proyecto basado en arduino desarrollado y explicado por [LittleBots](https://www.instructables.com/member/LittleBots/) en codigo libre, que esta bastante bien explicado tanto el diseño de las piezas como el montaje del mismo. 
Por otro lado tambien esta pensado para controlarlo por bluetooth desde el movil, pero nosotros en principio no lo controlaremos de esa forma.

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
## ELEMENTOS

Para comenzar expondremos los elementos que necistaremos para realizar este robot:

- [x] 4 Micro Servos
- [x] Piezas impresas en 3D (Más adelante se explicarán con detalle)
- [x] Placa controladora (En principio usaremos arduino)
- [x] Sensor Ultra Sonidos
- [x] Más sensores (opcional)

<p align="center">
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/piezas.jpg" alt="Generic version"></a>
</p>

---
## SENSORES ADICIONALES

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