El patrón Observer es un patrón de diseño de software que define una relación de uno a muchos entre objetos. Esta herramienta ofrece la posibilidad de definir una dependencia uno a uno entre dos o más objetos para transmitir todos los cambios de un objeto concreto de la forma más sencilla y rápida posible a todos sus observadores que son notificados y actualizados automáticamente. Este patrón es parte integral de la programación reactiva y se utiliza comúnmente para implementar sistemas donde los cambios en un objeto deben propagarse a otros objetos de manera eficiente y desacoplada.

## 4 Roles Principales

1. Sujeto: Es el objeto que está siendo observado. Mantiene una lista de observadores. Proporciona métodos para que los observadores se registren o se den de baja.

2. Sujeto Concreto: Es una implementación especifica de la interfaz del Sujeto, puede heredar métodos para manejar los observadores y también tiene métodos para manejar su propio estado, cuando este estado cambia notificara a sus observadores.

3. Observador: Representa la interfaz de los objetos, estos objetos al ser notificados cuando cambia el estado del Sujeto ponen en marcha métodos de actualización para producir dicho cambio.

4. Observador Concreto: Cada observador concreto debe mantener una referencia al sujeto que está observando para que pueda recibir las notificaciones. 


***

![uml-diagram-of-the-observer-pattern](https://github.com/daravan1/TrabajoConsulta2Bim/assets/115649501/b787c123-da66-4796-be80-e37e155a982b)

