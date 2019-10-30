# 30/10  

### Algoritmo de Floyd  

El algoritmo de Floyd representa al grafo como una matriz con pesos, cada arco (v_i, v_j) tiene un peso C_ij  

D_0[i,j] = { c_ij peso del arco entre vértice_i a vértice_j || infinito si no hay un arco  

D_1[i,j] = minimo(D_0[i,j],D_0[i,1]+D_0[1,j])  

D_2[i,j] = minimo(D_1[i,j],D1[i,2]+D1[2,j])  


Q_0[i,j] = { 0 si (i = j) o D_ij = infinito || i en cualquier otro caso  

Q_n[i,j] = { Q_n-1[i,j] si D_n-1[i,j] <= D_n-1[i,n]+D_n-1[n,j] || 

