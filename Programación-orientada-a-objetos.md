## ¿Qué es la POO?
La Programación Orientada a Objetos (POO) es un paradigma de programación que organiza el código en torno a "objetos", que son entidades que contienen datos y métodos. Los objetos se pueden reutilizar y combinar para crear programas más complejos.

#### Ejemplos de POO:

* Un coche es un objeto que tiene propiedades como marca, modelo, color y matrícula.
* Un usuario de una aplicación web es un objeto que tiene propiedades como nombre, email y contraseña.

<img src="https://github.com/andreosaurio/checkpoint-8/blob/main/images/object%20oriented%20programming.png" align="right">

## Conceptos clave de la POO:
* **Clase**: Una plantilla para crear objetos que define los atributos y métodos comunes a todos los objetos de ese tipo.
* **Objeto**: Una instancia de una clase que contiene datos y métodos relacionados.
* **Encapsulamiento**: Ocultar los detalles de implementación de un objeto y exponer solo una interfaz pública para interactuar con él.
* **Herencia**: La capacidad de una clase de heredar atributos y métodos de otra clase.
* **Polimorfismo**: La capacidad de diferentes clases de compartir la misma interfaz, pero proporcionar comportamientos diferentes.

### Otros tipos de programación:
* **Programación Procedimental**: Se centra en el diseño de algoritmos y el flujo de control, dividiendo el programa en procedimientos o funciones.
* **Programación Funcional**: Se basa en funciones matemáticas puras y evita los estados compartidos y los datos mutables.
* **Programación Declarativa**: Describe qué se debe hacer en lugar de cómo hacerlo, como SQL y HTML.

### Lenguajes relacionados con la POO:
* **Java**: Un lenguaje de programación popular que sigue el paradigma de la POO.
* **C++**: Un lenguaje que admite tanto la programación orientada a objetos como la programación procedural.
* **Python**: Un lenguaje versátil que admite múltiples paradigmas, incluida la POO.
* **C#**: Un lenguaje desarrollado por Microsoft que se basa en la POO y está estrechamente relacionado con el entorno de desarrollo .NET.
* **JavaScript**: Un lenguaje popular que ha adoptado la POO en versiones recientes.

#### Ejemplo de uso con JavaScript:
```js
class Persona {

    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    getNombre() {
        return this.nombre;
    }

    setNombre(nombre) {
        this.nombre = nombre;
    }

    getEdad() {
        return this.edad;
    }

    setEdad(edad) {
        this.edad = edad;
    }

    saludar() {
        console.log(`Hola, mi nombre es ${this.nombre} y tengo ${this
```
## Ventajas de la POO:

* **Reutilización de Código**: Permite reutilizar clases y objetos existentes en nuevos programas.
* **Modularidad**: Facilita la organización del código en componentes autónomos y reutilizables.
* **Abstracción**: Permite representar entidades del mundo real de manera más natural y comprensible.
* **Mantenibilidad**: Facilita la identificación y corrección de errores y la realización de cambios en el código.
* **Escalabilidad**: Permite construir sistemas complejos mediante la creación y combinación de objetos.

## Desventajas de la POO:

* **Complejidad**: Puede ser más compleja de entender para programadores novatos debido a conceptos como la herencia y el polimorfismo.
* **Overhead de Memoria y CPU**: Los objetos y las clases pueden consumir más memoria y CPU en comparación con otros enfoques de programación.
* **Tiempo de Desarrollo**: La implementación de la POO puede requerir más tiempo y esfuerzo de diseño y planificación.
* **Rendimiento**: En algunas aplicaciones, la POO puede tener un rendimiento inferior en comparación con otros enfoques más eficientes.

## Enlaces de interés:
[MDN Web Docs - Object-oriented programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_programming)  
[freeCodeCamp - OOP Meaning](https://www.freecodecamp.org/news/what-is-object-oriented-programming/)