# 23/10  

### Árboles de Expresión  
Una aplicación importante de los árboles binarios son los árboles de expresión. Una expresión es una secuencia de tokens (que siguen un conjunto de reglas). (Ej. Token == palabra clave en un lenguaje de programación)

Un árbol de expresión es un árbol binario con las siguientes propiedades:  
* Cada hoja es un operando  
* La raíz y los nodos internos son operadores  
* Cada subárbol es una subexpresión en los cuales la raíz es un operador  

Usados normalmente en compiladores para representar las expresiones de los lenguajes de programación en memoria  

Existen varias formas de recorrer un árbol: inorder, preorder, postorder  

# 25/10  
>Quiz 9 : Heap, árboles B, árboles de expresión
## Estructuras de datos generales  
### Grafos  
Posibles aplicaciones:  
* Sociología  
* Química  
* Geografía  
* Ingeniería Eléctrica  
* Ingeniería Industrial  

Conceptos:  
Un grafo G agrupa física o conceptualmente entidades. Un grafo está compuesto de:  
* **Vértices**: Nodos o puntos que representan a las entidades  
* **Aristas**: Líneas o arcos que representan las relaciones entre los nodos  
Un grafo se denota como G = {V, A} , donde V son los vértices y A el conjunto de las relaciones  

![alt-text](https://i2.wp.com/algorithms.tutorialhorizon.com/files/2015/02/Directed-and-Undirected-Graph.png "Figura 1. Grafos dirigos y no dirigidos (Fuente: https://i2.wp.com/algorithms.tutorialhorizon.com/files/2015/02/Directed-and-Undirected-Graph.png)")  

Cuando se tiene una relación entre 2 nodos (Ej. Fig 1 1-3), se dice que dichos nodos son adyacentes. Una arista puede tener un **peso** asociado denotando una magnitud asociada a la relación; grafos en donde las aristas tienen peso se llaman (weighted graphs).  

En un grafo no dirigido, el grado de un vertice v es la cantidad de aristas que contienen a v. En un grafo dirigido, se tiene un grado de input (indegree) y un grado de output (outdegree), que se refiere a cuales aristas llegan al vertice y cuales salen, respectivamente.  

Una ruta P = (V_0, V_1, V_n) es un conjunto de vertices que forma una ruta que va desde V_0 hasta V_n, V_0 y V_n pueden ser el mismo vertice, Si todos los vertices de la ruta entre V_0 y V_n son diferentes, la ruta se llama **ruta simple**. 
 
Un ciclo es una ruta simple que inicia y termina en un mismo nodo. Un grafo en el cual no hay no existen ciclos se denomina grafo dirigido aciclico (**DAG**).  

Un grafo **conectado** es un grato en donde existe una ruta entre cualquier par de grafos, un grafo **fuertemente conectado** si el grafo es conectado y dirigido.  

Los grafos se pueden implementar de dos maneras:  
* Utilizando matrices de adyacencia (arreglos bidimensionales)  
* Utilizando listas de adyacencia (enlazadas)  
Si el grafo es denso (muchas aristas), es mejor utilizar una matriz de adyacencia, de lo contrario, es mejor utilizar una lista enlazada.  

#### Matríz de Adyacencia  
Siendo G = {V, A} donde V = {V_0, V_1, V_n} y A = {(V_i,V_j)}. Los nodos pueden representarse en una matriz de adyacencia A. Cada elemento de a_ij puede tomar uno de los siguientes valores:  
* 0 si (V_i, V_j) no existe 
* 1 si (V_i, V_j) existe  

|Tabla|1|.|MATRIZ|DE|ADYACENCIA|
|:-:|:-:|:-:|:-:|:-:|:-:|
|(V)|D|F|K|L|R|
|D|0|1|1|0|0|
|F|1|0|1|0|0|
|K|0|0|0|0|0|
|L|0|1|1|0|0|
|R|1|0|0|0|0|  

Si un grafo es (weighted), se anota el peso  

#### Lista de Adyacencia  
![alt-text](https://www.kodefork.com/media/uploads/articles/2019/06/23/graph-ajacency-list-cpp.jpg "Lista de Adyacencia (Fuente: https://www.kodefork.com/media/uploads/articles/2019/06/23/graph-ajacency-list-cpp.jpg)")

##### Recorrer un grafo  
Para recorrer un grafo, se deben **visitar** todos los nodos alcanzables a partir de un nodo en específico  

## Algoritmos de recorrido  
### Breadth-First  
Utiliza una estructura de datos FIFO que almacena los vertices 

|Queue|Visited|
|:-:|:-:|
|D||
|BC|D|
|CH|B|
|HR|C|
|RAT|H|
|AT|R|
|T|A|
||T|

### Depth-First  
Se utiliza una estructura de datos LIFO  

|Stack|Visited|
|:-:|:-:|
|D||
|BC|D|
|BR|C|
|BH|R|
|BAT|H|
|BA|T|
|B|A|
||B|  

## Algoritmos de ruta más corta  
Uno de los problemas más comunes en los grafos es determinar la ruta más corta entre 2 nodos; para este tipo de problema se considera un grafo (weighted)  

### Dijkstra - Edsger Dijkstra  
Encuentra la ruta más corta de un **nodo específico a cualquier otro**  
El algoritmo de Dijkstra es un algoritmo voráz que selecciona la mejor solución en cada paso (con la información que cuenta en el momento)  
