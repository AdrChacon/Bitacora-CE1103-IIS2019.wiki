# 09/10 
Eliminar: Es la operación más compleja. Cuando se elimina un nodo, hay que considerar 3 posibles escenarios: el nodo a eliminar es una hoja, el nodo a eliminar tiene un hijo ó el nodo a eliminar tiene 2 hijos. 

1. Eliminar una hoja: Simplemente se elimina la referencia al nodo  
2. Eliminar un nodo con un hijo: El nodo hijo del nodo que se quiere eliminar debe "reemplazar" a este nodo  
3. Eliminar un nodo con dos hijos: El nodo eliminado se debe reemplazar con el nodo más pequeño que esté en el subarbol derecho o con el más grande que esté en el subarbol izquierdo

||||Binary Search Tree||||
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
||||50||||
||20||||80||
|10||30||70||90|


## Arból AVL  
Es un árbol binario de búsqueda con una condición de balanceo que permite mantener un mismo nivel en ambos lados del árbol  
![alt-text](https://upload.wikimedia.org/wikipedia/commons/f/fd/AVL_Tree_Example.gif "Árbol AVL (Fuente: https://en.wikipedia.org/wiki/AVL_tree)")  
Para calcular el factor de balanceo del árbol AVL se debe tomar la altura del arbol derecho menos altura del arbol izquierdo  
##### Operaciones:  
1. Insertar: Insertar un nodo puede resultar en una violación de la condición AVL, si esto pasa, se debe ejecutar una rotación. Después de una inserción, **solo** los nodos que estan en la ruta del punto de inserción hasta la raíz pueden tener su factor de balanceo alterado. 
El nuevo nodo es agregado al igual que un árbol binario de búsqueda, todos y solo los nodos visitados en la ruta de la inserción deben recalcular su factor de balanceo.  
Casos:  
a.  
b.  
c.  
d.  

# 11/10 
### Inserción:  
Casos:  
1. Insertar un nodo en el hijo izquierdo del hijo izquierdo de A 
2. Insertar en el hijo derecho del hijo izquierdo de A 
3. Insertar en el hijo izquierdo del hijo derecho de A 
4. Insertar en el hijo derecho del hijo derecho de A 

Rotaciones: 
* Left-Left 
* Right-Right 
* Left-Right 
```java
n1.right = n2.left;  
n2.left = n1;  
n.left = n2.right;  
n2.right = n;  
n = n2;
```
* Right-Left

## Árbol Splay 
Un árbol splay es una implementación más eficiente de un arbol binario de busqueda. Es un árbol especial que se enfoca en reducir el tiempo de acceso. 

Cuando se visita un nodo, el árbol splay se reorganiza de manera que ese nodo pase a ser la raíz, de esta forma los elementos que se utilizar con más frecuencia se encuentran en la raíz del árbol; en este tipo de árbol no existe altura ni condición de balanceo.  

Rotaciones:  
* Zig  
Siendo X un nodo que no sea la raíz de la ruta accesada que se quiere rotar y si ese X es hijo de la raíz, simplemente se mueve X hacia la raíz (AVL rotación simple)
* Zag 
* Zig-Zag  
Involucra un nodo padre de X que es P y un nodo abuelo que es G; X debe ser un hijo derecho y P un hijo izquierdo (AVL rotación doble)
* Zig-Zig  
En estos casos, se tienen los nodos P & X 

Operaciones:  
Insertion: Cuando se inserta un nuevo elemento, se hace un splay; el nuevo nodo pasa a ser raíz (por medio de rotaciones)  
Find:  El último nodo visitado pasa a ser la raíz  
FindMin & FindMax: Cuando se encuentra lo que se busca, ese mínimo/máximo pasa a ser la raíz  
DeleteMin & DeleteMax  
Remove: Acceder al nodo que se quiere eliminar -> se lleva a la raíz -> se elimina la raíz (quedan 2 árboles (el árbol L y el árbol R)) -> encontrar el elemento más grande en L usando DeleteMax -> dejando a la raíz de L sin hijo izquierdo -> hacer R el hijo izquierdo de la raíz de L  


