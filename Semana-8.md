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