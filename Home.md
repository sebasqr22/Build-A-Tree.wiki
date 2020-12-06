**Bienvenido a la wiki de Build-A-Tree!**

Un proyecto orientado a la creación de un video juego inspirado en "Smash Bros" utilizando el motor de juegos Unity.

El juego consta de dos partes importantes el servidor y el cliente siendo este último el encargado de la jugabilidad y la parte más visual del juego, mientras que el servidor se encarga de crear diferentes eventos llamados "Challenges" que insentivan al jugador a recolectar elementos llamados tokens, también es el encargado de determinar el tiempo que dura el juego y el progreso de los personajes.

Los personajes poseen "poderes" que les potencian ciertas cualidades que les ayudan en la recolección de puntos y a luchar contra los demás jugadores.

Los "Challenges" son retos que se les dán a los jugadores, estos retos consisten en llenar un árbol que se ubica en el server y el jugador que logre insertar la mayor cantidad de elementos en el árbol gana el evento, por lo tanto gana los puntos.

Los tokens son elementos que caen de la parte superior de la pantalla y pueden ser recogidos por los personajes, existen diferentes tipos de tokens y son los siguientes: BST, AVL,BTREE y SPLAY. Si un personaje recoge un token se le notificará al servidor el tipo de token recolectado y si este no es del mismo tipo que el challenge actual se le removerán los puntos recolectados hasta el momento al personaje, de lo contrario se procederá a insertar el dato al árbol indicado.

Al terminar la partida se elegirá como campeón el jugador con más puntos recolectados.
