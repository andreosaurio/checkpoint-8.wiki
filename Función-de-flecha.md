## ¿Qué es una función?
En programación, una función es un bloque de código reutilizable que realiza una tarea específica. Se pueden usar para evitar escribir el mismo código una y otra vez, y para hacer que el código sea más fácil de leer y entender.

## ¿Qué es una función flecha?
Las funciones flecha (también llamadas "arrow functions") son una nueva forma de escribir funciones en JavaScript, introducida en ES6. Son una forma más concisa de escribir funciones, especialmente las de una sola línea.

```js
(parámetro1, parámetro2, ...) => {
  // Bloque de código de la función
  return valor;
}
```

### Diferencias entre funciones flecha y expresiones de funciones:
* **Sintaxis**: Las funciones flecha tienen una sintaxis más concisa que las expresiones de funciones.
* `this`: El valor de `this` dentro de una función flecha es diferente al de una expresión de función. En una función flecha, `this` se refiere al contexto léxico en el que se define la función.
* `arguments`: Las funciones flecha no tienen un objeto `arguments` propio. Esto puede dificultar el acceso a los argumentos de la función, aunque aún se pueden utilizar los parámetros de la función para acceder a los argumentos.

<img align="right" width="800" src="https://github.com/andreosaurio/checkpoint-8/blob/main/images/1_z0AF8_ITSkQkzLq2gqANiA.webp" >

### ¿Cuándo usar una función flecha?
Las funciones de flecha son útiles para:
* Escribir funciones de una sola línea.
* Pasar funciones como argumentos a otras funciones.
* Definir métodos en objetos.

#### 1. Función de una sola línea:
```js
const sumar = (a, b) => a + b;

console.log(sumar(2, 3)); // 5
```

#### 2. Pasar una función como argumento:
```js
const numeros = [1, 2, 3, 4, 5];

const pares = numeros.filter(numero => numero % 2 === 0);

console.log(pares); // [2, 4]
```

#### 3. Definir un método en un objeto:
```js
const persona = {
  nombre: "Juan",
  saludar: () => `Hola, mi nombre es ${this.nombre}`
};

console.log(persona.saludar()); // "Hola, mi nombre es Juan"
```

### Ventajas de usar funciones flecha:
* **Más concisas**: La sintaxis de las funciones flecha es más concisa que la de las expresiones de funciones, lo que hace que el código sea más fácil de leer y entender.
* **Contexto léxico de `this`**: El valor de `this` dentro de una función flecha es más predecible que en una expresión de función, lo que puede evitar errores.

### Desventajas de usar funciones flecha:
* **No se pueden usar como constructores**: Las funciones flecha no se pueden usar como constructores para crear objetos. Esto significa que no se pueden utilizar con las palabras clave new y this dentro de ellas no se refiere al objeto recién creado.
* **No tienen un objeto `arguments`**: Las funciones flecha no tienen un objeto `arguments` propio, lo que puede dificultar el acceso a los argumentos de la función.

## Ejercicio sugerido:
Dada la siguiente expresión de función en JavaScript:
```js
function multiplicar(a, b) {
  return a * b;
}
```
Convierte esta expresión de función en una función flecha.

## Enlaces de interés:
[MDN Web Docs - Arrow function expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)  
[W3Schools - JavaScript Arrow FUnction](https://www.w3schools.com/js/js_arrow_function.asp)