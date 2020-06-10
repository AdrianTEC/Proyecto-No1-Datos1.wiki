
**_CREACIÓN DEL PROYECTO Y PRIMERAS CLASE (2-7 de mayo)_**


-Se creó el repositorio a utilizar para el proyecto. Se enviaron las invitaciones a los demás integrantes para que estos se pudiesen unir.

-Se crearon las primeras clases del proyecto. Estas consisten en :

Lista circular: Clase que permite la creación de una lista circular. Se tuvo que implementar en el proyecto ya que las especificaciones de este no permitían la utilización de librerías externas para usar listas o cualquier otra estructura de datos. Tiene de atributos primero y último. De método tiene agregar nodos (o casillas) a las lista.


Casilla:Es la clase que definen a los nodos de la lita a utilizar. Se le crearon los atributos de posición, tipo y siguiente.


Camino: En esta clase se creó una nueva lista circular, la cuál va a ser utilizada como el camino en los que los jugadores se van a mover en el juego. Además, se colocaron las coordenadas en forma de matriz a utilizar para el camino que será colocado en el tablero del juego.


Jugador: Esta clase es la que define a los jugadores que se van a utilizar en el juego. Estos tienen de atributos nombre, posición, estrellas, monedas, imagen y ubicación en el mapa. Y de método se agregó uno que permite el movimiento del jugador en las casillas.


Partida: Es la utilizada para la pantalla principal o menú del juego. Se le creó una interfaz adecuada para el estilo del juego, se agregaron botones para la selección de jugadores y para iniciar el juego (lo que abrirá una nueva ventana en donde se manejará todo lo demás). Además, se colocó otro botón para la selección de la cantidad de rondas, la cuál definirá la cantidad de estas que tendrá el juego. Desde esta clase, al iniciar el juego, se llama a la clase Tablero.


Tablero: Aquí es donde se desarrollará las partes principales del juego, ya que va a ser la clase principal en donde se unirán las demás para crear el juego. Se creó una interfaz en la cual se observan un fondo con un camino cuadrado, con desviaciones que servirán como las diferentes fases de este. Además, tiene un botón que permite mover al jugador y otro que permite cambiar de jugador. Aquí, se crea una nueva lista circular para el camino, se llaman a los jugadores necesarios y se colocan todas la imágenes para esta fase del juego. De atributos tiene cantidad de jugadores y cantidad de rondas.



Para las imágenes e interfaz del juego, se decidió seguir con un estilo definido como "Pixel Art", que como el nombre menciona, se enfoca en pixelear lo que se va a utilizar. Esto facilita la creación de imágenes para la utilización del juego, ya que es una forma de arte relativamente sencilla que permite la creación rápida y sencilla de ideas propias para utilizar en el proyecto.






**_COMMITS DE PRUEBA Y CONFIGURACIÓN DE GIT/GITHUB (13 de mayo)_**

-Se realizó una reunión para organizar y poner en funcionamiento de manera eficiente la conexión entre el repositorio local de git y github. Hubieron varios errores que no permitieron utilizar esta función de manera correcta, pero después de un par de horas todos los miembros fueron capaces de hacer commits, subir o descargar datos desde github a su repositorio local. Desde aquí se dictaron una serie de lineamientos para mantener el orden a la hora de subir código al repositorio y evitar así cualquier complicación a la hora de unir diferentes versiones.





**_Correcciones en Tablero y Partida/ Turnos y jugadores  (14 - 15 de mayo)_**


