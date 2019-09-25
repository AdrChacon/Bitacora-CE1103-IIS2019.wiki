# 25/09  

### RadixSort  
Complejidad: O(NLog_2N)

Igual que el QuickSort, su complejidad es O(NLog_2N) pero utiliza el doble de memoria que el QuickSort.  

### QuickSort  
Es el más popular que existe y es, en la mayoría de las situaciones, el más rápido.  

Complejidad: O(NLog_2N)  

## Algoritmos de búsqueda  

### Búsqueda binaria  
La busqueda binaria asume que se trabaja sobre una estructura ordenada.  

Se compara el elemento con la mitad de la estructura, si el elemento es mayor o menor que la mitad, se trabaja con la derecha o la izquierda de la estructura, respectivamente.  

Complejidad: O(LogN)  

### Búsqueda por interpolación  
Es una modificación de la búsqueda binaria, este algoritmo trata de encontrar una mejor posición para que sea el "middle"  

Complejidad: O(N)

`
middle = low + ((number - array[low]) * (high - low)) / (array[high] - array[low])
`

### Hash Search  
Es una estructura que tiene una función a traves de la cual puede "mapear" un conjunto de datos, en un conjunto más pequeño.  
Convierte llaves en índices   

Successive substraction method   
Arithmetic method
Mid Square method  
Truncation method  
Folding method  

Problemas:  
Colisiones  

> Preview: Arboles