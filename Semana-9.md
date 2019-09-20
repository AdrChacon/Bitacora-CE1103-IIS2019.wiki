# 18/09  
> Actividad de Selection Sort  
### Bubble Sort  
> Actividad de Bubble Sort  
Tiene el mismo grado de complejidad que Selection Sort  

### Insertion Sort  
> Actividad Insertion Sort  
Complejidad del mismo grado que Selection Sort y Bubble Sort  

_20/09 Preview: ShellSort, QuickSort, MergeSort, RadixSort_  

# 20/09  
> Ejercicios de algoritmos de ordenamiento  

### ShellSort  
Basado en InsertionSort, buena para estructuras de tamaño medio  

Pasos:  
1. Se define un h (Para efectos de curso, (cantidad de elementos)/2). 
2. Se compara el primer elemento con el elemento en posición h. 
3. Se compara primer elemento +1 con elemento en posición h+1.
4. h = h/2
5. Se compara el primer elemento con el elemento en posición h. 
6. Se compara primer elemento +1 con elemento en posición h+1.
7. h = h/2 
8. BubbleSort, pero si hay un _swap_, InsertionSort. 
9. Fin  

Hay varias formas de calcular h, complejidad depende de implementación (Ej: Cómo se calcula el h)  

### MergeSort  

Pasos: 
1. Se divide estructura a la mitad. 
2. Se dividen las mitades a la mitad. 
3. Se dividen las mitades de mitades en mitades hasta descomponerlos en unidades básicas. 
4. Una vez descompuestos, comparan pares y se ordenan. 
5. Se unen y se ordenan.