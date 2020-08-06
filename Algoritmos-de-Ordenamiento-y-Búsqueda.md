Actividad: Ver vídeos de  Youtube (bailarines) y explicar los algoritmos.


## Algoritmo
		Secuencia de pasos para resolver un problema: Finito,Estructurado,Con entradas y salidas,No ambiguo,Solución.

- Elementos que afectan: Tamaño de hardware, Sistema operativo y Compilador, Tamaño del dato.


- Complejidad están dadas por: tiempo y espacio.

## Modelos para realizar análisis de algoritmos:

- Empírico (Benchmark): Comparar algoritmos y compararlos en ambientes iguales. 
- Simulación: Definir casos de prueba y analizar sus output.
- Analitico: Análisis matematico en tiempo y espacio.

Tiempo:- Cuantas operaciones se hacen por ciclos.
	- Cuántos ciclos se necesitan para una instrucción.
	- Cuantas instrucciones elementales está ejecutando ese algoritmo(lógicas y aritméticas, jumps, acceso a una estructura).

# Algoritmos de ordenamiento:
BigO=Notación asintótica: O(n),O(n^2)  ejm: n(n-1)/2 = n^2-n/2

# Tipos de Algoritmos:

# BubbleSort: 
Compara el elemento seleccionado de la lista con el siguiente de la lista y si es menor hace swap  y así avanza a través de la lista.

# SelectionSort: 
Selecciona un elemento de la lista y lo intercambia por el elemento menor de los que se encuentran delante de él.

# InsertSort:
Toma un elemento y lo compara con los elementos anteriores a él , realiza swaps hasta que queda entre un elemento mayor y uno menor a el.

# ShellSort:
Requiere O(n2) comparaciones e intercambios en el peor de  los casos,Selecciona 2 elementos separados por una cantidad de elementos que depende de la cantidad de elementos existan en la lista , luego lo s compar ay hace swap si es necesario, así con cada elemento, después acorta la distancia entre los elementos entre 2.


# MergeSort: 
Divide los elementos en subgrupos y luego compara los elementos de cada subgrupo para unirlos de nuevo en subgrupos ordenados que a su vez se vuelven a comparar y a unir.

# Radix Sort: 
Observa los números como una composición numérica y los descompone según su base.,trabaja con un arreglo de 10 posiciones complejidad O(Nlog2N)(utiliza el doble de memoria que el quicksort).

# QuickSort: 
El más rápido y utilizado,Crea subarreglos que se llama recursivamente a la misma función.(pivot = indicepequeño+((delta índice)//2)),apuntador mas pequeño y uno al mas grande complejidad O(nlog2n).


# Algoritmos de Búsqueda:
(Solo funcionan en estructuras ordenadas)
## Binaria (estructura Ordenada): 
Complejidad  Olog(n) se posicione en la mitad de la lista evalúa si el elemento es menor o mayor dependiendo del resultado evalúa la parte izquierda o derecha de la lista y realiza el mismo procedimiento.

## Interpolación: Modificación para tratar de encontrar un mejor Midle 
 formula: (low+(number-array[low])*(high-low))/(array[high]-array[low]);

## Hash
        - (estructura con una función matemática para mapear un conjunto grande de datos en un conjunto más pequeño utilizando un conjunto de llaves )
	- Función identidad
	- Modular Arithmetic: Llave mod num primo
	- Mid-SquareMetod: llave^2 (tomamos cierto número de la elevación)
	- Truncation: Selecciona ciertos números de la llave:
	- Folding:Divide la llave en partes y aplica diferentes operaciones aritméticas
* Problema de hash= Colisiones.

