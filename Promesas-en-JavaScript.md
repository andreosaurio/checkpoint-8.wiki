## ¿Qué son las promesas?
Las promesas en JavaScript son un mecanismo que nos permite manejar operaciones asincrónicas de forma más sencilla y eficiente. Permiten realizar operaciones que tomarán tiempo, como solicitudes a servidores web, lectura de archivos, o cualquier tarea que no se ejecute de manera inmediata, de forma que puedan ser manejadas de manera más clara y estructurada.

<img src="https://github.com/andreosaurio/checkpoint-8/blob/main/images/Promise-in-JS-1.png" width="600">

## ¿Cómo funcionan las promesas?
Una promesa tiene tres estados:
* **Pendiente**: Es el estado inicial de la promesa.
* **Resuelto**: La operación se ha completado con éxito y se ha obtenido un resultado.
* **Rechazado**: La operación ha fallado y se ha generado un error.
`

## Sintaxis
A continuación se explica cuál sería la sintaxis a la hora de crear una promesa, de consumirla, el manejo de errores, el encadenamiento de promesas, el uso de `promise.all` y las palabras clave `async` y `await`.

### 1. Creando una promesa:
```js
const promesa = new Promise((resolve, reject) => {
  // Código de la operación asincrónica
  if (condición) {
    resolve(valor); // La promesa se resuelve con éxito
  } else {
    reject(error); // La promesa se rechaza con un error
  }
});
```
1. **Creación de la promesa**: La primera línea crea una nueva instancia de `Promise` usando el constructor `new Promise`.
2. **Función ejecutora**: Se pasa una función anónima como argumento al constructor `Promise`. Esta función se denomina "función ejecutora" y se ejecuta inmediatamente después de crear la promesa.
3. **Parámetros de la función ejecutora**: La función ejecutora recibe dos parámetros: `resolve` y `reject`.
4. **Resolve**: La función `resolve` se utiliza para resolver la promesa con éxito. Se le pasa un valor como argumento, que puede ser cualquier tipo de dato (un string, un objeto, un número, etc.).
5. **Reject**: La función `reject` se utiliza para rechazar la promesa con un error. Se le pasa un objeto `Error` como argumento, que contiene información sobre el error ocurrido.
6. **Código de la operación asincrónica**: El código de la operación asincrónica se coloca dentro de la función ejecutora. Este código puede ser cualquier cosa que se necesite hacer de forma asincrónica, como realizar una petición HTTP, leer un archivo, etc.
7. **Resolución o rechazo de la promesa**: En función del resultado de la operación asincrónica, se llama a `resolve` o `reject` para indicar si la promesa se ha completado con éxito o ha fallado.

### 2. Consumiendo una promesa:
```js
promesa.then((resultado) => {
  // Se ejecuta si la promesa se resuelve con éxito
  console.log(resultado);
}, (error) => {
  // Se ejecuta si la promesa se rechaza
  console.log(error);
});
```
1. `then`: El método `then` se utiliza para registrar dos funciones como manejadores: uno para el caso de éxito y otro para el caso de error.
2. **Función para el caso de éxito**: La primera función se ejecuta si la promesa se resuelve con éxito. Recibe un parámetro llamado `resultado` que contiene el valor con el que se resolvió la promesa.
3. **Función para el caso de error**: La segunda función se ejecuta si la promesa se rechaza con un error. Recibe un parámetro llamado `error` que contiene un objeto `Error` con información sobre el error ocurrido.

### 3. Manejo de errores:
Las promesas también pueden ser rechazadas con un objeto Error. Este objeto contiene información sobre el error que ha ocurrido.
```js
promesa.catch((error) => {
  // Se ejecuta si la promesa se rechaza
  console.log(error.message); // Muestra el mensaje del error
  console.log(error.stack); // Muestra la pila de llamadas del error
});
```
1. `catch`: El método catch se utiliza para registrar una función que se ejecuta si la promesa se rechaza con un error.
2. **Función para el caso de error**: La función recibe un parámetro llamado error que contiene un objeto `Error` con información sobre el error ocurrido.
3. `error.message`: La propiedad `message` del objeto `Error` contiene el mensaje del error.
4. `error.stack`: La propiedad stack del objeto Error contiene la pila de llamadas del error, que es una lista de las funciones que se estaban ejecutando cuando ocurrió el error.

### 4. Encadenamiento de promesas:
```js
promesa1.then((resultado1) => {
  return promesa2(resultado1);
}).then((resultado2) => {
  // Se ejecuta después de que ambas promesas se resuelvan con éxito
  console.log(resultado2);
});
```
1. **Encadenamiento de promesas**: El encadenamiento de promesas se utiliza para ejecutar una serie de operaciones asincrónicas en orden.
2. `then`: El método `then` se utiliza para registrar una función que se ejecuta después de que la promesa se resuelva con éxito.
3. **Retorno de una promesa**: La función registrada en el primer `then` devuelve una nueva promesa (`promesa2`).
4. **Segundo** `then`: El segundo `then` se ejecuta después de que la primera promesa (`promesa1`) y la segunda promesa (`promesa2`) se resuelvan con éxito.
5. `resultado1` **y** `resultado2`: Las variables `resultado1` y `resultado2` contienen los valores con los que se resolvieron las promesas `promesa1` y `promesa2`, respectivamente.

### 5. `promise.all`
`Promise.all` permite ejecutar un conjunto de promesas de forma simultánea y obtener el resultado final cuando todas las promesas se hayan resuelto.
```js
const promesa1 = fetch("https://api.example.com/data1");
const promesa2 = fetch("https://api.example.com/data2");

