La eficiencia de los algoritmos se mide en términos de notación Big O (O grande), que describe cómo el tiempo de ejecución o el uso de memoria de un algoritmo crece a medida que aumenta el tamaño de la entrada (n).

Aquí están algunas de las complejidades más comunes de menor a mayor eficiencia:

🔹 Complejidades Comunes en Notación Big O
O(1) - Constante:

El tiempo de ejecución no cambia sin importar el tamaño de la entrada.
Ejemplo: Acceder a un elemento en un array por índice (arr[i]).
O(log n) - Logarítmica:

Crece lentamente cuando n aumenta.
Ejemplo: Búsqueda binaria.
O(n) - Lineal:

El tiempo de ejecución crece proporcionalmente con la entrada.
Ejemplo: Recorrer un array con un solo for.
O(n log n) - Lineal-Logarítmica:

Más eficiente que O(n²), pero menos que O(n).
Ejemplo: Algoritmos de ordenación eficientes como Merge Sort o Quick Sort (en el mejor caso).
O(n²) - Cuadrática:

El tiempo crece como el cuadrado del tamaño de la entrada.
Ejemplo: Algoritmos de ordenación simples como Bubble Sort o selección anidada.
O(2ⁿ) - Exponencial:

Crece extremadamente rápido; ineficiente para grandes valores de n.
Ejemplo: Algoritmos de fuerza bruta como la resolución de la Torres de Hanói o algunas soluciones de programación dinámica.
O(n!) - Factorial:

Crece incluso más rápido que O(2ⁿ), completamente impráctico para valores altos de n.
Ejemplo: Algoritmos que generan todas las permutaciones de un conjunto.