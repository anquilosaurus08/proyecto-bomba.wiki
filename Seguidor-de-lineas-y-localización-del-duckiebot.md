Esta semana trabajamos en dos ámbitos principalmente **"seguidor de líneas"** y **"Localización del duckiebot"**.

## Seguidor de lineas
Partimos revisando el funcionamiento del seguidor de líneas que habíamos hecho la semana pasada en un mapa más complicado, para lo cual construimos una grilla de 2x2 y cambiamos el soporte de la cámara a uno más inclinado para evitar distracciones del entorno. Tras las pruebas el duckiebot aun se movía torpemente pero era capaz de seguir las líneas, solo falta calibrar algunos valor para que no se saliera de la grilla y ver si en un futuro presenta problemas al momento de pasarle una ruta.

## Localización del duckiebot
En esta parte realizamos un código (insertar dps) que era capaz de tomar un mapa previamente dibujado y convertirlo en una matriz de 0's y 1's, donde el 1 corresponde a las líneas del camino y el 0 al resto de la grilla. Esta matriz tiene como objetivo ser el mapa mental del duckiebot y ser la información que le pasaremos al algoritmo de path planning. Los principales problemas que presentamos en esta parte fue el trabajar con los mensajes de ROS, ya que tuvimos que buscar uno que pudiera enviar arrays y aparte averiguar su funcionamiento que era aun más confuso.

[Referencia de como era la grilla de 2x2](https://www.google.com/search?q=ventana+dibujo+cuadrada&tbm=isch&chips=q:ventana+dibujo+cuadrada,online_chips:ventana+azul:XE2EGLjT00g%3D&client=opera-gx&hs=qNV&hl=es&sa=X&ved=2ahUKEwjr_PqRlq_7AhWTOLkGHRugDrMQ4lYoAnoECAEQKA&biw=1310&bih=627#imgrc=SNPTuBiETVzPsM)