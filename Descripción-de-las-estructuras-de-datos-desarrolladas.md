- Lista Enlazada
Se usa una lista enlazada para hacer la fase A, un camino de una sola dirección que es un desvío del camino original.
Para empezar, se define faseA como un camino, dándole una matriz con las coordenadas de cada casilla y consecuente se crea una lista enlazada usando las propiedades de camino (convertir la matriz en diferentes nodos y enviándolos a lista lineal para que los añada a la lista enlazada).
1. Se empieza añadiendo el primer nodo a la lista, esto se haría haciendo que el ultimo de la lista sea el nuevo nodo, luego se le añade un index (indicador de cual casilla es) y finalmente se le añade la propiedad que la primer posición de la lista enlazada va a ser la ultima (ya que en este momento es la única que hay)
2. Para seguir colocando el resto de los nodos ya hay una lista enlazada con un nodo, entonces simplemente hay que seguir añadiendo el resto hasta completar la matriz que se le dio a camino, esto hace marcando la siguiente posición de ultimo, y convirtiéndola en un nuevo elemento de la lista enlazada, finalmente se convierte al ultimo elemento añadido en el nuevo ultimo elemento para seguir añadiendo el resto de los nodos después de este.
3. Finalmente para implementar esta lista enlazada en la lista circular que es el camino principal lo que se hace es marcar la casilla que es el inicio de la faseA como la nueva anterior de la primer casilla de la lista enlazada (faseA) y para salir de este camino alterno se marca que el siguiente del ultimo elemento de la lista enlazada (faseA) es la casilla del camino principal donde esta choca.

- Lista Doblemente Enlazada


- Lista Circular
El uso de la lista circular se hace cuando se crea el camino, esto es dado el hecho que los jugadores necesitan poder avanzar por el camino sin detenerse, dado el juego es un tablero no se va a crear un camino sino que se va a avanzar dando vueltas por el mismo.
Para la crear la lista circular se le otorga la matriz donde están las coordenadas de cada casilla del tablero, utilizando cada posición para crear un nuevo nodo y este añadirlo a la lista.
La creación de la lista circular (para el camino) funciona de la siguiente forma:
1. Para empezar la matriz se pasaría a la clase camino para convertirla en nodos (segun el tipo de casilla: simple o doble) y finalmente esta se la envía a la clase lista circular para añadirla a la lista.
2. La lista circular al principio es una lista vacía, así que lo que se hace es añadir el primer nodo a la lista, siendo este el primero y el ultimo al mismo tiempo, teniendo un doble indicador de posición (index de primero = 0, index de ultimo = 1). Finalmente, el siguiente del ultimo seria el primero, otorgándole así la característica principal de las listas circulares.
3. Una vez la primer posición no es vacía nada más se deben seguir añadiendo los siguientes nodos, para conseguir esto se debe hacer que el siguiente de ultimo sea el nuevo nodo, entonces se hace que el nuevo nodo señale al primer nodo de la lista y finalmente se le asigna el valor de ultimo al nodo más reciente añadido.
4. Esto se aplicaría hasta que la matriz otorgada sea convertida en una lista circular y finalmente sea utilizada como el camino principal de nuestro tablero.     

Lista Circular Doblemente enlazada
1. No se aplica este tipo de lista en nuestro algoritmo.
