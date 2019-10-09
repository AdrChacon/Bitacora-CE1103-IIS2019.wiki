# 10/02  
## Estructuras de Datos Jerarquicas  

Arbol: Estructura fundamental de almacenamiento de datos. Combina las ventajas de los arreglos y de las listas enlazadas (Buscas rápidas y inserción-eliminación rápidas, respectivamente)  

Un árbol consiste en nodos y aristas.  
Nodos: Almacenan datos y referencias a otros nodos  
Un árbol es una especialización de grafos  
Los arboles son pequeños en el tope y grandes en la base. Ejemplos de árboles:  
* Binarios
* Heap
* AVL
* Splay
* B, B+, B*
* Expresión
* N-arios  

En un árbol solo existe una ruta entre un par de nodos  

Los árboles se utilizan en sistemas de archivos, permite organizar información para facilitar la búsqueda. En las bases de datos, la información se almacena utilizando arboles B o cualquiera de sus variaciones.  

Terminología: 
* **Recorrer un arbol es ir de un nodo a otro nodo**, los nodos que permiten ir de un nodo se conocen como **ruta**  
* El tope de un árbol se conoce como **raíz**, un árbol solo puede tener 1 raíz  
* Cualquier nodo (excepto la raíz) tienen una única arista que va hacia arriba; **un nódo tiene un único padre**  
* Cualquier nodo puede tener 1 o más lineas hacia abajo (O ningúna), estos son los nodos **hijos**; cuando un nódo NO tiene hijos, se conoce como **hoja**  
* Cualquier nodo puede considerarse la raíz de un **subarbol**  
* Los nodos que tienen el mismo padre se llaman **hermanos**  
* El **largo** de una ruta es la cantidad de aristas que hay en dicha ruta. Hay una ruta de largo 0 que va de un nodo hacia sí mismo  
* La **profundidad** de un nodo es el largo de la ruta **única** que va **desde la raíz hacia cualquier nodo**; la profundidad de la raíz siempre es 0  
* La **altura** de un nodo es largo de la ruta más largo hacia una hoja  
* Un nodo es **visitado** cuando un programa llega a un nodo y realice una operación en dicho nodo  
* Para **recorrer** un arbol se debe visitar **TODOS** sus nodos  

### Arboles binarios  
¿Qué es? - Es un árbol en el que cada nodo que tiene como máximo 2 hijos (Que se denominarán **hijo izquierdo** e **hijo derecho**)  
Si para todos los nodos del arbol el hijo izquierdo es menor que el padre y el hijo derecho es mayor que el padre, se tiene un **árbol binario de búsqueda**

Dependiendo del orden en el que se hagan las inserciones en un árbol binario, el árbol se puede volver desbalanceado  

### Arboles binarios de búsqueda  
Son arboles que se pueden implementar utilizando arreglos y utilizando estructuras de memoria dinamica como listas enlazadas. La manera más comun de implementarlo es con memoria dinamica  

##### Operaciones:  
Contains: Retorna verdadero si el arbol contiene un nodo con elemento que se busca y falso si no; si el arbol está vacío, simplemente se retorna falso o se llama a la misma función de forma recursiva

findMin/findMax: retorna el menor nodo a la izquierda (findMin) o el mayor nodo a la derecha (findMax) del árbol  

Insert: Para insertar un elemento, hay que reccorrer el arbol como en la operacion contiene, si el elemento ya existe, no se hace nada, de lo contrario se inserta el elemento en el ultimo espacio disponible de la ruta que se esta recorriendo