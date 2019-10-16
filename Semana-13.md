# 16/10 
## Heap 
Árboles especializados para implementar colas de prioridad.  
¿Porqué escoger Heap sobre arreglos o listas?: Inserciones rápidas 

Condiciones del árbol heap: 
* Completo 
* Implementado como arreglo 
* Debe cumplir la condición heap  

#### Completo: 
No hay ningún espacio vacío entre el primer nodo y el último. 

#### Implementado en arreglos:  
El árbol se implementa en arreglos


#### Condición Heap:  
**Todos** los nodos abajo del nodo padre son menores al nodo padre. (Nodo padre de cualquier nodo: (k-1)/2, k siendo la posición del nodo. Hijo izquierdo: (Kx2)+1 . Hijo derecho: (Kx2)+2 .)  

### Operaciones 
#### Remover: 
* Remover la raíz 
* Mover el último nodo a la raíz 
* Hacer swaps hacia abajo hasta que se cumpla la condición del Heap  

#### Inserción: 
* Insertar el nuevo nodo en la primera posición disponible 
* Si al insertar el nuevo nodo se incumple la condición heap 
* Hacer swaps hacia arriba hasta que se cumpla la condición heap 

## Árboles N-arios 
Un árbol en el que cada nodo puede tener una cantidad n de hijos. Más dificil de implementar. Tambien llamados arboles no-binarios, generales o k-arios.  

## Árboles B  
Se implementa utilizando la memoria de almacenamiento externo. Tiene más capacidad de almacenamiento, pero el acceso a los elementos es más lento. La estructura de datos debe ser optimizada para reducir la cantidad de operaciones en disco o hacer el acceso lo más rápido posible.  

> Actividad #3