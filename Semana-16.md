# 06/11  
### Algoritmo Warshall  
Calcula la matriz de caminos P de un grafo G de n vertices, representado por su matriz de adyacencia A. Define una secuencia de matrices nxn P_0, P_1... P_n  

P_0[i,j] = { Comunicación entre v_i y v_j ? 1 : 0  

P_1[i,j] = { Comunicación entre v_i y v_j si se incluye el vertice v_1 ? 1 : 0  

P_n[i,j] = { Comunicación entre v_i y v_j si se incluyen los vertices v_1 ... v_n ? 1 : 0  

### Minimal Spanning Tree  
En un grafo no dirigido se usa para modelar relaciones simetricas entre los vertices del grafo. Cualquier arista /v,w) de un grafo no dirigido es la misma arista de (w,v)  
Una tarea comun es determinar si hay comunicacion entre cualquier par de nodos ...  

Condiciones para un árbol de expansión mínima:  
* Si tiene n vertices, debe tener n-1 aristas  
* Debe existir una única ruta entre cualquier par de vertices  
* Si se agrega una arista, resultaría en un ciclo  

Si todos los vertices en el grafo están en el árbol, se tiene un grafo conectado.  

Como obtener el árbol de expansión mínima:  
* Prim  
* Kruskal  

#### Prim  
![alt-text](https://upload.wikimedia.org/wikipedia/en/3/33/Prim-algorithm-animation-2.gif "Fuente: https://upload.wikimedia.org/wikipedia/en/3/33/Prim-algorithm-animation-2.gif")
#### Kruskal
![alt-text](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/MST_kruskal_en.gif/450px-MST_kruskal_en.gif "Fuente: https://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/MST_kruskal_en.gif/450px-MST_kruskal_en.gif")  

> Actividad 4

# 10/11  

> Quiz 10  
Pizza  
Bitacora de Experiencias