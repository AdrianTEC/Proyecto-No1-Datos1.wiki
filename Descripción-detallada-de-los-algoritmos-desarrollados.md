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
 La función de moverse es un método intrínseco de los jugadores y la estrella, pero tablero contiene un método 
  que lo facilita. Existen dos tipos de casillas (nodos de una lista) en donde un jugador puede estar; casillas dobles o 
  simples, el método "moverPersonaje" recibe el personaje que tiene que mover según el turno, un número de dos dados > 
  lanzados anteriormente, un puntero ya que es una función recursiva(esto se explicará más adelante) y cuenta con un 
  booleano llamado "hasnotMovingYet" que sirve para saber para modificar *casillas dobles anexadas *, moverPersonaje 
  simplemente le pregunta al jugador en que tipo de casilla se encuentra, y de qué tipo es la siguiente casilla.

 La función es recursiva, por el simple hecho estético de dar una animación de movimiento a la ficha del jugador, de otro 
  modo, hecho con iteración el movimiento ocurre tan rápido que es imposible de ver. Otra función de este método es que 
  actualiza el tipo de casilla en la que está el jugador para que esté disponible la baraja correspondiente, la cual es un 
  botón que activa el método "takeACard" de la clase eventManager, de la que se hablara más adelante. Este botón se 
  muestra como una baraja que cambia color según la casilla en la que se encuentre el jugado, este botón se encarga de 
  crear la carta llamándola a través de las instancias de baraja que habían inicialmente y gracias a saber en que tipo de 
  casilla se encuentra puede diferenciar entre a cual baraja realizarle la petición, despues de esto agrega la carta y la 
  descripción a la pantalla.

 Como anteriormente se explicó para la formación de caminos y otros se utilizaron  para la formación de de los caminos, 
  dado la demanda de distintas fases anexadas al camino principal es necesario una forma de poner moverse entre fases, por 
  lo que optó por insertar casillas dobles en puntos específicos del camino (casillas dobles anexadas) con el objetivo de 
  utilizar su nodo anterior como punto de conección con las otras fases. A continuación un ejemplo.


***


![](https://github.com/AdrianTEC/Proyecto-No1-Datos1/blob/master/Diag.jpeg)


***


-->Otros
Tablero posee otros métodos secundarios como generar estrella , mover estrella o lanzar dado, generar estrella se encarga de que al pasar el primer turno (todos los jugadores jueguen una vez) aparezca una estrella en un punto aleatorio del tablero, luego moverEstrella se encarga de simplemente mover la estrella ya existente a una casilla nueva una vez un jugador haya comprado la estrella y esta se le añada al inventario, y lanzar dado funciona para generar dos números aleatorios que van a significar cuanto tiene que moverse el personaje por el tablero en su turno.
Por ultimo, existe un botón que se encarga de que el jugador pueda tomar una carta para que el efecto, de la casilla en la que se encuentra, suceda y finalmente le pasa el turno al siguiente jugador.

***

### EventManager

***

EventManager se puede ver como un trabajador, más como un "esclavo", esto se debe a que el se encarga de todo el trabajo que hay detrás de cada evento que va a ocurrir durante la partida.
EventManager se va a encargar tanto de los eventos que ocurren al caer en una casilla dorada, como de los minijuegos que hay al final de cada ronda.

***

## ¿Como funciona esta clase?

EventManager es una baraja, esta baraja contiene un listado de métodos que puede hacer, que hacen referencia a los distintos eventos que hacen las cartas doradas, este listado es tomado por un método de barajar para hacer que estos eventos sucedan de forma aleatoria, finalmente tenemos la magicfunction se llama así dado que actúa como magia y ayuda a ahorrar muchas lineas de código, esta función lo que hace es que toma al jugador y una de las cartas que tiene en la baraja de eventos y le aplica dicho evento al jugador.
Como se menciono anteriormente EventManager también se encarga de los minijuegos y duelos. Los duelos se activan cuando dos jugadores caen en la misma casilla, los minijuegos suceden cuando todos los jugadores juegan un turno y la ronda se acaba.
Aquí es donde entra lo importante de utilizar la característica del método start y la clase aplication, es mencionado nos permite que javafx trabaje por hilos cada ventana, es decir la clase tablero es la ventana tablero, por ende trabaja en su propio hilo, en cambio la clase del minijuego que se vaya a jugar se da en la ventana del minijuego seleccionado, por ende trabaja en su propio hilo, dejando la clase tablero en paz mientras se juegan los minijuegos (también aplica para los duelos).
Los duelos se juegan entre dos jugadores y el ganador se mantiene en la casilla y el perdedor retrocede, el ganador simplemente se sabe directamente al acabar el duelo, ya que únicamente puede existir un ganador y un perdedor, pero los minijuegos no son así.
Para poder decidir quien es el ganador de los minijuegos y hacerle saber de esto a la clase eventmanager se necesita el patrón de diseño observer, esto quiere decir que la clase eventManager va a observar al minijuego y al finalizar este le hace saber a eventManager quien es el ganador y cuales son los resultados. También cabe recalcar que la forma en que se juegan los minijuegos es de una manera muy diferente a un duelo, esto es dado que los jugadores juegan por turnos, es decir juega un jugador a la vez, para conseguir esto la clase esta constantemente preguntando si la ventana del juego continua abierta y si es así continua preguntando, pero en caso contrario crea una nueva ventana donde pone a jugar al siguiente jugador. Esta funcion tiene un contador de cuantos jugadores hay en la partida, así que sabe cuantas veces se tiene que repetir para que todos jueguen
Finalmente la clase obtiene quien es el jugador con más puntos del minijuego y se lo hace saber quien es el ganador a eventmanager para así aplicar los efectos en la partida.

***

### Clase Jugador

***

La clase jugador es la que tiene toda la informacion acerca de los jugadores (estadisticas, posicion). Aunque en tablero se encuentre la funcion que hace que el jugador se mueva la verdad es que lo unico que hace es pedirle a la clase jugador que mueva a los jugadores, debido a que aqui se aplica modularidad, la clase jugador realiza todo lo relacionado con los jugadores en base a lo que las otras clases le piden.

***

### Baraja y Carta

***

Las clases baraja y carta funcionan juntas, la funcion de baraja es "crear cartas", en tablero cuando se toma una carta lo que se hace es que identifica el tipo de baraja (color) con la que estamos trabajando y en base a eso se crea una carta de la función carta y esta activa su evento (sumar moneda o restar moneda)