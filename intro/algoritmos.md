### Algoritmos

Llamamos programa o software a un conjuntos de instrucciones de computador diseñados para resolver problemas. 

Un tipo de dato es un conjunto de valores y operaciones asociadas a esos valores. Los tipos de datos más simples son los **tipos de datos primitivos** o atómicos porque no se construyen a partir de otros tipos y son entidades únicas no descomponibles en otros. Se definen 
por un conjunto de valores y un conjunto de operaciones que actúan sobre esos valores.

* Numéricos (Enteros , coma flotante )
* Carácter . códigos de carácter más utilizados son EBCDIC, ASCII (el más extendido), Unicode. En Java, el tipo char se representa como un valor de 16 bits.
* Lógico (boolean)

**[Estructura de datos](https://github.com/arturisimo/opos/blob/master/temario/desarrollo/tad.md)**

Los **datos compuestos** o estructurados que se componen de tipos de datos previamente definitivos.  Una estructura de datos ED es una colección de datos  que pueden ser caracterizados por su organización y las operaciones que se definen en ella. 


**Codificación de caracteres**

* ASCII (American Standard Code for Information Interchange) utiliza 7 bits para representar los caracteres, aunque inicialmente empleaba un bit adicional (bit de paridad) que se usaba para detectar errores en la transmisión. 

* ISO/IEC 8859 es un conjunto ISO y la IEC estándar de 8 bits para codificaciones de caracteres 


**[Lenguaje de programación](https://github.com/arturisimo/opos/tree/master/temario/desarrollo/lenguajes)**




Un algoritmo  es conjunto ordenado de instrucciones utilizadas para resolver un problema específico. Un programa de computadora es una representación concreta de un algoritmo en un lenguaje de programación. 

La eficiencia de un algoritmo mide la capacidad de alcanzar la solución al problema en el tiempo más corto posible o utilizando la cantidad más pequeña posible de recursos físicos y que sea compatible con su exactitud o corrección. Para ello se hace un análisis de algoritmos o algoritmia.

La eficiencia se evalua en función de elementos procesados: f (n) = eficiencia Las eficiencias de los diferentes bucles son: 

* Bucle lineal: f (n) = n 	 
* Bucle logarítmico: f (n) = log n 
* Bucle logarítmico lineal:  f (n) = n * log n 		 
* Bucle cuadrático dependiente: f (n) = n(n+1)/2	 
* Bucle cuadrático dependiente: f (n) = n^2	 
* Bucle cúbico:	 f (n) =  n^2 

**Algoritmos recursivos**

La recursividad es aquella propiedad que posee un método por la cual puede llamarse a sí mismo. La iteración utiliza explícitamente una estructura repetitiva mientras que la recursión consigue la repetición mediante llamadas repetidas al método. Una solución recursiva es menos eficiente  que una iterativa

## Algoritmos de ordenación

Podemos distinguir la ordenación de arrays y la ordenación de archivos. También se denominan 
respectivamente ordenación interna ya que se almacena en la memoria interna y ordenación externa por usar un dispositivo de almacenamiento externo. 

Método de intercambio o burbuja 
Comparar pares de elementos adyacentes entre sí e ir intercambiándolos hasta que queden 
ordenados. El elemento más pesado va flotando como una burbuja, en cada iteración, porque hacen falta varias. En cada una de ellas el elemento más pesado que quede por colocar quedará en la última posición, en la penúltima, etc. Hacen falta: 
• n-1 iteraciones 

Método de inserción o método de la baraja. 
Consiste en insertar un elemento en el vector en una parte ya ordenada de 
éste y comenzar de nuevo con los elementos restantes. El método se basa en comparaciones y 
desplazamientos sucesivos. Para mejorarlo se recurre a la búsqueda binaria en la parte ordenada en lugar de la búsqueda secuencial. 

Método de selección 
Es un algoritmo de ordenación inestable. Los algoritmos inestables pueden cambiar el orden 
relativo de dos elementos que tengan la misma clave de ordenación, mientras que los estables no lo hacen. 
Su funcionamiento es el siguiente: 
1. Buscar el mínimo elemento de la lista 
2. Intercambiarlo con el primero 
3. Buscar el mínimo del resto de la lista

Método de casilleros o cubos (Bucket Sort) 
Se trata de reducir previamente el número de elementos a ordenar, pasándolos a cubos, que son contenedores de elementos que cumplen algún criterio. Los criterios son excluyentes para que ninguno tenga la posibilidad de ir a dos cubos. Y luego en cada cubo se aplica otro algoritmo de ordenación. 

Método de Mezcla (Merge Sort) 
Se lo considera de ordenamiento externo, dedicado a grandes cantidades de información como el almacenamiento persistente. Está basado en la técnica de divide y vencerás. Funciona de la 
siguiente manera: 
1. Dividir una lista desordenada en dos trozos de aproximadamente la mitad del tamaño. 
2. Ordenar cada lista, recursivamente 
3. Mezclar las dos sublistas 

Método de montículos (Heap Sort) 
Un montículo es una estructura de datos de tipo árbol con información perteneciente a un conjunto ordenado. Puede ser máximo o mínimo, de manera que o bien se sabe que el padre tiene siempre un valor mayor que los hijos o se sabe que el padre tiene un valor menor que los hijos. Así, el algoritmo consiste en ordenar todos los elementos en un montículo y luego ir extrayéndolos en orden. 

Quicksort 
Pasos: 
1. Elegir un elemento de la lista a ordenar, al que llamaremos pivote. 
2. Posicionar el resto de elementos de la lista, de manera que todos los elementos menores que él queden a un lado y los mayores al otro. 
3. Repetir este proceso para cada sublista. 
La principal optimización por tanto se centra en la elección del pivote. 

Algoritmos de búsqueda 

Búsqueda binaria 

Si sabemos que el vector está previamente ordenado. Se compara el valor a buscar, con una 
posición, normalmente en el centro, y nos centramos en el trozo en el que estará el elemento.

Preguntas

4) El algoritmo de clasificación por intercambio directo tiene una eficiencia : 

* a) Logarítmica.
* b) Lineal.
* c) Cuadrática
* d) Exponencial.

