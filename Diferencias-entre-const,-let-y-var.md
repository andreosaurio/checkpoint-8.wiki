## ¿Qué es una variable?
En JavaScript, una variable es un espacio de almacenamiento que se utiliza para guardar información. Al igual que una caja en la que guardas un objeto, una variable guarda un valor que puede ser un número, una cadena de texto, una lista, un objeto, etc. Estos datos pueden cambiar o ser actualizados durante la ejecución del programa.

## Diferencias entre `const`, `let` y `var`:
Existen tres formas de declarar variables: `const`, `let` y `var`. Aunque las tres se utilizan para almacenar información, cada una tiene diferentes características en cuanto a su alcance (visibilidad), mutabilidad (capacidad de cambiar su valor) y comportamiento frente al hoisting. A continuación explicaremos cada una de ellas.

#### 1. `const`
La palabra clave `const` se utiliza para declarar una variable cuyo valor no cambiará durante la ejecución del programa. Es decir, una vez que se asigna un valor a una constante, no se puede reasignar a otro valor.

```js
const PI = 3.14159;

// Error: No se puede modificar el valor de una variable const
PI = 3.14;
```

##### Ventajas de usar `const`:
* **Inmutabilidad**: Indica claramente que el valor no debe ser modificado.
* **Evita errores**: Previene la modificación accidental de valores importantes.
* **Seguridad**: Dificulta la introducción de errores por parte de otros desarrolladores.

#### 2. `let`
Las variables declaradas con `let` tienen un **alcance de bloque**, lo que significa que solo son accesibles dentro del bloque de código en el que se declaran. Se utilizan para valores que cambian dentro de un bloque de código, como el resultado de un cálculo o la posición actual del cursor en una página web.

```js
if (edad >= 18) {
  let mensaje = "Eres mayor de edad";
} else {
  let mensaje = "Eres menor de edad";
}

// Error: La variable "mensaje" no está accesible fuera del bloque "if"
console.log(mensaje);
```

#### Ventajas de usar `let`:
* **Organización**: Permite agrupar las variables relacionadas dentro de un bloque.
* **Evita la contaminación del espacio global**: Reduce el riesgo de conflictos de nombres entre variables.
* **Facilita la depuración de errores**: Permite identificar fácilmente el origen de un error.

#### 3. `var`
Las variables declaradas con `var` tienen un **alcance de función** (o global si se declaran fuera de una función), lo que significa que son accesibles desde cualquier parte de la función en la que se declaran. Se utiliza para valores que necesitan ser accesibles desde diferentes partes de una función.

```js
function calcularArea(base, altura) {
  var area = base * altura;
  return area;
}

// La variable "area" es accesible desde cualquier parte de la función
console.log(area);
```

#### Desventajas de usar `var`:
* **Legibilidad**: Puede dificultar la lectura del código debido a su alcance menos claro.
* **Riesgo de errores**: Permite la reasignación accidental de valores.
* **No recomendado**: En la mayoría de los casos `let` y `const` son opciones más seguras y modernas.


<img src="https://github.com/andreosaurio/checkpoint-8/blob/main/images/var-let-const.png" width="700">

## ¿Qué es el hoisting?
El hoisting es un comportamiento particular de JavaScript que permite acceder a variables antes de que sean declaradas. Esto ocurre con las variables declaradas con `var` y `const`, pero no con las variables `let`.
El hoisting puede causar confusión en el código si no se entiende correctamente. Es importante recordar que aunque JavaScript "mueve" las declaraciones de variables al principio del ámbito en el que se encuentran, las asignaciones de valores no se mueven. Por lo tanto, aunque puedas acceder a una variable antes de que sea declarada, su valor no estará definido hasta que se le asigne uno. Esto es especialmente importante recordarlo al trabajar con variables `var`, ya que pueden tener un comportamiento imprevisto debido al hoisting.


## Enlaces de interés:

[freeCodeCamp - var, let y const: ¿Cuál es la diferencia?](https://www.freecodecamp.org/espanol/news/var-let-y-const-cual-es-la-diferencia/)  
[W3Schools - JavaScript Variables](https://www.w3schools.com/js/js_variables.asp)  

