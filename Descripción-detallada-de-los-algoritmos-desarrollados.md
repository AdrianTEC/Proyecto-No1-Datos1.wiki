-Cómo se crean los caminos
-Cómo se mueven 
-Cómo ocurren los eventos

Al iniciar el programa se ejecuta la clase Partida, le permite al usuario elegir la cantidad de jugadores y la cantidad de turnos que van a ser jugados, siempre y cuando sean menos de dos jugadores y tampoco menos de un turno. Cuando se eligió la cantidad de turnos y jugadores se procede a generar una ventana de tablero por medio de una instanciación de su clase y llamado del método start heredado de Aplication. (Javafx)

A partir de aquí es donde empieza el juego, la clase tablero es la más extensa de todas, porque es un punto de conexión de la mayoría de las clases, a continuación se procederá a explicar su funcionamiento

-Tablero

Esta clase hereda el método Start de Aplication el cual le permite utilizar un hilo de javafx tanto para administración grafica como para distintos eventos.

La clase tablero es extensa, no obstante su comportamiento es muy simple, en ella se instacian los caminos (fase princial, a, b ,c y d), un manejador de eventos, las barajas, los jugadores y las diferentes instancias que ayudan a controlar el orden de la partida (numero de jugadores, cantidad de turnos, etc).

Tablero se encarga de otorgarle a cada casilla el tipo que es (azul, verde, roja o dorada), además cuenta con otros métodos como moverPersonaje, moverEstrella, generarEstrella, 
Esta ultima funciona para crear una estrella cuando inicia la segunda ronda 
Luego moverEstrella se encarga de simplemente mover la estrella ya existente a una casilla nueva una vez un jugador haya comprado la estrella y esta se le añada al inventario, 
Por ultimo el método de moverPersonaje recibe el personaje que tiene que mover, un numero del dado lanzado, cuenta con un puntero ya que es una funcion recursiva y cuenta con un booleano llamado "hasnotMovingYet" que sirve para saber si cambiar las casillas dobles, moverPersonaje simplemente le pregunta al jugador en que tipo de casilla se encuentra para moverlo a la siguiente.
Continuando con el código se encuentra el metodo start, donde al iniciar se instancian las barajas y nos ayudaran más adelante con el proceso de obtener una carta, también se instancian los dos dados.
Se continua con la formación de los caminos
Ya continuando se encuentra la imagen que se utiliza de tablero, se encuentra un label ronda que se va a encargar de mostrarle a los usuarios en que punto de la partida se encuentran (cuantas rondas se han jugado y cuantas faltan)
Posteriormente, se encuentra la creación de los jugadores, en este lugar se le asignan imágenes a cada jugador y se les ubica en la casilla donde el juego va a empezar. Finalmente, se obtienen las estadísticas de cada uno.
A continuación, se encuentra en la penúltima parte de la clase la sección donde están los botones compra, move, event y cogerCartaV.
Compra es el botón encargado de permitirle al jugador realizar la compra de la estrella cuando esta esté en el mapa y el jugador este en la casilla en la que se encuentra, presionando este botón se realiza la compra, se cambia la ubicación de la estrella y actualiza las estadísticas del jugador.
Move es el botón que se encarga de lanzar los dados y finalmente terminar desencadenando en el movimiento del jugador por el tablero.
Event es un botón que activa el método "takeACard" de la clase eventManager, de la que se hablara más adelante.
cogerCartaV el el botón que se encarga de activar la función de cada casilla, este botón se muestra como una baraja que cambia color según la casilla en la que se encuentre el jugador (gracias al método moverPersonaje) se encarga de crear la carta llamándola a través de las instancias de baraja que habían inicialmente y gracias a saber en que tipo de casilla se encuentra puede diferenciar entre a cual baraja realizarle la petición, despues de esto agrega la carta y la descripción a la pantalla.
También existe un MouseEvent para poder eliminar la carta realizando clic sobre ella.
Finalizando la clase tablero se encuentra el lugar donde se añaden todas las imágenes de cada una de las cosas que se agregaron a la ventana, iniciando por los jugadores y siguiendo con la adición de los labels donde se encuentran las estadísticas de cada jugador.

Y para finalizar se encuentra los datos de la ventana de Tablero y se inicia el juego.
 