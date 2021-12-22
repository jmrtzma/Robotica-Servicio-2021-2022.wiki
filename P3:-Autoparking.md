![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/portada.png)

## Introducción
El objetivo de esta nueva práctica es programar un algoritmo reactivo que realice lo siguiente: buscar un aparcamiento libre y aparcar en dicho hueco libre encontrado. Todo esto será programado ayudándonos de las lectura de un láser delantero, trasero y lateral, además de la orientación del automóvil.

## Procedimiento
Para resolver el problema he decidido programar una máquina de estados, los cuales voy a nombrar a continuación:
* LOOKING FOR PARKING
* APROACH1
* APROACH2
* APROACH3
* APROACH4
* APROACH5

### Estado: LOOKING FOR PARKING

Este estado, como su nombre indica se encarga de buscar aparcamiento a lo largo de la calle. El coche se desplazará el línea recta mientras que va comprobando las lecturas de sus tres láseres (delantero, trasero y lateral):
* **Láser lateral derecho:** se comprueba si hay 50 rayos láser (un poco más del volumen del coche) seguidos sin detectar ningún obstáculo
* **Láser frontal:** se comprueba si el rayo 0 no detecta ningún obstáculo
* **Láser trasero:** se comprueba si el rayo 179 no detecta ningún obstáculo

En el momento en el que las tres hipótesis anteriores se cumplan, podemos afirmar que tenemos un hueco libre a nuestra derecha. Comprobamos los 50 rayos láser de la derecha para asegurarnos de que no hay ni un sólo obstáculo (aunque sea pequeño, como una señal) en dicho hueco libre. En este momento pasaremos al siguiente estado (**APROACH1**)

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/looking_for_parking.gif)

### Estado: APROACH1

Este estado será la primera aproximación para posicionarse antes de aparcar, el coche se colocará paralelo al de delante avanzando en línea recta desde su posición previa.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/aproach1.gif)

Para comprobar que ya se encuentra a su lado, mira si tiene algún obstáculo en la parte trasera derecha del coche usando el rayo láser 179 del láser trasero. Una vez posicionados pasamos al siguiente estado (**APROACH2**)

### Estado: APROACH2

Aquí el coche empezará a introducirse en el hueco. En este estado no nos ayudaremos del láser, lo haremos de la orientación. Iniciaremos una marcha atrás acompañada de un giro leve a la izquierda hasta que hayamos girado una determinada orientación, en ese momento pasamos al siguiente estado (**APROACH3**)

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/aproach2.gif)

Para generalizar el chequeo de la orientación lo que hago es comprobar la resta entre la orientación actual y la orientación guardada del estado anterior. De esta manera sé que siempre giraré los mismos grados, independientemente de la orientación inicial.

### Estado: APROACH3

Es la continuación del movimiento del estado anterior, el coche sigue dando marcha atrás pero girando hacia el lado opuesto para posicionarse mejor dentro del hueco. Frenará y cambiará al siguiente estado (**APROACH4**) una vez que detecte al coche de detrás a menos de 0,5 metros. Para ello comprobará el láser trasero.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/aproach3.gif)

### Estado: APROACH4

Ahora que estamos ya dentro del hueco, este estado consistirá en desplazarnos hacia delante mientras giramos levemente a la derecha para terminar de colocarnos rectos en ese momento pasaremos al último estado (**APROACH5**).

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/aproach4.gif)

Usaremos la orientación para comprobar que nos encontramos bien posicionados, para ello giramos hasta que la orientación coincida con la que teníamos cuando nos posicionamos paralelamente al coche de delante en el estado **APROACH1**.

### Estado: APROACH5

Este último estado nos servirá para colocar el coche en el medio exacto del hueco. Usaremos un controlador proporcional que usará como error la diferencia entre la distancia del rayo central (90) del láser trasero menos la distancia del rayo central (90) del láser delantero. El controlador retornará le velocidad lineal del coche. Una vez que el error sea muy cercano a 0 daremos finalmente como aparcado al coche.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/aproach5.gif)

## Resultado

[![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P3/video.png)](https://youtu.be/JZdpIv1PXWc)

## Autor

Javier Martínez ([jmrtzma](https://github.com/jmrtzma))
