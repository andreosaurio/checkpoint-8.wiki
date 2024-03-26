# ¿Qué es un bucle?

Un bucle es una estructura de control que permite ejecutar un bloque de código de forma repetida hasta que se cumpla una condición específica. Son muy útiles para automatizar tareas repetitivas y ahorrar tiempo.

Los bucles en JavaScript se pueden clasificar en dos categorías principales: bucles para iterar sobre colecciones de datos (arrays, objetos, mapas, sets…) y otros bucles que se utilizan para tareas específicas o basadas en condiciones. 

## Tipos de bucles en JavaScript:

### Bucles para iterar sobre colecciones:

#### 1. `for`: 

El bucle `for` en JavaScript se utiliza para ejecutar un bloque de código un número específico de veces. Es el bucle más utilizado cuando se conoce exactamente cuántas veces se necesita ejecutar el bloque de código.
<img src="https://github.com/andreosaurio/checkpoint-8/blob/main/images/javascript-for-loop.webp" width='400' align='right'>
```js
for (inicialización; condición; actualización) {
  // Bloque de código a ejecutar
}
```
* **Inicialización**: Se utiliza para declarar e inicializar la variable de control del bucle. Se ejecuta una vez antes de que comience la iteración.
* **Condición**: Es la condición que se evalúa antes de cada iteración. Si la condición es verdadera, se ejecuta el bloque de código; si es falsa, el bucle se detiene.
* **Actualización**: Se utiliza para actualizar o modificar la variable de control del bucle después de cada iteración.



#### Ejemplo de uso
```js
const frutas = ["Manzana", "Pera", "Plátano"];

for (let i = 0; i < frutas.length; i++) {
  console.log(frutas[i]);
}
```

##### Notas adicionales:
* El bloque de código dentro del bucle `for` puede contener cualquier declaración o expresión válida en JavaScript, incluyendo otros bucles, condicionales, y llamadas a funciones.
* Es importante tener cuidado con la condición de salida del bucle para evitar bucles infinitos.
* La variable de control del bucle (`i` en el ejemplo) puede tener cualquier nombre válido en JavaScript, aunque `i`, `j`, y `k` son comúnmente utilizados para bucles anidados por convención.

#### 2. `for...in`: 

El bucle `for...in` en JavaScript se utiliza para iterar sobre las propiedades enumerables de un objeto. Es especialmente útil cuando necesitas recorrer las propiedades de un objeto y realizar alguna operación en cada una de ellas.

```js
for (const propiedad in objeto) {
  // Bloque de código
}
```
* `propiedad`: Es una variable que representará cada una de las propiedades del objeto en cada iteración del bucle.
* `objeto`: Es el objeto sobre el cual se iterarán las propiedades.

#### Ejemplo de uso
```js
const estudiante = {
  nombre: "Mikel",
  edad: 27,
  grado: "Universidad",
};

for (let propiedad in estudiante) {
  console.log(propiedad + ": " + estudiante[propiedad]);
}
```

##### Notas adicionales:
* El orden en que se iteran las propiedades no está garantizado y puede variar según la implementación del motor JavaScript.
*Es importante tener en cuenta que el bucle for...in itera sobre todas las propiedades enumerables del objeto, incluyendo las propiedades heredadas de su prototipo. Si solo deseas iterar sobre las propiedades propias del objeto, puedes usar el método hasOwnProperty() para filtrarlas.

#### 3. `for...of`: 
El bucle `for...of` en JavaScript se utiliza para iterar sobre los elementos de un objeto iterable, como un array, una cadena u otros objetos con propiedades `[Symbol.iterator]`. Es una forma más moderna y conveniente de iterar sobre elementos en comparación con el bucle `for...in`.

```js
for (const elemento of iterable) {
  // Bloque de código
}
```
* `elemento`: Es una variable que representa cada uno de los elementos del iterable en cada iteración del bucle.
* `iterable`: Es el objeto iterable sobre el cual se iterarán los elementos.

#### Ejemplo de uso
```js
const frutas = ['Manzana', 'Banana', 'Naranja', 'Piña', 'Mango'];

for (let fruta of frutas) {
  console.log(fruta);
}
```

##### Notas adicionales:
* El bucle `for...of` puede utilizarse con cualquier objeto iterable, incluyendo arrays, cadenas, maps, sets y otros objetos iterables definidos por el usuario.
* A diferencia del bucle `for...in`, el bucle `for...of` itera sobre los valores de los elementos, en lugar de las claves o propiedades.
* No se recomienda utilizar el bucle `for...of` para iterar sobre objetos, ya que los objetos no son iterables de forma predeterminada. En su lugar, puedes usar el método `Object.keys()`, `Object.values()` o `Object.entries()` para obtener una lista iterable de las claves, valores o entradas del objeto, respectivamente.

#### 4. `forEach`: 
El método `forEach()` en JavaScript proporciona una forma más moderna y funcional de iterar sobre los elementos de un iterable, como un array. Permite ejecutar una función de callback una vez por cada elemento en el array, en orden ascendente.

