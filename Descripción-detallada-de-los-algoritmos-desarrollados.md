-Cómo se crean los caminos
-Cómo se mueven 
-Cómo ocurren los eventos

Al iniciar el programa se ejecuta la clase Partida, le permite al usuario elegir la cantidad de jugadores y la cantidad de turnos que van a ser jugados, siempre y cuando sean menos de dos jugadores y tampoco menos de un turno. Cuando se eligió la cantidad de turnos y jugadores se procede a generar una ventana de tablero por medio de una instanciación de su clase y llamado del método start heredado de Aplication. (Javafx)

A partir de aquí es donde empieza el juego, la clase tablero es la más extensa de todas, porque es un punto de conexión de la mayoría de las clases, a continuación se procederá a explicar su funcionamiento

***

`Tablero`

***

Esta clase hereda el método Start de Aplication el cual le permite utilizar un hilo de javafx tanto para administración grafica como para distintos eventos.

La clase tablero es extensa, no obstante su comportamiento es muy simple, en ella se instacian los caminos (fase princial, a, b ,c y d), un manejador de eventos, las barajas, los jugadores y las diferentes instancias que ayudan a controlar el orden de la partida (numero de jugadores, cantidad de turnos, etc).


Tablero es la clase principal del juego ya que sirve de punto de encuentro de todos los demás algoritmos del juego.
Tablero se encarga de crear sus propios caminos y de otorgarle a cada casilla su color (azul, verde, roja o dorada), además cuenta con otros métodos como moverPersonaje, moverEstrella, generarEstrella que se detallarán más adeltante.
+El motor gráfico utilizado fue javaFx, entonces las funciones visuales son atribuidas a él.

-->Armado de tablero:
  Tal como la vida real, para armar el tablero, se establece un mapa, de coordenadas que corresponden a los caminos,
  se sacan las fichas que corresponden a los jugadores, y las cartas del juego.
  
  Como se mencionó anteriormente Tablero funciona como un conector de las demás clases y es la clase principal ya que en 
  ella se instancian los objetos que participarán en el juego, esto se realiza en el método de Start, que es extendido de  
  Application.

  Anteriormente se explicó cómo se formaron las casillas dobles y simples, la existencia de distintas fases anexadas al camino principal demandaba de una forma de poner moverse a ellas, por lo que en vez de utilizar más código de casillas (que aumentaría exponencialmente la cantidad código por el nivel de casteos) se optó por insertar casillas dobles en puntos específicos del camino principal, esto con el fin de ligar el nodo anterior de la casilla doble al principio de la nueva lista.



-->Movimiento de personajes:
> La función de moverse es un método intrínseco de los jugadores y la estrella, pero tablero contiene un método 
> que lo facilita. Existen dos tipos de casillas (nodos de una lista) en donde un jugador puede estar; casillas dobles o 
> simples, el método "moverPersonaje" recibe el personaje que tiene que mover según el turno, un número de dos dados > > lanzados anteriormente, un puntero ya que es una funcion recursiva(esto se explicará más adelante) y cuenta con un booleano llamado "hasnotMovingYet" que sirve para saber para modificar *casillas dobles anexadas *, moverPersonaje simplemente le pregunta al jugador en que tipo de casilla se encuentra, y de qué tipo es la siguiente casilla.

> La función es recursiva, por el simple hecho estético de dar una animación de movimiento a la ficha del jugador, de otro modo, hecho con iteración el movimiento ocurre tan rápido que es imposible de ver.
![](https://github.com/AdrianTEC/Proyecto-No1-Datos1/blob/master/Diag.jpeg)

Luego moverEstrella se encarga de simplemente mover la estrella ya existente a una casilla nueva una vez un jugador haya comprado la estrella y esta se le añada al inventario, 
Por ultimo el método de moverPersonaje 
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
 