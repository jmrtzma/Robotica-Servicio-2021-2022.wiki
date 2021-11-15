![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/portada.png)

## Introducción
El curso pasado programamos una aspiradora de "bajo coste" que poseía sólo como sensores un láser y un bumper (memoria [aquí](https://roboticsproyects.wixsite.com/home/vacuum-cleaner)). El objetivo fue limpiar un espacio dado en el menor tiempo posible utilizando algoritmos medio aleatorios sin conocer la ubicación de la aspiradora.

Esta vez en nuestra misión de programar de nuevo una aspiradora si que poseemos la ubicación de la misma en todo momento por lo tanto podremos programar algoritmos más avanzados y eficientes. En este caso usaré el algoritmo **BSA (Backtracking Spiral Algorithm)**.

## Procedimiento
### Dilatación de Obstáculos 
Nuestra aspiradora posee un mapa del entorno que va a limpiar y lo primero que deberíamos hacer es dilatar los obstáculos de dicho mapa. Esto lo realizamos para evitar que la aspiradora navegue muy pegada a dichos obstáculos o evitar la excesiva proximidad a las esquinas al programar una ruta.
![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/no_dilatado_VS_si_dilatado.png)
Para llevar a cabo esta dilatación de obstáculos he usado OpenCV y lo que en realidad he hecho ha sido erosionar el mapa png original. De esta manera podemos aumentar el diámetro de las zonas negras del mapa, quedando como resultado el mapa que podemos ver a continuación.
![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/mapa_erosionado.png)

### Movimiento espiral de alto nivel. Algoritmo BSA.
El algoritmo que usaremos para realizar el movimiento de nuestra aspiradora será el Backtracking Spiral Algorithm (BSA) que resumidamente consiste en cubrir un espacio total realizando movimientos en espiral. Lo he llamado "movimiento de alto nivel" porque aquí nos centraremos sólo en la lógica del algoritmo y no en cómo moveremos físicamente a la aspiradora. A partir de ahora sólo pensaremos en "avanzar casillas".

La lógica que yo he seguido es la siguiente (se repite en forma de bucle):
1. Avanza hacia delante mientras tenga camino libre
2. Si no puede avanzar más comprueba si está en un punto de no retorno (más adelante abordaremos ese caso).
3. En caso de no estar en un punto de no retorno comprueba si tiene una casilla libre a su lado con prioridad: NORTE, ESTE, SUR, OESTE (del mundo).
4. Gira hacia la primera casilla libre escogida en el punto anterior.

A continuación podemos ver una demo de lo que sería el algoritmo BSA hasta toparse con un punto de no retorno.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/algoritmo_sin_RP.gif)

### Búsqueda del punto de retorno

Una vez hemos identificado que nos encontramos en un punto de no retorno tenemos que movernos hacia la casilla libre más cercana. Para saber cuál es esa casilla lo que haremos será ir guardándonos las posibles casillas de retorno a medida que vamos avanzado con la aspiradora. Podemos verlo de forma gráfica en el siguiente GIF.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/algoritmo_con_RP.gif)

Las casillas verdes son aquellas casillas que el robot se va guardando como posibles puntos de retorno y la casilla roja que sale al final es aquella que ha calculado como más cercana, esta será a la que se moverá para desde ahí comenzar una nueva espiral.