```js
array.forEach((elemento, indice) => {
  // Bloque de código
});
```
* `elemento`: Es el valor del elemento actual en el array durante la iteración.
* `indice`: Es el índice del elemento actual en el array durante la iteración. (Opcional)
#### Ejemplo de uso
```js
const animales = [
  { nombre: 'Dustin', especie: 'Gato' },
  { nombre: 'Frida', especie: 'Perro' },
  { nombre: 'Simba', especie: 'León' },
  { nombre: 'Donald', especie: 'Pato' }
];

animales.forEach(function(animal) {
  console.log(`${animal.nombre} es un ${animal.especie}`);
});
```

### Bucles para otras tareas:

#### 1. `while`: 
El bucle while en JavaScript se utiliza para ejecutar un bloque de código mientras una condición especificada sea verdadera. Es útil cuando no se sabe cuántas veces se necesita ejecutar el bloque de código de antemano, pero se sabe que debe ejecutarse mientras se cumpla una condición determinada.

```js
while (condicion) {
  // Bloque de código
}
```
* `condicion`: Es una expresión booleana que se evalúa antes de cada iteración del bucle. Si la condición es verdadera, se ejecuta el bloque de código; si es falsa, el bucle se detiene.

#### Ejemplo de uso
```js
let numero = 1;

while (numero <= 10) {
  console.log(numero);
  numero++;
}
```

##### Notas adicionales:
* Es importante tener cuidado con la condición de salida del bucle para evitar bucles infinitos.
* El bucle `while` es útil cuando no se sabe cuántas iteraciones se necesitan, pero se necesita ejecutar un bloque de código mientras se cumpla una condición específica.
* A diferencia del bucle `for`, el bucle `while` no requiere inicialización ni actualización explícitas de una variable de control. La inicialización y la actualización de la variable de control generalmente se manejan dentro del bloque de código o antes/después del bucle.

#### 2. `do...while`: 
El bucle `do...while` en JavaScript se utiliza para ejecutar un bloque de código al menos una vez, y luego repetirlo mientras una condición especificada sea verdadera. A diferencia del bucle `while`, donde la condición se verifica antes de ejecutar el bloque de código, en el bucle `do...while`, el bloque de código se ejecuta primero y luego se verifica la condición.

```js
do {
  // Bloque de código
} while (condicion);
```
* `condicion`: Es una expresión booleana que se evalúa después de cada iteración del bucle. Si la condición es verdadera, el bucle se repetirá; si es falsa, el bucle se detiene.

#### Ejemplo de uso
```js
let numero = 11;

do {
  console.log(numero);
  numero++;
} while (numero <= 10);
```

##### Notas adicionales:
* El bucle `do...while` es útil cuando se necesita ejecutar un bloque de código al menos una vez, independientemente de si la condición es verdadera o falsa.
* Es importante tener cuidado con la condición de salida del bucle para evitar bucles infinitos.
* A diferencia del bucle `while`, el bucle `do...while` garantiza que el bloque de código se ejecute al menos una vez, incluso si la condición es inicialmente falsa.

## Ventajas de usar bucles:

* Automatizar tareas repetitivas: Los bucles te permiten ejecutar una tarea repetitiva sin tener que escribir el código una y otra vez.

* Ahorrar tiempo: Los bucles te pueden ayudar a ahorrar tiempo al automatizar tareas que de otra manera serían tediosas y repetitivas.

* Escribir código más eficiente: Los bucles te permiten escribir código más eficiente y compacto.

* Mejorar la legibilidad del código: Mejoran la legibilidad del código al agrupar en bloques, haciéndolo más fácil de mantener y entender.


## Ejercicio sugerido:

Crea una función en JavaScript que tome como argumento un array de objetos que represente estudiantes, cada objeto contiene las propiedades nombre, edad y puntuación. La función debe imprimir en la consola un mensaje para cada estudiante, indicando su nombre, edad y si su puntuación es mayor o igual a 70, se le felicita por aprobar, de lo contrario se le informa que ha suspendido.

### Instrucciones:

1. Define una función llamada evaluarEstudiantes que tome un parámetro estudiantes, que es un array de objetos.
2. Utiliza el método forEach() para iterar sobre cada objeto de estudiantes.
3. Dentro de la función  imprime un mensaje en la consola para cada estudiante. Usa condicionales para determinar si la del estudiante es mayor o igual a 70 y mostrar el mensaje correspondiente.
4. En el mensaje, incluye el nombre del estudiante, su edad y una felicitación o mensaje de suspenso, según corresponda.

## Enlaces de interés:

[W3 Schools - JavaScript Loops](https://www.w3schools.com/js/js_loop_for.asp)  
[MDN Web Docs - Loops and iteration](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)  
[freeCodeCamp - Bucles JavaScript explicados](https://www.freecodecamp.org/espanol/news/javascript-bucles-explicados-for-while-loops/)