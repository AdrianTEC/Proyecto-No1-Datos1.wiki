
**_CREACIÓN DEL PROYECTO Y PRIMERAS CLASE (2-7 de mayo)_**


-Se creó el repositorio a utilizar para el proyecto. Se enviaron las invitaciones a los demás integrantes para que estos se pudiesen unir.

-Se crearon las primeras clases del proyecto. Estas consisten en :

Lista circular: Clase que permite la creación de una lista circular. Se tuvo que implementar en el proyecto ya que las especificaciones de este no permitían la utilización de librerías externas para usar listas o cualquier otra estructura de datos. 


Casilla:Es la clase que definen a los nodos de la lita a utilizar. Se le crearon los atributos de posición, tipo y siguiente.


Camino: En esta clase se creó una nueva lista circular, la cuál va a ser utilizada como el camino en los que los jugadores se van a mover en el juego. Además, se colocaron las coordenadas en forma de matriz a utilizar para el camino que será colocado en el tablero del juego.


Jugador: Esta clase es la que define a los jugadores que se van a utilizar en el juego. Estos tienen de atributos nombre, posición, estrellas, monedas, imagen y ubicación en el mapa. Y de método se agregó uno que permite el movimiento del jugador en las casillas.


Partida: Es la utilizada para la pantalla principal o menú del juego. Se le creó una interfaz adecuada para el estilo del juego, se agregaron botones para la selección de jugadores y para iniciar el juego (lo que abrirá una nueva ventana en donde se manejará todo lo demás). Además, se colocó otro botón para la selección de la cantidad de rondas, la cuál definirá la cantidad de estas que tendrá el juego. 


Tablero: Aquí es donde se desarrollará las partes principales del juego, ya que va a ser la clase principal en donde se unirán las demás para crear el juego. Se creó una interfaz en la cual se observan un fondo con un camino cuadrado, con desviaciones que servirán como las diferentes fases de este. Además, tiene un botón que permite mover al jugador y otro que permite cambiar de jugador. Aquí, se crea una nueva lista circular para el camino, se llaman a los jugadores necesarios y se colocan todas la imágenes para esta fase del juego.


Para las imágenes e interfaz del juego, se decidió seguir con un estilo definido como "Pixel Art", que como el nombre menciona, se enfoca en pixelear lo que se va a utilizar. Esto facilita la creación de imágenes para la utilización del juego, ya que es una forma de arte relativamente sencilla que permite la creación rápida y sencilla de ideas propias para utilizar en el proyecto.






**_COMMITS DE PRUEBA Y CONFIGURACIÓN DE GIT/GITHUB (13 de mayo)_**

-Se realizó una reunión para organizar y poner en funcionamiento de manera eficiente la conexión entre el repositorio local de git y github. Hubieron varios errores que no permitieron utilizar esta función de manera correcta, pero después de un par de horas todos los miembros fueron capaces de hacer commits, subir o descargar datos desde github a su repositorio local. 




**_CORRECCIONES EN TABLERO Y PARTIDA/ TURNOS Y JUGADORES  (14 - 15 de mayo)_**


Se arregló la función que permitía saber cual era el turno del jugador. Esta permitía hacer el cambio entre los jugadores, ya que dependiendo del turno, ese va a ser el jugador que va a realizar la acción.Además, se agregaron las imágenes de todos los jugadores, la cuales se mostrarán en el tablero dependiendo de la cantidad de jugadores que se hayan seleccionado en la primera pantalla.
Se añadió la función que dependiendo la cantidad de jugadores se haya seleccionado al principio, va a colocar los jugadores con sus respectivas imágenes en el tablero.
Se necesitaron varios commits para solucionar problemas que hubieron con los turnos de los jugadores, como con la selección de estos durante la pantalla principal (Partida) y sus cambios de turno en el Tablero.

En la clase de casilla, se agregó un nuevo método que permite saber el índice de la casilla seleccionada.




**_NUEVAS CLASES PARA ESTRUCTURAS DE DATOS(15 de mayo)_** 

Debido a los requerimientos del proyecto, se tuvieron que agregar nuevas clases para la utilización de otras estructuras de datos, además de modificar las ya establecidas para que se adaptaran de la mejor manera con las nuevas. 
Se agregaron las clases Casilla Simple, Casilla Doble, y lista doblemente enlazada con sus respectivos métodos. Aún no tienen métodos. Se agregaron para diferenciar entre las estructuras ya hechas.
La clase Casilla se agregó para tener la lista normal y para no utilizar la ya disponible (lista circular) cuando no se necesitaba. Por lo que, se tuvo que modificar la clase Lista Circular para que esta heredará de Lista y así simplificar su código.



**_NUEVA CLASE DADO (16 de mayo)_**

Se añadió una nueva clase para crear el dado a utilizar en el juego. Se genera un número random del 1 al 6 el cual determinará la cantidad de casillas que se va a mover el jugador. Todavía no se conecta con la función de movimiento. Se agregó la imagen a utilizar para el dado.


_**ARREGLO A CLASE DADOS Y NUEVOS DETALLES DE INTERFAZ (17-22 mayo)**_

Se agregaron nuevas funciones para poder unir la cantidad que dé el dado con el movimiento del jugador. Función que enseña la cara del dado correspondiente con el número que haya salido.
Se añadieron labels nuevo en la interfaz para saber la cantidad de rondas que hay en el juego, en cual se está y el turno actual del jugador. Se modificó la función de turnos ya que no funcionaba bien, ahora va de la manera en la que se esperaba. Los jugadores ya no se pueden mover después de que se acabaron las rondas.