El desarrollo del algoritmo se me ha ido complicando y he visto la solución propuesta por Carlos Caminero en su [memoria](https://github.com/Carlosalpha1/robotica_servicio/wiki/P1:-Vaccum-Cleaner-Localization) y finalmente me he decidido a proseguir la técnica propuesta por él. Voy a resolverlo usando un algoritmo de búsqueda, en este caso BFS tal como explica Carlos. Esta manera de resolver el problema me parece mucho más rápida y efectiva.

### Algoritmo de búsqueda BFS. Puntos de retorno.

Usaré este algoritmo de búsqueda para encontrar un "path" desde la posición actual de la aspiradora hasta el punto de retorno más cercano. Podéis ver cómo se implementa dicho algoritmo y en qué consiste en la [wiki](https://github.com/Carlosalpha1/robotica_servicio/wiki/P1:-Localized-Vacuum-Cleaner#paso-3-algoritmo-de-b%C3%BAsqueda-bfs-de-bsa) de Carlos.

Entonces, finalmente lo que nos devolverá BFS será una lista con todas las celdillas a las que hay que dirigirse en orden hasta llegar a la celdilla destino. Para seguir esta ruta lo que he hecho ha sido implementar dos funciones orientTo() y advanceToCell(), la primera de ellas me orienta hacia la casilla que quiero ir y seguidamente la segunda función me conduce hacia ella. Repetiré esto iterativamente hasta llegar al final de la lista de celdillas, osea el destino.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/algoritmo_con_BFS.gif)

Podemos ver coloreadas de amarillo las rutas que genera BFS cada vez que la aspiradora se encuentra en un punto de no retorno.

### Implementación en Unibotics. Movimiento de bajo nivel

Una vez que tenemos programado el algoritmo de alto nivel, debemos integrar este con la aspiradora real. Para ello debemos cambiar aquella abstracción de "avanzar una casilla" por mover los motores de la aspiradora para avanzar los píxeles de dicha casilla.

Se nos presentan dos problemas:
* **Las coordenadas del mapa no se corresponden con las del mundo.**
* **Tenemos que implementar control en velocidad en vez de en posición.**

#### Transformar las coordenadas del mundo en coordenadas de nuestro mapa.
En primer lugar cada uno tiene su sistema de coordenadas situado de forma distinta.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/sistemas_de_coordenadas.png)

Como podemos ver necesitamos realizar una traslación y una rotación de uno de los ejes para situarlos a la par. Para ello he usado la siguiente matriz de transformación.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/matriz_transformacion.png)

Donde alpha es el ángulo que queremos girar el sistema de coordenadas (osea pi/2) y (tx,ty) es la traslación que queremos imponer. Por último s es una escala. Esto es debido a que el mapa tiene unas dimensiones de 480x480 píxeles y el mundo en Gazebo unas dimensiones de 10x10 metros. Por lo tanto cada metro del mundo son 48 píxeles en nuestro mapa y eso hay que tenerlo en cuenta en la transformación.

#### Implementación del control en velocidad
Gracias al apartado anterior poseemos las coordenadas en el mapa de la aspiradora como de la posición destino de la siguiente celdilla. Entonces para generar el movimiento que nos guíe hacia dicha celdilla lo que he hecho es crear un controlador proporcional.

En el caso que nos tenemos que desplazar hacia el frente utilizo como error la posición objetivo menos la posición actual y en el caso en el que tenemos que girar a la aspiradora utilizo como error de mi controlador el yaw objetivo menos el yaw actual.
Usando dichos controladores tendremos un movimiento muy preciso de nuestra aspiradora y no se desviará de su camino en ningún momento.

Además para evitar que se fuera frenando en cada celdilla que avanzara, sólo uso el controlador proporcional para avanzar en el caso en el que la segunda celdilla que tenga en frente este ocupada. En los demás casos aplico a mi aspiradora una velocidad lineal constante ya que tiene camino libre y de esta manera será más eficiente limpiando.

## Resultados finales
A continuación podemos ver un resultado final que he obtenido. Debido a una acumulación de error en la transformación de coordenadas del mundo al mapa, cuando la aspiradora se aleja mucho empieza a localizarse mal (por tener mucho error acumulado) y por lo tanto se choca porque se piensa que está en otro lugar del mapa. Esto lo podemos ver en el siguiente vídeo.

[![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/solucion1_video.png)](https://youtu.be/z8O23HwKXic)

## Autor
Javier Martínez ([jmrtzma](https://github.com/jmrtzma))