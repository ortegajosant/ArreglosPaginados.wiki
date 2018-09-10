## Bienvenidos a la documentación de Arreglos Paginados!

## Introducción:
El proyecto de arreglos paginados consiste en realizar el ordenamiento de un archivo con una gran cantidad de números enteros, estos están completamente desordenados y son archivos con diferentes cantidades que van desde los 1kB hasta los 36 kB. El ordenamiento se realiza por medio de los algoritmos QuickSort, SelectionSort e InsertionSort.

## Breve descripción del Problema
Ordenar una gran cantidad de números separados por comas ubicados en un archivo de texto, utilizando QuickSort, Insertion Sort y Selection Sort, el usuario solo cuenta con 12kB de memoria y solo podrá almacenar 6 páginas de 1kB (256 enteros).

## Explicación de la solución
Se extraen los números del archivo .txt descrito por el usuario y se escriben en un archivo binario con el que será más fácil acceder a los bloques de enteros con los que se se trabajará para realizar la paginación.

### Diagrama de clases:
![imagen1](https://github.com/ortegajosant/ArreglosPaginados/blob/master/Images/diagrama.png?raw=true)
## Problemas encontrados:
* Adaptar el algoritmo de paginación con la solicitud de páginas en el PagedArray.
* Escribir de nuevo el bloque de números en el archivo binario para la sustitución.

## Soluciones:
* Para la implementación del algoritmo de paginación se utilizó el algoritmo LRU. Adaptado a la clase PagedArray.
* Se escriben archivos binarios donde se guardan las páginas con los numeros enteros.

## Concusión:
* Se logró realizar la paginación.
* Se puede sobrecargar el operador de indexación para que funcione en la clase PagedArray.
 
## Bibliografía:
http://www.cplusplus.com/reference/cstdio/fwrite/
http://www.cplusplus.com/reference/cstdio/fopen/
http://www.cplusplus.com/reference/cstdio/fread/
