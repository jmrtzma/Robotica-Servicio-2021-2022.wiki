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
* **Láser lateral derecho:** se comprueba si hay 80 rayos láser (volumen del coche) seguidos sin detectar ningún obstáculo
* **Láser frontal:** se comprueba si el rayo 0 no detecta ningún obstáculo
* **Láser trasero:** se comprueba si el rayo 179 no detecta ningún obstáculo

En el momento en el que las tres hipótesis anteriores se cumplan, podemos afirmar que tenemos un hueco libre a nuestra derecha. En este momento pasaremos al siguiente estado (APROACH1)

### Estado: APROACH1