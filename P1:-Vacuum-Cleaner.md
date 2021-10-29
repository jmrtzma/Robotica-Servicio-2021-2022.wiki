![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/portada.png)

## Introducción
El curso pasado programamos una aspiradora de "bajo coste" que poseía sólo como sensores un láser y un bumper (memoria [aquí](https://roboticsproyects.wixsite.com/home/vacuum-cleaner)). El objetivo fue limpiar un espacio dado en el menor tiempo posible utilizando algoritmos medio aleatorios sin conocer la ubicación de la aspiradora.

Esta vez en nuestra misión de programar de nuevo una aspiradora si que poseemos la ubicación de la misma en todo momento por lo tanto podremos programar algoritmos más avanzados y eficientes. En este caso usaré el algoritmo **BSA (Backtracking Spiral Algorithm)**.

## Procedimiento
**1. Dilatación de obstáculos**  
Nuestra aspiradora posee un mapa del entorno que va a limpiar y lo primero que deberíamos hacer es dilatar los obstáculos de dicho mapa. Esto lo realizamos para evitar que la aspiradora navegue muy pegada a dichos obstáculos o evitar la excesiva proximidad a las esquinas al programar una ruta.
![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/no_dilatado_VS_si_dilatado.png)
Para llevar a cabo esta dilatación de obstáculos he usado OpenCV y lo que en realidad he hecho ha sido erosionar el mapa png original. De esta manera podemos aumentar el diámetro de las zonas negras del mapa, quedando como resultado el mapa que podemos ver a continuación.
![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P1/mapa_erosionado.png)

**2. Discretización del mapa**  
Continuará...

## Resultado

## Autor
Javier Martínez ([jmrtzma](https://github.com/jmrtzma))