## Implementacion de toolkit de RxJava en Intellij IDEA

* Con ayuda de las instrucciones del soporte de Intellij se agrega el toolkit en el archivo de pom.xml

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/0319e426-a07e-4430-8976-d7b745288cc6"  width="850" height="400">

## Codigo

1. **Importación de Paquetes:** Importamos las clases necesarias de RxJava para trabajar con observables y observadores.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/e0be2195-d4e0-4331-9902-d57c56290c16"  width="450" height="100">

***

2. **Creación de un Observable:** Creamos un observable que emite números en un rango del 1 al 5.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/1396c035-6667-41ec-9ba9-229276b26c4b"  width="500" height="50">

***

3. **Suscripción al Observable y Métodos:** Nos suscribimos al observable proporcionando un _Observer_  y usamos varios métodos:

* onSubscribe(Disposable d): Este método se llama cuando se inicia la suscripción al Observable, el parámetro Disposable se utiliza para cancelar la suscripción si es necesario.

* onNext(T value): Este método se llama cada vez que el Observable emite un nuevo valor, el parámetro value es el valor emitido por el Observable.

* onError(Throwable e): Este método se llama en caso de que ocurra un error durante la secuencia de emisión, el parámetro e contiene la excepción que causó el error.

* onComplete(): Este método se llama cuando la secuencia de emisión ha completado su emisión de elementos. Indica que no se emitirán más elementos y la suscripción ha llegado a su fin.

<img src = "https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/e829df22-28c0-4468-acad-e20fddfc42cc"  width="500" height="400">

***

## Resultado

![imagen](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/2e292cae-7aad-4ffe-9e26-c2bf498bbe07)
