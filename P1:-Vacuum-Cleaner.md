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

* **Intento 1 de resolver los puntos de no retorno**

Una vez hemos identificado que nos encontramos en un punto de no retorno tenemos que movernos hacia la casilla libre más cercana. Para saber cuál es esa casilla lo que haremos será ir guardándonos las posibles casillas de retorno a medida que vamos avanzado con la aspiradora. Podemos verlo de forma gráfica en el siguiente GIF.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/algoritmo_con_RP.gif)

Las casillas verdes son aquellas casillas que el robot se va guardando como posibles puntos de retorno y la casilla roja que sale al final es aquella que ha calculado como más cercana, esta será a la que se moverá para desde ahí comenzar una nueva espiral.

El desarrollo del algoritmo se me ha ido complicando y he visto la solución propuesta por Carlos Caminero en su [memoria](https://github.com/Carlosalpha1/robotica_servicio/wiki/P1:-Vaccum-Cleaner-Localization) y finalmente me he decidido a abandonar esta forma de resolver los puntos de no retorno. Voy a resolverlo usando un algoritmo de búsqueda, en este caso BFS tal como explica Carlos. Esta manera de resolver el problema me parece mucho más rápida y efectiva.

### Algoritmo de búsqueda BFS. Puntos de retorno.

Continuará...

## Autor
Javier Martínez ([jmrtzma](https://github.com/jmrtzma))