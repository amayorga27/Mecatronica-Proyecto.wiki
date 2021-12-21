## Primeros pasos del montaje

Para comenzar con el montaje, primero nos imprimimos las dos partes de una pata, en este caso imprimimos la derecha.
Una vez impresas las dos partes de la pata probamos a juntarlas con el micro servo. Sorprendentemente entro perfectamente, ya que el diseño que habian hecho en [LittleBots](https://www.instructables.com/Critter-3D-Printed-Crawling-Arduino-Robot/) funcionaba perfectamente (más adelante veremos que tuvimos que modificar una parte).

Una vez teníamos la primera pata unida, procedimos a intentar moverla con nuestra placa Arduino.
En este paso tuvimos algunos problemas, pero finalmente pudimos controlar el movimiento de la pata con un botón.


<table>
<tbody>
<tr>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/motor1.jpg" alt="Generic version" width="400"></a>
</td>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/motor3.jpg" alt="Generic version" width="400"></a>
</td>
</tr>
</tbody>
</table>


<p align="center">
  <img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/videos/movimiento_pata.jpg" width="200" />
</p>

---

Antes de imprimir la segunda pata, probaremos que funciona la parte de unión a la base, ya que si por lo que sea no encajan, habria que modificar el diseño y de este modo nos ahorramos hacer las dos patas dos veces.
Y efectivamente nos encontramos con un leve fallo en el modelo. Lo que nos ocurrió es que el micro servo se nos quedaba un poco fuera del encajeque tiene, por lo que al intentar ponerle la corona al otro lado de la base para encajarlo todo, no engarzaban.


<p align="center">
  <img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/videos/motor2.gif" width="400" />
</p>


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
## Calibración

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

Una vez hecho esto, implementamos más comportamientos que dependiesen solo de los motores como los bailes que se pueden encontrar como funciones en el código principal del [comportamiento](https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Code/comportamientos/comportamientos.ino).

---

## Añadir sensores

Llegados a este punto, el siguiente paso era jugar con más sensores. Para ello comenzamos probando los sensores que llamamos "sensores extra" en la presentación inicial del proyecto. Para probarlos simplemente nos creamos un código de prueba para el [infrarrojos](https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Code/IR/IR.ino).

Una vez probado probamos a juntarlo con el código principal y realizar el cambio de comportamiento con este.
En un primer instante pensamos realizar este cambio de comportamientos por [interrupciones de arduino](https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/), aunque preferimos dejarlo para más adelante y todavía no lo hemos desarrollado así.

Una vez funcionaba este cambio de comportamientos, decidimos probar a hacer sonar el buzzer.
La idea principal de este era hacer que el robot sonase de una manera graciosa. Para ello nos basamos en la idea del famoso robot [R2D2]() del universo cinematográfico de Star Wars. Dicho esto realizamos el código de prueba del [buzzer](https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Code/BUZZ/BUZZ.ino) basándonos en un código que encontramos [aquí](https://www.instructables.com/R2D2-Sound-Generator/)


Llegados a este punto ya teníamos un robot capaz de andar y realizar distintos comportamientos con una manera sencilla y cómoda para cambiar entre estos comportamientos.


El siguiente y último paso en cuanto a sensores era implementar el código del sensor [ultrasonidos](https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Code/US/US.ino). Con este sensor ya hemos trabajado más veces y es bastante sencillo de trabajar, de modo que lo utilizamos para implementar un comportamiento "choca-gira" para evitar obstáculos cuando el robot andase y otro comportamiento más, y es que se nos ocurrió que cuando el robot se encontrase bailando, si alguien se ponía delante suyo, este pararía el baile, se enfadaría y continuaría con su baile.
Esta idea fue inspirada en el comportamiento aparentemente inteligente y con sentimientos que tiene el robot [vector](https://www.digitaldreamlabs.com/pages/meet-vector), que en ocasiones es capaz de aparentar sentimientos como enfado, decepción o alegría.

---

## Montaje de carcasa

Ya queda poco para terminar el montaje de nuestro robot. Para continuar tuvimos que pegar el sensor infrarrojo al soporte que añadimos en el techo del caparazón para que asomase por arriba. En este punto tuvimos dos problemas:

1. El hueco superior no se llegó a imprimir, por lo que tuvimos que hacerlo nosotros utilizando un soldador para quemar el plástico y hacer el hueco a medida.
2. La primera vez pegamos el sensor infrarrojo bastante bajo por lo que los bordes del caparazón interferían por lo que estaba constantemente detectando obstáculo.

Una vez solucionados estos dos problemas quedaba un paso bastante complicado: el cableado.

Como se puede apreciar levemente en la siguiente imagen, el cableado interno del robot es voluminoso, y antes de cerrarlo había que dejar todo bien cableado e intentar que ocupase el menor volumen posible ya que si no no cerraba la tapa.

Dentro del robot hay aproximadamente unos 22 cables para los sensores más los auxiliares de alimentacion y los que vienen con los propios sensores. Esto mas los sensores internos, la protoboard y el arduino nano hace que pueda llegar a ser complicado el sellado del robot.

No obstante fuimos capaces de hacerlo y gracias al sistema que tiene de agarre no hemos necesitado tornillos para este paso.


<table>
<tbody>
<tr>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/montaje_carcasa.jpeg" alt="Generic version" width="400"></a>
</td>
<td>
<img src="https://github.com/amayorga27/Mecatronica-Proyecto/blob/main/Doc/images/carcasa_montada.jpeg" alt="Generic version" width="400"></a>
</td>
</tr>
</tbody>
</table>