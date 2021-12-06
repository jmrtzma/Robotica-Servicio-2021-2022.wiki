![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/portada.png)

## Introducción
El objetivo de esta nueva práctica es programar un dron de rescate. Este se desplazará desde una lancha situada en medio del mar, hasta la zona de rescate (de la cuál tenemos las coordenadas en GPS). Allí deberá examinar la zona y usando visión artificial deberá reconocer a las personas que necesitan ayuda y guardar sus posiciones. Una vez que haya acabado, deberá regresar a la lancha.

## Procedimiento

### Despegar y desplazarse hasta la zona de rescate
El problema del **despegue** lo tenemos resuelto gracias a la clase HAL que nos proporciona Unibotics. Esta clase tiene un método bloqueante HAL.takeoff() que hace despegar a nuestro dron hasta una determinada altura.

En cuánto al **desplazamiento** hacia la zona de rescate, tenemos dos subproblemas:
1. ¿Cómo desplazamos el dron hasta dicha zona?
2. El dron no entiende de coordenadas GPS

Para resolver el **problema 1** la clase HAL tiene a nuestra disposición un controlador de posición que mueve el dron hacia una posición indicada, tomando como referencia el punto de despegue. Pero tenemos un inconveniente, el controlador sólo entiende coordenadas en metros y entonces aquí es donde surge el **problema 2**.

Para resolver el **problema 2** debemos convertir las coordenadas de GPS a UTM (metros), y además obtener las coordenadas relativas respecto al punto de despegue. Para la conversión lo que he hecho es usar este [conversor](http://rcn.montana.edu/Resources/Converter.aspx) online, pero esto son coordenadas absolutas del mundo. Entonces para obtener las relativas respecto al punto de despegue, lo que he hecho es restar dichas coordenadas absolutas a las coordenadas absolutas del punto de despegue.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/GPS_to_UTM.png)

### Algoritmo de exploración
Gracias a la clase HAL tenemos a nuestra disposición tres controladores no bloqueantes para manejar nuestro dron:  
* **Controlador por posición** --> HAL.set_cmd_pos(x, y, z, az)
* **Controlador por velocidad** --> HAL.set_cmd_vel(vx, vy, vz, az)
* **Controlador mixto** --> HAL.set_cmd_mix(vx, vy, z, az)

Para llevar a cabo el algoritmo de exploración he elegido probar dos opciones: el controlador por **posición** o el controlador **mixto**, el controlador por *velocidad* me parecía ya complicar mucho la tarea de exploración al tener que estar asignando continuamente una velocidad en el eje Z. Nosotros queremos estar constantemente a la misma altura.

De primeras, la opción que vi más factible fue usar el controlador por **posición**. Sólo tendría que diseñar una ruta con varios puntos en el mapa y usar dicho controlador para que el dron fuera recorriéndolos. Hasta ese punto todo bien, pero como el dron se movía demasiado rápido entre puntos y no se quedaba paralelo al suelo... esto dificultaba la tarea de percepción visual.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/trayectoria_posiciones.png)

Contemplando este problema decidí finalmente usar el controlador *mixto*, este me permitiría mantener el dron a una altura constante del mar y con el cuerpo totalmente paralelo a él. Además me permitiría controlar la **velocidad lineal** en los ejes X e Y y el **yaw rate**. Sabiendo que disponía de estas opciones decidí realizar una navegación en forma de espiral. 

Para llevar a cabo este tipo de movimiento en un primer momento lo que hacía era dibujar medios círculos y disminuir poco a poco el **yaw rate**, osea mantener una velocidad lineal constante y un **yaw rate** constante hasta que completaba media círculo. Una vez completado ese medio círculo disminuía un poco el **yaw rate** y completaba otro medio círculo. Repitiendo este proceso iterativamente conseguía realizar el dibujo de la espiral.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/espiral_medios_circulos.png)

Podemos ver representada con un color distinto cada trayectoria hasta cambiar de **yaw rate**.
 
Sin embargo, esta solución me dió también problemas. El dron no seguía estrictamente una trayectoria en forma de espiral, siempre acumulaba error por los acelerones y frenazos. Entonces lo que finalmente decidí hacer fue decrementar iterativamente el **yaw rate** muy poco a poco de forma lineal. De esta manera conseguía una trayectoria mucho más perfecta.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/inicio_espiral.gif)

### Detección de rostros
Para llevar a cabo la detección de rostros usaré **Haar Cascades de Opencv**. Esta solución funciona muy bien pero tiene un problema, sólo es capaz de detectar caras si se encuentran en **vertical** debido a la forma en las que este método las detecta.

Para resolver esto lo que haremos será **rotar** la imagen **90 grados** iterativamente y en cada una de esas iteraciones comprobar si hay alguna cara. En caso de que se haya detectado una cara se pinta la imagen con el recuadro delimitador y se vuelve a rotar esta a su posición original para mostrarla por pantalla.

![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/cara_detectada.png)

Cada una de las **personas** detectadas las **almacenaré** en una **lista** de Python. Estas personas de la lista contendrán la **posición** en la que se encuentran y una **imagen** tomada desde el dron. Tener almacenadas tanto la **posición** de la persona como una **imagen** suya facilitará la posterior labor de rescate.

Lo que en realidad guardaré en dicha lista serán **Person** como esta:
~~~
class Person():
    def __init__(self, pos, img):
        self.pos = pos
        self.img = img
~~~

Además tener estos datos guardados me permitirá **no repetir** la detección de una misma persona. Cada vez que vaya a guardar una miraré si ya se encuentra registrada en mi lista (comprobando para ello su posición).

### Volver a la lancha
Una vez que el **yaw rate** del dron es muy cercano a 0 decido acabar la exploración. Lo hago en ese momento porque si el **yaw rate** es muy cercano a 0 significa que ya ha hecho una espiral suficientemente grande para cubrir toda la zona.

Entonces en ese momento usando el **controlador por posición** volveré a la zona de la lancha y una vez allí aterrizaré gracias al método **HAL.land()**.

## Resultado

[![](https://github.com/jmrtzma/Robotica-Servicio-2021-2022/blob/main/wiki/P2/video.png)](https://youtu.be/foKoBaHe30I)

## Autor
Javier Martínez ([jmrtzma](https://github.com/jmrtzma))