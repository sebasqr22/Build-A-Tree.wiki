# Árbol Bst
Es una estructura de datos jerárquica que consiste en la unión de nodos. Estos nodos pueden tener únicamente dos hijos o subnodos, las relaciones empiezan desde un solo nodo llamado raíz que es el primer elemento que se agrega. A partir del primer elemento los demás se agregarán de forma que el nodo con el elemento de más valor se irá a la derecha del nodo raíz y si es menor se irá a la izquierda, esto se aplica para todos los elementos que se agreguén.

El árbol bst consta de diferentes operaciones básicas como agregar, elmininar, buscar o verificar que un elemento se encuentra almacenado en el árbol.
# Árbol AVL
El AVL es un árbol que sigue las mismas reglas básicas del BST, con la diferencia de que el árbol AVL debe quedar balanceado. Un árbol AVL se encuentra desbalanceado si las alturas de sus subárboles derecho e izquierdo se encuetran con fuera del factor de equilibrio que sería el interrvalo -1 a 1, para solucionar un desequilibrio en el árbol se deben realizar ciertas rotaciones de los nodos llamadas rotación simple y rotación doble hasta llegar a una altura definida en el intervalo.

Los desbalances se dán al insertar un nodo o eleminar uno por lo que cada vez que se ejecutan estas operaciones se debe revisar la altura de los subárboles y arreglas los desbalances existentes.
# Árbol Splay
Un árbol splay sigue los mismos principios de un árbol bst con la diferencia de qué el árbol splay consta de rotaciones llamadas zig-left o zig-right, estas rotaciones existen ya que una de las reglas de los árboles splay es que todo nodo consultado o insertado debe rotarce hasta ser la raíz del árbol. Si se elimina un nodo, su padre se convertirá en la raíz del árbol.


# Árbol B-tree
Este tipo de árbol es el que más varia con respecto al árbol Bst ya que en este los nodos no solo contienen un elemento. Los árboles B están compuestos por nodos que contienen múltiples "hijos" y multiples datos almacenados. La cantidad de hijos las define el grado del árbol, por ejemplo si tenemos un árbol que es de grado 3 significa que cada nodo puede contener como máximo tres hijos y como mínimo un hijo, el total de datos almacenados por nodo será de el grado menos uno, en este caso serían 2 datos por nodo máximo.

Si un nodo se llegará a exceder de su capacidad se dividirá para poder cumplir el orden del árbol, ya sea creando un nuevo nodo padre para las dos partes divididas o llenando hijos de los nodos cercanos.