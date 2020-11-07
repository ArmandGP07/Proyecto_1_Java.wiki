Welcome to the Proyecto_1_Java wiki! - Monster TECG!

1. **Descripción del problema**

Se pretende desarrollar un juegos de cartas de invocación de monstruos, en el que se dan batallas 1 vs 1 entre dos jugadores, en donde cada uno posee un deck de cartas que utilizará para pelear con el contrincante, el juego termina en el momento en el que un jugador pierde el 100% de la vida.



2. **Diagrama de clases**


3. **Diagrama de arquitectura**


4. **Descripción de las estructuras de datos desarrolladas**

Para este proyecto se desarrollaron diferentes estructuras de datos con el fin de implementarse en el funcionamiento del juego para lograr que este sea adecuado y sencillo para el jugador. Algunas de las estructuras de datos desarrolladas fue un algoritmo de pila para el deck de cartas que obtiene el jugador al iniciar una nueva partida, el cual extrae las cartas disponibles para el jugador desde un ArrayList que contiene almacenadas todas las cartas del juego, es posible obtener las cartas de este deck para transferirlas a la mano de cartas que posee el jugador a la vista, al hacer esto, se elimina los nodos que contienen las cartas del deck en forma de pila, obteniendo el primer elemento que tenga el deck en ese momento (por el funcionamiento de esto, devuelve las cartas en el orden opuesto al que las obtuvo del ArrayList. Por parte de la mano de cartas, esta se comporta como una lista circular doblemente enlazada, la carta alojada en los nodo pertenecientes a esta mano que sea selecciona se podrá utilizar para atacar al enemigo o, en su defecto, para aplicársela al mismo jugador, luego de este uso la carta será eliminada de la mano de cartas y se tomará una nueva de la pila.

Otra estructura de datos utilizada durante la realización de este proyecto es una lista doblemente enlazada, esta se utilizó para implementar el historial del juego, en esta es posible acceder a los movimientos realizados por los jugadores en las jugadas anteriores, en este historial, las jugadas están unidas mediante nodos que almacenan una variable String que dice que lo que sucedió en su respectiva jugada, a medida que la partida avanza se almacenan más nodos en esta lista, esta se puede observar a medida que avanza la partida en el momento que el jugador quiera.



5. **Descripción detallada de los algoritmos desarrollados**

Entre los algoritmos desarrollados se implementó el uso de Sockets con el fin de transferir información entre las aplicaciones de los jugadores que los ejecuten, estas permiten a los jugadores transferir datos entre ellos, estos funcionan mediante un ServerSocket que posee cada usuario y un método para enviar sockets, la información que estos contienen debe ser serializada, por lo que para esto fue necesario utilizar la api de Jackson para serializar la información correctamente.


6. **Lecciones aprendidas**

En este proyecto se aprendió a trabajar utilizando serialización por medio de Json usando la librería Jackson y su importancia a la hora de enviar información en Internet, además se obtuvo una mejor comprensión del funcionamiento de las listas enlazadas a la hora de realizar el historial, el deck y la mano de cartas del jugador.
