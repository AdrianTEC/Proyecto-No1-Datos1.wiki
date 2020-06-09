-Cómo se crean los caminos
-Cómo se mueven los jugadores
-Cómo ocurren los eventos

Al iniciar el programa se ejecuta la clase Partida, le permite al usuario elegir la cantidad de jugadores y la cantidad de turnos que van a ser jugados, siempre y cuando sean menos de dos jugadores y tampoco menos de un turno. Cuando se eligió la cantidad de turnos y jugadores se procede a generar una ventana de tablero por medio de una instanciación de su clase y llamado del método start heredado de Aplication. (Javafx)

A partir de aquí es donde empieza el juego, la clase tablero es la más extensa de todas, porque es un punto de conexión de la mayoría de las clases, a continuación se procederá a explicar su funcionamiento

-Tablero

Esta clase hereda el método Start de Aplication el cual le permite utilizar un hilo de javafx tanto para administración grafica como para distintos eventos.

La clase tablero es extensa, no obstante su comportamiento es muy simple, en ella se instacian los caminos (fase princial, a,b,c y d), un manejador de eventos, las barajas, los jugadores.....



- Camino

Ahora que se sabe todo lo más básico sobre el inicio del juego empecemos con el detalle de como es llevada a cabo la partida:
La cantidad de jugadores y la cantidad de turnos es traída desde la clase Partida y en base a la informacion brindada la clase Tablero sabrá cuantas imagenes de jugadores y turnos mostrar. Como se menciono solo se controla la cantidad de imagenes a mostrar, esto se hace segun la cantidad de jugadores que hayan, en si, las cuatro piezas estan en el tablero, pero solo muestra la imagen de la cantidad que vayan a jugar, además funciona igual con los labels donde se muestran las estadisticas de cada jugador, todos los labels estan en el tablero pero solo se muestran los de los jugadores seleccionados.
La cantidad de rondas es un label que muestra la ronda que se esta jugando y cual es la ultima ronda.
Ahora los botones que se muestran en el tablero:
- Mover: este botón tiene la función de lanzar los dados, activa una funcion (moverPersonaje) que se encarga de mover el jugador según la cantidad que el dado haya dicho. Posteriormente de haber movido al jugador cambia de quien es turno.

- Comprar estrella:

- Baraja: Una vez que el jugador haya movido la función (moverPersonaje) se va a encargar de detectar que tipo de casilla esta el jugador parado, esta función sirve para saber que tipo de carta tiene que tomar el jugador lo que hace es editar un botón invisible, ubicado en un borde del tablero, dandole imagen y una nueva ubicacion. Este boton es el boton baraja, que se encarga de "invocar" una carta segun el tipo de casilla sobre el que se encuentra el jugador y dicha carta cumple la funcion segun lo que se dijo en las indicaciones del trabajo (verde: +1 moneda, azul: no hace nada, roja: -1 moneda y dorada: activa un evento de una baraja). Cuando se presiona el boton lo que hace es crear una carta con la clase Baraja, esta clase recive el tipo de casilla en que se encuentra el jugador y en base a eso crea la carta, una vez creada la carta el boton de baraja de va a encargar de hacer que la imagen de la carta y el texto de la misma aparezcan en la pantalla. Finalmente dentro de la funcion del boton tambien se encuentra una funcion que lo que hace es que al dar clic la carta y la descripcion sean removidas.
