## ¿Qué es la deconstrucción de variables?
La deconstrucción de variables es una nueva característica de JavaScript, introducida en ES6, que permite extraer valores de arreglos y objetos y asignarlos a variables individuales. Esto simplifica el proceso de extracción de datos de estructuras complejas y facilita el acceso a los valores necesarios.

### ¿Cómo funciona la deconstrucción?
La deconstrucción se basa en la sintaxis de asignación por destructuring. Esta sintaxis nos permite asignar valores de un objeto o array a variables individuales.


```js
const persona = {
  nombre: "Mikel",
  edad: 27
};

const { nombre, edad } = persona;

console.log(nombre); // "Mikel"
console.log(edad); // 27
```
En este ejemplo, estamos deconstruyendo el objeto `persona` y asignando sus propiedades `nombre` y `edad` a las variables `nombre` y `edad` respectivamente.

```js
const numeros = [1, 2, 3, 4, 5];
const [primero, segundo, ...resto] = numeros;

console.log(primero); // 1
console.log(segundo); // 2
console.log(resto); // [3, 4, 5]
```
En este ejemplo, se está deconstruyendo un array, donde `primero`contendrá el primer elemento del array `numeros`, `segundo`, el segundo, y `...resto` indica que se recogen todos los elementos restantes después de los dos primeros elementos en un nuevo array. 

### Operador de propagación
En el anterior ejemplo podemos ver el uso del operador de propagación, también conocido como spread operator (`...`). Este operador se suele utilizar en conjunción con la deconstrucción de variables para capturar los elementos restantes de un arreglo o los pares clave-valor restantes de un objeto.

### Ventajas de usar la deconstrucción:
* **Más concisa**: La deconstrucción nos permite escribir código más conciso y fácil de leer al extraer valores de estructuras de datos en una sola línea..
* **Más fácil de entender**: La deconstrucción hace que el código sea más fácil de entender al mostrar claramente qué valores se están asignando a qué variables, lo que mejora la legibilidad y el mantenimiento del código.
* **Más flexible**: La deconstrucción se puede usar con objetos y arrays, lo que la hace una herramienta muy versátil para manipular datos de diferentes tipos.

### Desventajas de usar la deconstrucción:
* **Puede ser confuso para principiantes**: La sintaxis de la deconstrucción puede ser un poco confusa para principiantes que aún no están familiarizados con este concepto.
* **No es compatible con navegadores antiguos**: La deconstrucción no es compatible con navegadores antiguos, por lo que es posible que no funcione en todos los casos.

## Ejercicio sugerido:
El objetivo del siguiente ejercicio es desestructurar un objeto que representa un coche y asignar sus propiedades a variables individuales. Para ello:
1. Crea un objeto que represente un coche con las siguientes propiedades:  
* `marca`: "Toyota"
* `modelo`: "Yaris"
* `año`: 2023
* `color`: "Rojo"
2. Deconstruye el objeto y asigna las propiedades `marca`, `modelo`, `año` y `color` a las variables `marca`, `modelo`, `año` y `color` respectivamente.
3. Imprime el valor de las variables `marca`, `modelo`, `año` y `color` por consola.

## Enlaces de interés:
[MDN Web Docs - Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)  
[MDN Web Docs - Spread Syntax (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)