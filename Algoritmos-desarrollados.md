**Cliente Unity**

El uso de Unity fácilita muchos de los procesos de realizar un juego por lo que muchos de los problemas que se enfretán a la hora de programar un juego se ven reducidos. La manera de realizar código para juegos en Unity es por medio de pequeños programas llamados scripts que se adhieren a un objeto y lo manipulan.

Los scripts que permiten el movimiento de los personajes están basados en los scripts realizados por el youtuber "brackeys"(http://youtube.com/brackeys) que a su vez se inspiró en un script realizado por Unity. Este script en el proyecto tiene variaciones como la manera en la que se reciben los Inputs de los teclas para hacer posible el uso de controles externos y la agregación de una tecla extra para poder activar el poder del personaje.

Cada personaje posee 2 collisiones que les permiten interactuar con los diferentes elementos del mapa, los personajes poseen una función que detecta cuando un personaje recibe una colisión y si el objeto con el que se colisiona posee algunos de los siguientes tags: "fall","token"o"powerup" se realizará una acción determinada como por ejemplo enviar el personaje al punto de respawn ,enviar la notificación al servidor de obtención de token o agregar un poder al personaje. 

La partida es manipulada por un servidor creado en java que cada 20 segundos crea un nuevo reto para los jugadores, los retos consisten en llenar un tipo de árbol ya sea bst,avl,btree o splay, estos árboles son definidos al inicio del servidor. Cada jugador al iniciar un evento obtendrá su árbol a llenar los árboles se llenan con los valores númericos de los tokens.

Los tokens se pueden recolectar con solo collisionar contra ellos con los personajes y al ser recolectados el personaje notifica el numero que posee el token a el servidor. Los numeros de los tokens se generán de manera aleatoria al aparecer por primera vez y se pueden obtener por medio de una función de clase.

El spawner es el objeto encargado de hacer aparecer los diferentes tokens o poderes, este reacciona a las señales que envía el servidor. El servidor envía un booleano que indica si se debe lanzar un objeto ya sea token o poder, si la señal es true se elegirá un objeto prefabricado de un array que contiene los nombres de cada uno de estos objetos, luego envía el nombre a una función que se encarga de instanciar el objeto y hacerlo aparecer en la posición del spawner, este se encuentra en la parte superior de la pantalla.

**Servidor Java**