5) El algoritmo de ordenación que consiste en comparar pares de elementos adyacentes e intercambiarlos entres si (si es necesario) hasta que todo el conjunto esté ordenado, es conocido como: 

* a) Algoritmo de ordenación por montículos.
* b) Algoritmo de ordenación shell.
* c) Algoritmo de ordenación quicksort.
*d) Algoritmo de ordenación de la burbuja

La codificación de Huffman se utiliza como: 

* a) Algoritmo de detección de errores. 
* b) Algoritmo de compresión de datos. 
* c) Algoritmo de detección y corrección de errores. 
* d) Algoritmo de muestreo de señales.

Se desea buscar un registro en un fichero. ¿Cuál de los siguientes sistemas producirá con mayor frecuencia el mejor rendimiento?

* a) Transformación de claves (hashing)
* b) Busqueda binaria o dicotómica
* b) Busqueda secuencial
* d) Busqueda polinomial inversa

23. ¿Cuál de los siguientes algoritmos de ordenación consiste en recorrer la lista comparando y ordenando los elementos adyacentes de dos en dos? 

* a) Burbuja (BubbleSort). 
* b) Selección. 
* c) Inserción. 
* d) Rápido (QuickSort). 

24. En teoría de colas, el modelo de disciplina de cola denominado RSS se refiere a que: 

* a) Se atiende primero al cliente que antes haya llegado. 
* b) Selecciona a los clientes de manera aleatoria, de acuerdo a algún procedimiento de prioridad o a algún otro orden. 
* c) Sirve a los clientes igualmente, se reparte un espacio de tiempo a cada cliente. 
* d) Se atiende primero al cliente que ha llegado el último. 

25. Empleando el algoritmo más simple de la burbuja (Bubble Sort), en caso de querer ordenar un array de 10 elementos, ¿cuántas pasadas sería necesario realizar? 

* a) 10 
* b) 5 
* c) 11 
* d) 9