Promise.all([promesa1, promesa2])
.then((resultados) => {
  // Se ejecuta cuando ambas promesas se resuelven con éxito
  const data1 = resultados[0];
  const data2 = resultados[1];

  // ...
})
.catch((error) => {
  // Se ejecuta si alguna de las promesas falla
  console.log(error);
});
```
1. `Promise.all`: El método `Promise.all` toma un iterable de promesas como entrada (un array en este caso) y devuelve una nueva promesa.
2. **Resolución de la promesa**: La nueva promesa se resuelve cuando todas las promesas del iterable se resuelven con éxito.
3. **Recibir los resultados**: El manejador `then` de la nueva promesa recibe un array con los resultados de las promesas originales.
4. **Acceso a los resultados**: Se puede acceder a los resultados individuales usando su índice en el array. En este caso, `data1` contiene el resultado de `promesa1` y `data2` contiene el resultado de `promesa2`.
5. **Manejo de errores**: El manejador catch de la nueva promesa se ejecuta si alguna de las promesas del iterable falla.

### 6. Async y await:
`async` y `await` son palabras clave que permiten escribir código asincrónico de forma similar al código síncrono.
```js
async function getData() {
  const response = await fetch("https://api.example.com/data");
  const data = await response.json();

  return data;
}

getData()
.then((data) => {
  // Se ejecuta cuando la función getData() se ejecuta con éxito
  console.log(data);
})
.catch((error) => {
  // Se ejecuta si la función getData() falla
  console.log(error);
});
```
1. `async` **Function**: La palabra clave `async` se utiliza para declarar una función asíncrona. Esto significa que la función va a realizar operaciones asíncronas y devolverá una promesa que se resolverá con el valor devuelto por la función, o se rechazará con un error si la función arroja una excepción.
2. `await` **Keyword**: La palabra clave `await` se utiliza dentro de una función `async` para esperar a que una promesa se resuelva antes de continuar con la ejecución del código. Permite pausar la ejecución de la función hasta que la promesa se resuelva, y luego devuelve el valor resuelto de la promesa.

## Fetch API
Fetch API es una API moderna de JavaScript que proporciona una forma más simple y flexible de realizar peticiones HTTP asíncronas desde el navegador. Devuelve una promesa que se resuelve cuando la solicitud de red está completa.

```js
fetch(url, [options])
  .then(response => response.json()) // Procesar la respuesta
  .then(data => {
    // Manejar los datos obtenidos
    console.log(data);
  })
  .catch(error => {
    // Manejar errores
    console.error(error);
  });
```
* `fetch(url, [options])`: Esta función toma dos argumentos:
1. `url`: La URL del recurso al que se quiere acceder.
2. `[options]`: Un objeto opcional que configura la petición (método, headers, body, etc.).
* `.then(response => response.json())`: Este método se ejecuta si la petición se realiza con éxito. Recibe un objeto Response que contiene información sobre la respuesta del servidor. En este caso, se utiliza .json() para convertir el cuerpo de la respuesta a un objeto JSON (asumiendo que el servidor responde con JSON).
* `.then(data => {...})`: Este método se ejecuta después de procesar la respuesta. Recibe los datos extraídos del cuerpo de la respuesta (en este caso, un objeto JSON).
* `.catch(error => {...})`: Este método se ejecuta si la petición falla. Recibe un objeto Error que contiene información sobre el error ocurrido.

## Ventajas de usar promesas:
* **Mejor legibilidad**: El código es más fácil de leer y entender al no tener que usar callbacks anidados, evitando el 'callback hell'.
* **Manejo de errores más sencillo**: Las promesas permiten manejar los errores de forma más centralizada.
* **Mayor flexibilidad**: Las promesas se pueden usar con cualquier tipo de operación asincrónica.

## Ejercicio sugerido:
Crear una promesa que se resuelva después de 2 segundos con el mensaje "Has iniciado sesión en tu cuenta". Para ello:
1. Define una función que crea una promesa.
2. Dentro de la función, utiliza `setTimeout` para esperar 2 segundos.
3. Resuelve la promesa con el mensaje "Has iniciado sesión en tu cuenta".
4. Imprime el resultado de la promesa (resuelta) en la consola usando `then`.

## Enlaces de interés:
[MDN Web Docs - Promise - JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise)  
[W3Schools - JavaScript Promises](https://www.w3schools.com/js/js_promise.asp)  
[MDN Web Docs - Promise.all()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)  