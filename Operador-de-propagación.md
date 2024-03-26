## ¿Qué es el operador de propagación?
El operador de propagación (...), también conocido como spread operator, es una nueva característica de JavaScript, introducida en ES6, que nos permite expandir un iterable como un array, una cadena o un objeto, en otro iterable o en los argumentos de una función.

## ¿Cómo funciona?
El operador de propagación se puede usar en los siguientes contextos:

* **Literales de array**: para expandir un array en otro array.
* **Llamadas a funciones**: para expandir un array en los argumentos de una función.
* **Literales de objeto**: para expandir un objeto en las propiedades de otro objeto.
* **Clonación**: para crear copias de un objeto o un array.

### 1. Expandir un array en otro array:

```js
const numeros1 = [1, 2, 3];
const numeros2 = [4, 5, 6];

const todosLosNumeros = [...numeros1, ...numeros2];

console.log(todosLosNumeros); // [1, 2, 3, 4, 5, 6]
```

### 2. Expandir un array en los argumentos de una función:
```js
function sumar(a, b, c) {
  return a + b + c;
}

const numeros = [1, 2, 3];

const suma = sumar(...numeros);

console.log(suma); // 6
````

### 3. Expandir un objeto en las propiedades de otro objeto:
```js
const persona1 = {
  nombre: "Mikel",
  edad: 27
};

const persona2 = {
  ciudad: "Barakaldo"
};

const personaCompleta = {...persona1, ...persona2};

console.log(personaCompleta); // { nombre: "Mikel", edad: 27, ciudad: "Barakaldo" }
```

### 4. Clonación de objetos o arrays:
```js
const objetoOriginal = { x: 1, y: 2 };
const objetoClonado = { ...objetoOriginal };
```

## Ventajas de usar el operador de propagación:
* **Más conciso**: Permite escribir código más conciso y legible al expandir fácilmente estructuras de datos.
* **Más fácil de entender**: Hace que el código sea más fácil de entender al mostrar claramente qué valores se están expandiendo.
* **Más flexible**: Se puede utilizar con arrays, objetos y cadenas, lo que lo convierte en una herramienta versátil para manipular datos.

## Ejercicio sugerido:
Escribe una función llamada `combinar` que tome dos arreglos como argumentos. La función debería combinar los elementos de ambos arreglos en uno nuevo. Puedes utilizar los siguientes arrays o crear unos nuevos.
```js
const array1 = [1, 2, 3, 4, 5];
const array2 = [3, 4, 5, 6, 7];

```

## Enlaces de interés:
[MDN Web Docs - Spread syntax (...)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)  
[W3Schools - React ES6 Spread Operator](https://www.w3schools.com/react/react_es6_spread.asp)