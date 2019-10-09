# 09/10 
Eliminar: Es la operación más compleja. Cuando se elimina un nodo, hay que considerar 3 posibles escenarios: el nodo a eliminar es una hoja, el nodo a eliminar tiene un hijo ó el nodo a eliminar tiene 2 hijos. 

1. Eliminar una hoja: Simplemente se elimina la referencia al nodo  
2. Eliminar un nodo con un hijo: El nodo hijo del nodo que se quiere eliminar debe "reemplazar" a este nodo  
3. Eliminar un nodo con dos hijos: El nodo eliminado se debe reemplazar con el nodo más pequeño que esté en el subarbol derecho o con el más grande que esté en el subarbol izquierdo

||||Binary Search Tree||||
|-|-|-|:-:|-|-|-|
||||50||||
||20||||80||
|10||30||70||90|
