### Tipos de casilla
1. Primero hay que aclarar cuales son los datos que se almacenan en cada uno de los nodos que conforman las listas.
2. Los datos son casillas que se encuentran en el tablero, las casillas se dividen en matrices de posiciones según la ubicación de cada una en el tablero y además cada casilla también cuentan con una división según el tipo que sean (roja, verde, azul o dorada). Las matrices se dividen según el tipo de camino o fase con la que se va a trabajar (Ej. las casillas del camino principal se encuentran en su propia matriz)
3. Las casillas del tablero se dividen en dos tipos: simples y dobles. La razón por la que se dividen de esta forma es para poder crear listas enlazadas o doblemente enlazadas, esto se hace mediante una indicación que se da donde se especifica que tipo de casillas son con las que estamos trabajando.
4. Las casillas simples son las que únicamente tienen un puntero viendo hacia el nodo que sigue, cuando se indica que una matriz de posiciones es simple el código crea una lista enlazada con los datos otorgados.
5. Las casillas dobles hacen referencia a los nodos que tienen dos punteros (puntero hacia la siguiente, puntero hacia la anterior), al indicarle al código que la matriz de posiciones otorgada es doble se inicia la creación de una lista doblemente enlazada.
6. Esta misma analogía se aplica si se van a crear listas circulares o listas circulares doblemente enlazadas.

***

### - Lista Enlazada

***

## ¿Porqué la implementamos?
Se usa una lista enlazada para hacer la fase A, un camino de una sola dirección que es un desvío del camino original.

## ¿Qué es una lista enlazada?

-Falta explicar qué es una lista enlazada

## ¿Cómo la implementamos?

Para empezar, se crea una instancia de camino, dándole una matriz con las coordenadas de cada casilla y consecuente se crea una lista enlazada usando el método de camino (convertir la matriz en diferentes nodos y enviándolos a lista lineal para que los añada a la lista enlazada).
1. Se empieza añadiendo el primer nodo a la lista, esto se haría haciendo que el ultimo de la lista sea el nuevo nodo, luego se le añade un index (indicador de cual casilla es) y finalmente se le añade la propiedad que la primer posición de la lista enlazada va a ser la ultima (ya que en este momento es la única que hay)
2. Para seguir colocando el resto de los nodos ya hay una lista enlazada con un nodo, entonces simplemente hay que seguir añadiendo el resto hasta completar la matriz que se le dio a camino, esto hace marcando la siguiente posición de ultimo, y convirtiéndola en un nuevo elemento de la lista enlazada, finalmente se convierte al ultimo elemento añadido en el nuevo ultimo elemento para seguir añadiendo el resto de los nodos después de este.
3. Finalmente para implementar esta lista enlazada en la lista circular que es el camino principal lo que se hace es marcar la casilla que es el inicio de la faseA como la nueva anterior de la primer casilla de la lista enlazada (faseA) y para salir de este camino alterno se marca que el siguiente del ultimo elemento de la lista enlazada (faseA) es la casilla del camino principal donde esta choca.

***

### - Lista Doblemente Enlazada

***
## ¿Porqué la implementamos?
Se usa una lista enlazada para hacer la fase A, un camino de una sola dirección que es un desvío del camino original.

Esta lista se usa para la creación del camino de la face C, dado que este es un camino que cuenta con la característica de que se puede ingresar por cualquiera de sus dos direcciones y se puede avanzar en ambas direcciones (dependiendo de por cual entrada se ingrese). Para poder realizar esto se necesita que los nodos tengan conexión tanto con el siguiente nodo como con el anterior, esta característica es de las listas doblemente enlazada.
1. Nuevamente se define la fase C como un camino y se le 

### - Lista Circular

***

## ¿Porqué la implementamos?

El uso de la lista circular se hace cuando se crea el camino principal, tiene esta forma por el hecho que los jugadores necesitan poder avanzar por el camino sin detenerse, dado el juego es un tablero no se va a crear un camino sino que se va a avanzar dando vueltas por el mismo.

## ¿Que es una lista circular?

Falta describir qué es una lista Circular

## ¿Como la implementamos?

La creación de la lista circular se lleva a cabo de la siguiente forma:

1. Para empezar (Se crea una instancia de Camino)y se le inserta una matriz de posiciones en forma de array , se invoca al método de camino de conversión de matriz a lista para convertir las posiciones en nodos (según el tipo de casilla: simple o doble).


2. La lista circular al principio es una lista vacía, así que lo que se hace es añadir el primer nodo a la lista, siendo este el primero y el ultimo al mismo tiempo, teniendo un doble indicador de posición (index de primero = 0, index de ultimo = 1). Finalmente, el siguiente del ultimo seria el primero, otorgándole así la característica principal de las listas circulares.
3. Una vez la primer posición no es vacía nada más se deben seguir añadiendo los siguientes nodos, para conseguir esto se debe hacer que el siguiente de ultimo sea el nuevo nodo, entonces se hace que el nuevo nodo señale al primer nodo de la lista y finalmente se le asigna el valor de ultimo al nodo más reciente añadido.
4. Esto se aplicaría hasta que la matriz otorgada sea convertida en una lista circular y finalmente sea utilizada como el camino principal de nuestro tablero.     

***

### Lista Circular Doblemente enlazada

***
