## Primeros pasos del montaje

Para comenzar con el montaje, primero nos imprimimos las dos partes de una pata, en este caso imprimimos la derecha.
Una vez impresas las dos partes de la pata probamos a juntarlas con el micro servo. Sorprendentemente entro perfectamente, ya que el diseño que habian hecho en [LittleBots](https://www.instructables.com/Critter-3D-Printed-Crawling-Arduino-Robot/) funcionaba perfectamente (más adelante veremos que tuvimos que modificar una parte).

Una vez teníamos la primera pata unida, procedimos a intentar moverla con nuestra placa Arduino.
En este paso tuvimos algunos problemas, pero finalmente pudimos controlar el movimiento de la pata con un botón.


<p align="center">
  <img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/videos/movimiento_pata.gif" width="200" />
</p>

---

Antes de imprimir la segunda pata, probaremos que funciona la parte de unión a la base, ya que si por lo que sea no encajan, habria que modificar el diseño y de este modo nos ahorramos hacer las dos patas dos veces.
Y efectivamente nos encontramos con un leve fallo en el modelo. Lo que nos ocurrió es que el micro servo se nos quedaba un poco fuera del encajeque tiene, por lo que al intentar ponerle la corona al otro lado de la base para encajarlo todo, no engarzaban.

Para solucionarlo simplemente hicimos el hueco para el micro servo en el hombro de la pata un poco más profundo. No obstante también nos encontramos con otros problemas para encajar las piezas, pero no tanto por el diseño de estas sino por la impersión, y es que en especial con el hueco para la corona del micro servo en la parte baja de la base, no salieron del todo bien y tuvimos que lijar y moldear un poco la pieza para que entrase.
Otra opción habria sido poner un poco de silicona caliente para sellar la unión, pero como todavía estamos haciendo pruebas puede que tengamos que quitarlos.


Una vez hecho todo esto, finalmente podemos unir la pata a la base, por lo que procedimos a imprimir la segunda pata y montarla también. Llegados a este punto, tenemos la base del robot con las dos patas en teoría funcionales. El siguiente paso es calibrar los micro servos para que funcionen en el rango que necesitan, ya que son micro servos de 180º.


<table>
<tbody>
<tr>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/base_mas_pata.jpeg" alt="Generic version" width="400"></a>
</td>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/base_con_patas.jpeg" alt="Generic version" width="400"></a>
</td>
</tr>
</tbody>
</table>

<p align="center">
  <img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/base_con_una_pata.jpeg" width="400" />
</p>

---
## CALIBRACIÓN

Como ya hemos dicho, llegados a este punto lo que tenemos que hacer es calibrar los micro servos. Esto se debe a que puede darse el caso de que por ejemplo tu montes el servo en una posición que tu quieres que sea su inicial (0º típicamente), pero a lo mejor el servo ya estaba puesto en sus 100º por ejemplo, por lo que el robot en ese caso sólo tendría un rango de trabajo de 80º (180-100).
Para ello el primer paso fue mandar a todos los servos la posición de 0º para asegurarnos que estaban en su posición inicial. Otra cosa a tener en cuenta fue saber en qué sentido giraban de manera positiva ya que por la distribución del robot, las patas son opuestas, es decir, estan como en modo espejo.
Para los servos de las puntas de las patas los pusimos a 90º ya que ese sería el estado en reposo, es decir, la pata recta. Ya que al ser micro servos de 180º, la posición 0 sería con la pata hacia abajo, la posición 90 sería la pata recta y la posición 180 sería la pata levantada (las posiciones 0 y 180 opuestas en la pata contraria por lo que hemos explicado anteriormente).
Una vez colocadas las patas en sus posiciones correctas, nos hicimos un [código](Code/Motor_calibrator/Motor_calibrator.ino) para que con dos botones, se fuese poniendo en los ángulos que queríamos, y viendo el comportamiento que hacían podíamos saber qué rango de actuación tenían.
De este modo obtuvimos que, los servos de la punta trabajaban de 0º a 180º (como era de esperar) y los micro servos de los hombros trabajaban entre 40º y 180º.

---

## Primeros pasos

Una vez montadas las patas a la estructura base del robot y calibradas, el siguiente paso era probarlas, por lo que nos pusimos a ello.

Llegados a este punto simplemente consistía en comandar los movimientos necesarios para hacer que el robot avanzase. La manera que tendría este robot de avanzar sería llevar a cabo la siguiente secuencia de movimientos:

1. Poner los dos brazos hacia delante estirados.
2. Levantar el cuerpo bajando los brazos.
3. Mover los brazos hacia los lados avanzando con el cuerpo de esta forma, ya que el rozamiento de la rueda loca es mucho menos que el de las patas.
4. Volver a estirar las patas para bajar así el cuerpo.


De manera que repitiendo este comportamiento podemos hacer que nuestro robot avance, y es lo que hicimos en este sencillo código [walk.ino](https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Code/Walk/Walk.ino)


<p align="center">
  <img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/videos/Comportamiento_avance.gif" width="200" />
</p>