Se modificó el script de pathfinding para que este pueda cambiar la posición inicial del duckiebot en el mapa dependiendo del input. Asimismo, se modificó el script de pathfollowing para que publique el cambio de posición del duckiebot, con respecto al origen, luego de moverse.
La idea consiste en unir estos dos scripts de modo tal que cada vez que el duckiebot realiza un movimiento, se modifica la posición inicial del pathfinder segun el cambio ded posición indicado por el pathfollower. De esta manera se consigue que la posición inicial que se utiliza para encontrar el camino más corto sea siempre la posición actual del duckiebot.

Sin embargo, la idea no funcionó. Esto se debe a que para que el algoritmo funcione correctamente, ambos scripts deben estar en fase, es decir, un script solo funciona cuando le llega un mensaje del otro. Se nos dijo que esto se podía lograr usando Servicios de ROS, pero luego de investigar un rato, no nos funcionó.

Luego de clases, llegó a nuestra atención que para poder usar servicios, primero debiamos transformar la carpeta del proyecto a un paquete de ROS. Gonzalo nos ayudo con esto (Spoiler: Hizo todo), pero de igual manera nos arrojó un error. Lo dejamos hasta ahí, pero prontamente seguiremos intentándolo.

Finalmente, intentamos calibrar el movimiento del duckiebot para que fuera capaz de ir desde un punto A hasta un punto B siguiendo el mapa. No obstante, nos dimos cuenta que calibrar las ruedas del duckiebot es bastante complicado, si no imposible. Esto se debe a que, por ejemplo, una velocidad lineal de 1 no siempre recorre la misma distancia en 10 segundos. 
Estas inconsistencias se deberían poder arreglar, en teoría, usando nuestro detector de líneas, aunque aún no lo intentamos realmente.

En resumen, intentamos hacer varias cosas y ninguna funcionó :( .