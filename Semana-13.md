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

# 18/10  

## Continuación - Árboles B  
Los árboles B son arboles de un orden m, con las siguientes propiedades:  
* Todas las hojas estan al mismo nivel  
* Todas las hojas internas. excepto la raíz, tienen como máximo m ramificaciones (no vacías) y como mínimo m/2 ramas  
* La cantidad de llaves que hay a lo interno de cada página debe coincidir con la cantidad de ramificaciones - 1. Es decir, si hay 7 ramificaciones, deberían haber 6 llaves a lo interno de la página. Las llaves dividen las ramificaciones de una forma similar a los árboles binarios de búsqueda (Izquierda < Padre. Derecha > Padre)  
* La raíz tiene un máximo de m ramificaciones pero puede tener menos que 2  

Un árbol B siempre está perfectamente balanceado. A los nodos se les llama páginas. El propósito de los árboles B es reducir la profundidad para reducir el acceso al disco. 

El órden del árbol debe coincidir con el tamaño de los bloques del disco (el órden depende del disco)  

Un árbol B crece hacia arriba

![alt-text](https://condor.depaul.edu/ichu/csc383/notes/notes7/B-Trees_files/tree1.png "Árbol B (Fuente: https://condor.depaul.edu/ichu/csc383/notes/notes7/btree.html)")  

#### Operaciones:  
* Insertar:  

Split: Separar nodos en mitades. La llave a la mitad sube a la página padre. Dicha ascención puede seguir hasta llegar a la raíz
![alt-text](https://condor.depaul.edu/ichu/csc383/notes/notes7/B-Trees_files/tree-search.gif "Buscar (Fuente: https://condor.depaul.edu/ichu/csc383/notes/notes7/btree.html)")
![alt-text](https://condor.depaul.edu/ichu/csc383/notes/notes7/B-Trees_files/tree-insert2.gif "Insertar (Fuente: https://condor.depaul.edu/ichu/csc383/notes/notes7/btree.html)")  

## Variaciones Árboles B  
### Árbol B+  
Es una variación del árbol B:
* Los datos se almacenan unicamente en las hojas  

### Árbol B*  
Otra variación de los árboles B:  
* Cada nodo excepto la raíz y las hojas tienen al menos (2m-1)/3 hijos  
* La raíz tiene al menos 2 y a lo sumo 2*[(2m-2)/3]+1 hijos  
* Cualquier nodo que no sea hoja con k hijos tiene k-1 llaves  

Ésta variación usa espacio más eficiente pero la inserción es más lenta