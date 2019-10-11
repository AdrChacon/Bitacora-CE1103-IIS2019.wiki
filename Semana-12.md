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
* Right-Left

