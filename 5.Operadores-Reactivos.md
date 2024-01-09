Los operadores son funciones que permiten transformar, combinar o filtrar los flujos de datos asíncronos (secuencias, Observables, Futures, etc.) de manera declarativa, como si fueran colecciones síncronas habituales.

Algunos operadores comunes son:

map: Aplica una función de transformación a cada elemento del flujo. Por ejemplo, para parsear strings a enteros.
filter: Filtra el flujo descartando elementos que no cumplan un criterio. Por ejemplo, para quedarse solo con números pares.
reduce: Combina todos los elementos del flujo en un único valor. Por ejemplo, para obtener la suma total o el promedio.
flatMap: Mapea cada elemento a otro flujo, y los concatena. Sirve para trabajar con flujos de flujos.
La ventaja es que se pueden encadenar varios operadores formando una especie de "pipeline" de transformación de datos de manera concisa y declarativa, sin necesidad de manejar explícitamente la asincronía.

Esto simplifica mucho la programación de flujos complejos en comparación con callbacks o promesas tradicionales. Además, los operadores se pueden reutilizar fácilmente encapsulando lógica común.