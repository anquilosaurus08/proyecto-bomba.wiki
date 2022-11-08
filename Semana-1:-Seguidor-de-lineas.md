Esta semana se hicieron 2 scripts, ['DetectorLineas.py'](https://github.com/anquilosaurus08/proyecto-bomba/blob/main/DetectorLineas.py) y ['Movedor.py'](https://github.com/anquilosaurus08/proyecto-bomba/blob/main/Movedor.py). El primero se encarga de detectar la posición de líneas blancas frente al duckiebot, para luego publicarla a un tópico. El segundo script se suscribe a dicho tópico y mueve al duckiebot dependiendo de lo que recibe. Más detalles sobre su desarrollo y funcionamiento a continuación.

### Detector de líneas (['DetectorLineas.py'](https://github.com/anquilosaurus08/proyecto-bomba/blob/main/DetectorLineas.py))

En la primera etapa, el script pasa las imágenes provenientes de la cámara desde BGR a MONO (Blanco y Negro, binario). Luego, a esta imagen gris se le aplica un difuminado Gaussiano. Luego, aplica un threshold binario a la imagen, es decir, aquellos pixeles cuyo brillo es mayor a cierto valor son transformados en píxeles blancos, mientras que los pixeles cuyo brillos es menor a ese valor son transformados en píxeles negros. Luego, este threshold es invertido, pues es el código de referencia estaba hecho para detectar líneas negras en un fondo blanco, pero en este caso se necesitan detectar líneas blancas en un fondo negro. Finalmente, se extraen los contornos de esta imagen thresholdeada.

Si no hay ningún contorno, el script publicara un mensaje indicando que no está detectando ninguna línea.

Si hay contornos, se utiliza la función cv2.moments para obtener el punto en donde se concentran los pixeles blancos en la imagen. Si este punto está a una distancia _d_ del centro vertical de la imágen, entonces se publica un mensaje para indicar que el duckiebot se debe mover hacia adelante. Si este punto está a una distancia mayor que _d_ hacia la izquierda del centro vertical de la imágen, entonces se publica un mensaje para indicar que el duckiebot se debe mover hacia la izquierda, y se tiene análogo si el punto está hacia la derecha.

### Seguidor de líneas (['Movedor.py'](https://github.com/anquilosaurus08/proyecto-bomba/blob/main/Movedor.py)) 

Este es un script bastante simple, que se suscribe al tópico del detector de líneas y transformas estos mensajes en comandos de movimiento.
Si el mensaje que recibe indica que no hay ninguna línea, este script detiene al duckiebot.
Si el mensaje que recibe indica que el duckiebot se debe mover hacia adelante, entonces le dará una velocidad lineal a las ruedas y fijará la velocidad angular a cero.
Si el mensaje que recibe indica que el duckiebot se debe mover hacia la izquierda, entonces le dará una velocidad angular anti-horaria y fijará la velocidad lineal a cero.
Si el mensaje que recibe indica que el duckiebot se debe mover hacia la derecha, entonces le dará una velocidad angular horaria y fijará la velocidad lineal a cero.

Esto funciona pues el duckiebot al girar hacia donde está la línea la pone al centro de la imagen, desde donde luego puede seguir recto. Esto asume que el duckiebot está siempre parado encima de una línea, en caso contrario, el sistema se rompe.

Un fallo de este sitema de seguimiento de lineas es que al detectar la línea mediante su blancura, es muy fácil que se tome los reflejos del suelo como líneas blancas, y se vuelve loco. Esto debería poder arreglarse ajustando los valores del threshold y haciendo la pista un ambiente ideal sin reflejos.



