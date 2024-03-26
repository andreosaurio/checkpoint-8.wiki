En JavaScript, las operaciones asíncronas son aquellas que no se completan de inmediato y pueden tardar un tiempo en ejecutarse. Esto es común al trabajar con APIs, peticiones a la red, o incluso al ejecutar tareas que dependen de otras tareas.

Tradicionalmente, el manejo de operaciones asíncronas en JavaScript era complejo y requería el uso de callbacks, promesas y otras técnicas. Sin embargo, la introducción de `async` y `await` en ES2017 simplificó enormemente este proceso.

## ¿Qué es `async`?
`async` es una palabra clave que se utiliza para definir una función asíncrona. Esto significa que la función puede tardar un tiempo en completarse y no bloquea el hilo principal de ejecución.

## ¿Qué es `await`?
`await` es una palabra clave que se utiliza dentro de una función `async` para esperar a que una operación asíncrona termine. Esto permite escribir código asíncrono de una manera más lineal y similar al código síncrono.

```js
async function obtenerDatos() {
  const respuesta = await fetch('https://api.ejemplo.com/datos');
  const datos = await respuesta.json();
  return datos;
}

async function main() {
  const datos = await obtenerDatos();
  console.log(datos);
}

main();
```
En este ejemplo, la función `obtenerDatos` es asíncrona y utiliza `await` para esperar a que la petición a la API termine. La función `main` también es asíncrona y utiliza `await` para esperar a que la función `obtenerDatos` termine antes de imprimir los datos en la consola.

## Uso de closures con `async` y `await`:
En JavaScript, un closure es una función que tiene acceso a variables de un ámbito externo, incluso después de que ese ámbito haya terminado. Esto puede ser útil para crear funciones que encapsulan lógica y datos relacionados.

Combinado con `async` y `await`, los closures pueden ser útiles para ejecutar múltiples procesos de forma simultánea y obtener sus resultados al mismo tiempo, sin necesidad de una secuencia específica.

En el siguiente ejemplo se supone que se quiere obtener la información de dos usuarios de una API, sin importar el orden en que se obtengan los datos.
#### **Sin usar async y await:**
```js
function obtenerUsuario(id, callback) {
  fetch(`https://api.ejemplo.com/usuarios/${id}`)
    .then((respuesta) => respuesta.json())
    .then(callback);
}

obtenerUsuario(123, (usuario1) => {
  obtenerUsuario(456, (usuario2) => {
    // Procesar los usuarios
    console.log(usuario1);
    console.log(usuario2);
  });
});
```
En este ejemplo, usamos callbacks para manejar las dos peticiones a la API. Sin embargo, el código es anidado y puede ser difícil de leer y mantener.

#### **Usando async y await con closures:**
```js
async function obtenerUsuario(id) {
  const respuesta = await fetch(`https://api.ejemplo.com/usuarios/${id}`);
  const usuario = await respuesta.json();
  return usuario;
}

async function main() {
  const obtenerUsuario1 = obtenerUsuario(123);
  const obtenerUsuario2 = obtenerUsuario(456);

  // Las dos peticiones a la API se ejecutan de forma simultánea.
  const usuario1 = await obtenerUsuario1;
  const usuario2 = await obtenerUsuario2;

  // Procesar los usuarios
  console.log(usuario1);
  console.log(usuario2);
}

main();
```
En este ejemplo, las funciones `obtenerUsuario` y `main` son asíncronas. Usamos `await` para esperar a que las dos peticiones a la API terminen antes de procesar los datos.
El closure es la función `obtenerUsuario`. Esta función se envuelve en una variable (`obtenerUsuario1` y `obtenerUsuario2`) y se pasa a la función `main`. La función `main` puede acceder a las variables del ámbito externo, incluyendo las variables que se crearon dentro de la función `obtenerUsuario`.

## Ventajas de usar `async` y `await`:

* **Simplifica el código**: Escribir código asíncrono con `async` y `await` es mucho más sencillo que con callbacks o promesas.
* **Mejora la legibilidad**: El código asíncrono con `async` y `await es más fácil de leer y entender.
* **Evita el "callback hell"**: El uso de `async` y `await ayuda a evitar el "callback hell", que es un problema que puede ocurrir al usar callbacks anidados.

## Enlaces de interés:
[Lenguaje JS - Async/Await](https://lenguajejs.com/javascript/asincronia/async-await/)  
[freeCodeCamp - How to use async/await in JavaScript](https://www.freecodecamp.org/news/javascript-async-await/)
