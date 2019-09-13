# 11/09  
> Revisión de quiz #4  

### Pilas  
Es una estructura que permite acceder a un solo item en dicha estructura, especificamente el último item que fue ingresado  

LIFO (Last In First Out)  

Se utilizan en:
* Procesadores 
* Compiladores 

Operaciones: 
* Pop (Sacar el último elemento en la pila y verlo) 
* Push (Agregar un nuevo elemento a la pila)
* Peek (Ver un elemento en la pila)
Ejemplo:  
>49, 27, 14, 3, 92, 64  
> 1. Push(15)  
> 2. Push(7)  
> 3. Peek(92)  
> 4. Pop(7)  
> 5. Pop(92)  
> 6. Peek()  

> 1. 49,27,14,3,92,64,15   
> 2. 49,27,14,3,92,,64,15,7 
> 3. Error 
> 4. Error 
> 5. Error
> 6. Muestra el 15  

```java
class Stack{
  private LinkedList stackList;

  public void push(Object newElement){
       this.stackList.insertFirst(newElement);
  }
  public Object pop(){
      return this.stackList.deleteFirst();
  }
  public Object peek(){
      return this.stackList.getHead();
  }
}
```
### Colas  
Similar a las pilas pero trabaja con FIFO
FIFO (First In First Out)  

Se utilizan en:  
* Sistemas operativos  

Operaciones:  
* Enqueue: Agregar un nuevo elemento al final de la cola  
* Dequeue: Remover el primer elemento de una cola  
* Peek: Ver el primer elemento en la cola  

```java
class Queue{
  private LinkedList queueList;
  
  public void enqueue(Object newElement){
      this.queueList.insertLast(newElement);
  }
  public Object dequeue(){
      return this.queueList.deleteFirst();
  }
  public Object peek(){
      return this.queueList.getHead();
  }
}
```  

#### Colas de Prioridad  
Una estructura de datos más especializada que una pila o una cola. A diferencia de las colas, los elementos se ordenan según una llave, elementos que tengan prioridad siempre estarán al frente de la cola  

# 13/09  
Algoritmo: Conjunto de instrucciones precisas y finitas que al ejecutarse permiten solucionar un problema, no deben tener ambiguedad y deben ser efectivas.  
Factores que afectan el rendimiento de un algoritmo:  
* Tamaño del input  
* Capacidades de la maquina  

Cuando se quiere analizar algoritmos, se puede tomar 2 elementos:  
* Tiempo  
* Espacio  

Las 3 formas más estandares de analizar algoritmos:  
* Empírico: se comparan algoritmos, deben compararse en las mismas condiciones, más sencillo pero no da mucha información  
* Simulacional: se definen casos de pruebas y a partir de los resultados se analizan los algoritmos, más exacto pero es imposible definir TODOS los casos de prueba de un algoritmo  
* Analítico: ?   

(Contar cuantas ejecuciones elementales esta realizando un algoritmo?)  
Operaciones elementales: 
* A  
* B  
* C  
* D  
* E  
* F  

### Algoritmos de Ordenamiento  

¿Para que ordenar elementos en una estructura de datos? Para realizar busquedas sobre dicha estructura de forma más simple

> Actividad de selection sort  

#### Selection sort  
> (n-1)+(n-2)...+1  
n(n-1)/2  
n^2-n/2  
Big O = O(n^2)

