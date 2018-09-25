## Servidor y cliente

Los principales algoritmos creados para la comunicación entre la lógica del juego y los jugadores fue el servidor y los clientes. Cada uno de estos dos algoritmos tiene la capacidad tanto de enviar como de recibir datos almacenados en Json. 
La principal tarea del servidor en de almacenar toda la lógica del juego, pero además es el medio por donde los clientes (jugadores) se comunican y envían los datos respectivos. Por otra parte los clientes únicamente grafican en pantalla la malla de puntos del juego, con los datos que reciben del servidor, y envían información devuelta al servidor.

## Parseador
Con el fin de trabajar la lista de listas enlazadas en conjunto con el servidor y los clientes, se ideó una manera para que los datos recibidos por ambas partes fueran trabajados como una matriz y de esta manera facilitar la verificación de la creación de figuras por parte de los jugadores. 

Con respecto al envío de datos, estos se hacen unicamente por medio de Json (se envían y se reciben archivos tipo Json), por esta razon tambien se implementa un algoritmo que nos permite crear un archivo Json a partir de una matriz. 
