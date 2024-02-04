## Implementacion de toolkit de RxJava en Intellij IDEA

* Con ayuda de las instrucciones del soporte de Intellij se agrega el toolkit en el archivo de pom.xml

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/0319e426-a07e-4430-8976-d7b745288cc6"  width="850" height="400">

## Codigo

1. **Importación de Paquetes:** Importamos las clases necesarias de RxJava para trabajar con observables y observadores.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/e0be2195-d4e0-4331-9902-d57c56290c16"  width="500" height="100">

***
 
2. **Creación de un Observable:** Creamos un observable que emite números en un rango del 1 al 20.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/9f913267-14af-45f9-9dca-49d131efc0e0"  width="900" height="50">

***

3. **Operaciones**: Se le aplica un seria de operaciones a nuestros números emitidos por el observable. 
* Un **map** que eleva al cuadrado cada numero, 
* Un **filter** que se encarga de filtrar todos los valores mayores a 15 
* Un segundo **map** que se encarga de transformar en una cadena a nuestros números filtrados para posteriormente ser impresos.

![Screenshot 2024-02-03 185828](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/e175863a-70a0-4850-b5e7-d60ab41db8f5)


***

4. **Suscripción al Observable y Métodos:** Nos suscribimos al observable proporcionando un _Observer_  y usamos varios métodos:

* onSubscribe(Disposable d): Este método se llama cuando se inicia la suscripción al Observable, el parámetro Disposable se utiliza para cancelar la suscripción si es necesario.

* onNext(T value): Este método se llama cada vez que el Observable emite un nuevo valor, el parámetro value es el valor emitido por el Observable.

* onError(Throwable e): Este método se llama en caso de que ocurra un error durante la secuencia de emisión, el parámetro e contiene la excepción que causó el error.

* onComplete(): Este método se llama cuando la secuencia de emisión ha completado su emisión de elementos. Indica que no se emitirán más elementos y la suscripción ha llegado a su fin.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/d0611bb7-cefb-46e1-8b1e-230fbebec4c0"  width="600" height="500">


***

## Resultado

![Screenshot 2024-02-03 185003](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/0c40dd96-ec73-4e9d-b2a7-02f8ef9b8de6)
