# ¿Qué son los bucles?

Un bucle es una estructura de control que permite ejecutar un bloque de código de forma repetida hasta que se cumpla una condición específica. Son muy útiles para automatizar tareas repetitivas y ahorrar tiempo.

Los bucles en JavaScript se pueden clasificar en dos categorías principales: bucles para iterar sobre colecciones de datos (arrays, objetos, mapas, sets…) y otros bucles que se utilizan para tareas específicas o basadas en condiciones. 

## Tipos de bucles en JavaScript:

### Bucles para iterar sobre colecciones:

#### 1. `for`: 
* Este bucle se usa para ejecutar un bloque de código un número específico de veces.
* Es el bucle más utilizado cuando se sabe cuántas veces se necesita ejecutar el bloque de código.

```js
for (let i = 0; i < array.length; i++) {
  // Bloque de código
}
```
#### Ejemplo de uso
```js
const frutas = ["Manzana", "Pera", "Plátano"];

for (let i = 0; i < frutas.length; i++) {
  console.log(frutas[i]);
}
```

#### 2. `for...in`: 
* Este bucle se usa para iterar sobre las propiedades de un objeto.

```js
for (const propiedad in objeto) {
  // Bloque de código
}
```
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

#### 3. `for...of`: 
* Este bucle se usa para iterar sobre los elementos de un iterable, como un array o una cadena.
* Es más moderno que el bucle `for...in`.

```js
for (const elemento of iterable) {
  // Bloque de código
}
```
#### Ejemplo de uso
```js
const frutas = ['Manzana', 'Banana', 'Naranja', 'Piña', 'Mango'];

for (let fruta of frutas) {
  console.log(fruta);
}
```

#### 4. `forEach`: 
* Este bucle es una forma más moderna y funcional de iterar sobre los elementos de un iterable.
* No permite modificar el array original.

```js
array.forEach((elemento, indice) => {
  // Bloque de código
});
```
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
* Este bucle ejecuta el bloque de código mientras la condición especificada sea verdadera.

```js
while (condicion) {
  // Bloque de código
}
```
#### Ejemplo de uso
```js
let numero = 1;

while (numero <= 10) {
  console.log(numero);
  numero++;
}
```

#### 2. `do...while`: 
* Este bucle ejecuta el bloque de código al menos una vez, y luego lo repite mientras la condición especificada sea verdadera.

```js
do {
  // Bloque de código
} while (condicion);
```
#### Ejemplo de uso
```js
let numero = 11;

do {
  console.log(numero);
  numero++;
} while (numero <= 10);
```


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