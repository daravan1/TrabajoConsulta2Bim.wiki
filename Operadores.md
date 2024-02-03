# Definición
Los operadores en la programación reativa son funciones o métodos que se aplican a secuencias de eventos (como los emitidos por un Observable) para transformar, filtrar, combinar o manipular esos eventos de alguna manera. 

## Map

Nos permite transformar o extraer lo que emite el observable en algo diferente, manteniendo la estructura del flujo original. map es uno de los operadores más comunes y poderosos en RxJS, y se utiliza ampliamente para realizar transformaciones en los datos emitidos por un observable.

![Map](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/9b6ba282-552f-49e3-9fb3-fa679c733f8f)

## Filter

El operador filter es una función de filtrado que se utiliza para emitir solo aquellos elementos de un flujo de datos observable que cumplan con una condición especificada. En otras palabras, filter permite seleccionar elementos de un observable que satisfagan una condición dada y descartar aquellos que no la cumplan.

![Filter](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/d9d20a66-99fc-4cb0-8aff-3d149c429a8a)

## Tap

El operador tap es un operador de utilidad que permite realizar acciones secundarias o efectos secundarios en los elementos que fluyen a través de un flujo de datos observable, sin afectar la emisión o transformación de los elementos en sí. Es una herramienta poderosa para depurar, registrar o ejecutar lógica adicional en un flujo de datos observable sin modificar su comportamiento.

![Tap](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/6711c989-cb29-4c8d-bae4-40b16c2c6a15)

## Reduce

El operador reduce es un operador de transformación que permite reducir una secuencia de valores en un solo valor, Este operador recibe una función de acumulación como argumento y aplica dicha función a los valores emitidos por la secuencia de entrada.

![Reduce](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/464ddcce-d0d3-43d1-9619-8b46362321b7)


## Scan

El operador scan es un operador de transformación que es similar al operador reduce, pero en lugar de emitir un solo valor al final de la secuencia, emite un valor acumulado en cada paso de la secuencia.

![Scan](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/463cfd7c-af8a-404e-94b9-dffcf235e460)


## Take

El operador take permite emitir los primero n valores emitidos por la secuencia de entrada. Una vez que se han emitido n valores, la secuencia se completa automáticamente y se detiene.

![Take](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/8bdedb2c-2435-437d-b393-60bd044c3da7)

## Pipe

es una utilidad que permite aplicar una secuencia de operadores a un Observable. Esto permite realizar operaciones complejas sobre los datos de un Observable de forma sencilla y legible.
