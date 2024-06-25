# Qué tipo de bucles hay en JS?
En Javascript los **bucles ** o **loops** se utilizan para realizar acciones repetitivas basadas en una condición. Generalmente, las condiciones devuelven verdadero o falso al ser evaluadas. El bucle seguirá ejecutándose hasta que la condición devuelva `false`. Cada tipo de bucle  tiene sus propias ventajas. La elección del bucle adecuado depende de la estructura de datos con la que estés trabajando y del tipo de iteración que necesites realizar.

## For loop
### Descripción
El bucle **for** es el más común y flexible, se utiliza para ejecutar un bloque de código un número específico de veces.
### Syntaxis
```
for (inicialización; condición; actualización) {
  // código a ejecutar
}
```
![](https://media.geeksforgeeks.org/wp-content/uploads/loop2.png)

1. **Inicialización**: La expresión de inicialización inicializa la variable y marca el inicio del bucle. Puede usarse una variable ya declarada o declararse una nueva de forma local al bucle.
2. **Condición**: Se evalúa la expresión de condición, si el resultado es `verdadero` el bucle continua, si es `falso` el bucle termina.
3. **Ejecución del código**: Una vez comprobado que la condición es `verdadera` se ejecutará el código que haya en el cuerpo del bucle.
4. **Actualización**: Cuando el bloque de código haya terminado de ejecutarse, si existe, se ejecutara la expresión de actualización para actualizar la variable para la proxima iteración.





### Ejemplo
```javascript
for (let i = 0; i < 5; i++) {
    console.log(i); // Imprime los números del 0 al 4
}
```

```javascript
const frutas = ['manzana', 'banana', 'pera', 'uva'];

for (let i = 0; i < frutas.length; i++) {
    console.log(frutas[i]); //Imprime las frutas de una en una
}
```

## While loop
### Descripción
El bucle while ejecuta un bloque de código mientras una condición especificada sea verdadera. Es útil cuando no sabes de antemano cuántas veces necesitas iterar.
### Syntaxis
```
while (condición) {
  // sentencia o código a ejecutar
}
```
**Sentencia**: Una sentencia es código que se ejecuta si la condición devuelve `verdadero`.

**Condición**: Es una expresión booleana (Boolean) que es evaluada antes de cada paso (iteración) por el bucle. Si esta condición es `verdadero` , las sentencias son ejecutadas. Cuando la condición es `falso`, la ejecución continúa con la siguiente sentencia luego del bucle while.


![](https://media.geeksforgeeks.org/wp-content/uploads/Loop1.png)

El bucle se inicializa comprobando una condición. Si es devuelta como `verdadera` se ejecutara el código hasta que la condición sea `falsa`.

### Ejemplo
```javascript
let i = 0;
while (i < 5) {
    console.log(i); // Imprime los números del 0 al 4
    i++;
}

```
```javascript
const frutas = ['manzana', 'banana', 'pera', 'uva'];
let index = 0;

while (index < frutas.length) {
    console.log(frutas[index]); //Imprime las frutas de una en una
    index++;
}
```

## Do-while loop
### Descripción
El bucle do while es similar al while, pero garantiza que el bloque de código se ejecute al menos una vez antes de verificar si la condición es `verdadera`.
### Syntaxis
```
do {
  // código a ejecutar
} while (condición);
```
![](https://media.geeksforgeeks.org/wp-content/uploads/loop3.png)
### Ejemplo
```javascript
let i = 0;
do {
    console.log(i); // Imprime los números del 0 al 4
    i++;
} while (i < 5);
```

```javascript
const frutas = ['manzana', 'banana', 'pera', 'uva'];
let index = 0;

do {
    console.log(frutas[index]); //Imprime los elementos del array _frutas_
    index++;
} while (index < frutas.length);
```


## For-in loop
### Descripción
El bucle for...in se utiliza para iterar sobre las propiedades enumerables de un objeto. Para cada propiedad distinta, se pueden ejecutar diferentes sentencias. No es recomendable para usar con arrays debido a que también iterará sobre las propiedades heredadas y no garantiza un orden específico.
### Syntaxis
```
for (let variable in objeto) {
  // código a ejecutar
}
```
Variable: Por cada iteración se le asigna un nombre distinto a la variable.
Objeto: Objeto cuyas propiedades enumerables (excepto `symbol`) son iteradas.

### Ejemplo
```javascript
const persona = {
    nombre: 'Mikel',
    edad: 30,
    ciudad: 'Bilbao'
};

for (const clave in persona) {
    console.log(`${clave}: ${persona[clave]}`);
}
```
```javascript
const frutas = ['manzana', 'banana', 'pera', 'uva'];

for (const fruta in frutas) {
    console.log(`${fruta}: ${frutas[fruta]}`);
}
```

## For of loop
### Descripción
El bucle **for of** se utiliza para iterar sobre elementos de objetos iterables como arrays, strings, etc. Es especialmente útil por su simplicidad y cuando necesitas acceder directamente a los valores, en lugar de los índices o claves.
### Syntaxis
```
for (let elemento of iterable) {
  // código a ejecutar
}
```
### Ejemplo
```javascript
const array = [1, 2, 3, 4, 5];
for (let value of array) {
    console.log(value); // Imprime los números del 1 al 5
}
```
```javascript
const frutas = ['manzana', 'banana', 'pera', 'uva'];

for (const fruta of frutas) {
    console.log(fruta);
}
```
## Break y Continue
### Break
La declaración `break` se utiliza para salir de un bucle antes de que haya terminado. Cuando se ejecuta break, el control de la ejecución se transfiere a la primera declaración después del bucle.

Ejemplo de break con un bucle **for**:
```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        break; // Sale del bucle cuando i es 5
    }
    console.log(i); // Imprime los números del 0 al 4
}
console.log("Bucle terminado");
```

Ejemplo de break con un bucle **while**:
```javascript
let i = 0;
while (i < 10) {
    if (i === 5) {
        break; // Sale del bucle cuando i es 5
    }
    console.log(i); // Imprime los números del 0 al 4
    i++;
}
console.log("Bucle terminado");

```
### Continue 
Cuando utilizas `continue` sin una etiqueta, finaliza la iteración actual de los bucles _while_, _do-while_ o _for_ y continúa la ejecución del bucle con la siguiente iteración. A diferencia de la instrucción `break`, `continue `no termina la ejecución del bucle por completo. En un bucle _while_, vuelve a la condición. En un bucle _for_, salta a la expresión de actualización.

Ejemplo con bucle **for**:

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 5) {
        continue; // Salta la iteración cuando i es 5
    }
    console.log(i); // Imprime los números del 0 al 9 excepto el 5
}
```
Ejemplo con bucle **while**:

```javascript
let i = 0;
while (i < 10) {
    i++;
    if (i === 5) {
        continue; // Salta la iteración cuando i es 5
    }
    console.log(i); // Imprime los números del 1 al 10 excepto el 5
}
```

# ¿Cuáles son las diferencias entre const, let y var? 
## Descripción
En JavaScript, las palabras clave `const`, `let` y `var `se utilizan para declarar variables, cada una tiene diferentes características. Elegir entre ellas depende del contexto y las necesidades específicas del código. En general, se recomienda usar `let` y `const` en lugar de `var` para evitar problemas relacionados con el ámbito y la elevación

![](https://i.ibb.co/NLWpM9G/Captura-de-pantalla-2024-06-04-143411.png)

## Var

Antes de la version ES6 Javascript, `var` era el único tipo de variable disponible
* Ámbito: El ámbito de `var` es global si se declara fuera de una función, y de función si se declara dentro de una función. No respeta el ámbito de bloque.
* Re-declaración: Permite re-declarar y re-asignar la variable dentro del mismo ámbito.
* Hoisting: Las variables declaradas con var se elevan al comienzo de la ejecución del bloque de código. Esto permite hacer referencia a variables que aun no se han declarado

### Ventajas

* Simplicidad y retrocompatibilidad con versiones antiguas de JavaScript.

### Desventajas

* Puede causar confusión y errores debido a su comportamiento de elevación y que no respeta ámbito de bloque.

### Ejemplos
1. Re-declaración:
La variable x se declara dos veces dentro de la misma función, lo cual esta permitido con `var`.
La primera vez se le asigna el valor 10, y luego se le asigna 20 después de la segunda declaración.
```Javascript
function ejemploVar() {
    // Re-declaración
    var x = 10;
    console.log(x); // 10
    var x = 20;
    console.log(x); // 20
```
2. Hoisting (Elevación):
La variable y se utiliza antes de su declaración.
Debido al hoisting, la declaración de `var` y se eleva al comienzo de la función, pero no su asignación. Por eso console.log(y) imprime undefined.

```Javascript
function ejemploVar() {
    // Hoisting
    console.log(y); // undefined (debido al hoisting)
    var y = 30;
    console.log(y); // 30
```

3. Ámbito:
La variable z se declara dentro de un bloque if.
Con `var`, el ámbito es de función, no de bloque, por lo que z es accesible fuera del if.

```Javascript
function ejemploVar() {
    // Ámbito
    if (true) {
        var z = 40;
        console.log(z); // 40
    }
    console.log(z); // 40 (z es accesible fuera del bloque if)
}
```
4. Ámbito global:
La variable globalVar se declara en el ámbito global y es accesible tanto dentro de la función pruebaGlobal como fuera de ella.

```Javascript

// Ámbito global
var globalVar = "global";
function pruebaGlobal() {
    console.log(globalVar); // "global"
}
pruebaGlobal();
console.log(globalVar); // "global"
```
## Let

* Ámbito: El ámbito de let es de bloque, lo que significa que la variable solo existe dentro del bloque en el que se declara (como dentro de llaves {}).
* Re-declaración: No permite re-declarar una variable en el mismo ámbito, pero sí permite re-asignar.
* Hoisting: Las variables declaradas con `let` se elevan, pero no se pueden usar hasta que se alcanza su declaración en el código. A esto se le llama **Temporal Dead Zone**.

### Ventajas:

* Más seguro y predecible debido al ámbito de bloque.
* Reduce errores por re-declaración accidental de variables.

### Desventajas:

* Puede ser más complejo para quienes están acostumbrados a var.

### Ejemplos

1. Re-asignación:
La variable x se declara con `let` y se le asigna el valor 10.
Luego se le reasigna el valor a 20.
```javascript
function ejemploLet() {
    // Re-asignación
    let x = 10;
    console.log(x); // 10
    x = 20;
    console.log(x); // 20

```
2.  Hoisting (Elevación):
La variable y se utiliza antes de su declaración y obtienes un ReferenceError porque `let` tiene un comportamiento de hoisting que introduce una _Temporal Dead Zone_.
Después de su declaración y asignación, se puede usar normalmente.
```javascript
function ejemploLet() {
// Hoisting
    console.log(y); // ReferenceError: Cannot access 'y' before initialization
    let y = 30;
    console.log(y); // 30
}

```

3. Ámbito:
La variable z se declara dentro de un bloque if.
Con `let`, el ámbito es de bloque, por lo que z no es accesible fuera del if, lo que produce un error si se intenta acceder a z fuera de ese bloque.
```javascript
function ejemploLet() {
 // Ámbito
    if (true) {
        let z = 40;
        console.log(z); // 40
    }
    // console.log(z); // ReferenceError: z is not defined (z no es accesible fuera del bloque if)
}

```

4. Ámbito global:
La variable globalLet se declara en el ámbito global y es accesible tanto dentro de la función pruebaGlobal como fuera de ella.
```javascript

// Ámbito global
let globalLet = "global";
function pruebaGlobal() {
    console.log(globalLet); // "global"
}
pruebaGlobal();
console.log(globalLet); // "global"

```
## Const
* Ambito: El ámbito de `const` es de bloque, similar a `let`.
* Re-declaración: No permite re-declarar ni re-asignar la variable en el mismo ámbito. Sin embargo, para los objetos y arrays, el contenido puede cambiar, pero la referencia no.
* Elevación (hoisting): Similar a `let`, las variables declaradas con `const` se elevan pero no se pueden usar hasta su declaración (Temporal Dead Zone).

### Ventajas

* Garantiza que la variable no será re-asignada, lo que puede mejorar la legibilidad y el mantenimiento del código.
* Puede evitar errores evitando que reasignemos una variable sin querer.

### Desventajas

* Puede ser restrictivo en situaciones donde se necesita re-asignar variables.

Ejemplo

1. Re-asignación:
La variable x se declara con `const` y se le asigna el valor 10.
Intentar reasignar un nuevo valor a x (descomentando x = 20;) produce un error porque const no permite re-asignar la variable después de su inicialización.
```Javascript
function ejemploConst() {
    // Re-asignación
    const x = 10;
    console.log(x); // 10
    // x = 20; // Error: No puedes reasignar una variable const.
}
```
2. Hoisting:
Igual que con `let` La variable se utiliza antes de su declaración. Obtendrás un ReferenceError porque `const` tiene un comportamiento de hoisting similar a let, que introduce una _Temporal Dead Zone_.
Después de su declaración y asignación, y se puede usar normalmente.
```Javascript
function ejemploConst() {
// Hoisting
    console.log(y); // ReferenceError: Cannot access 'y' before initialization
    const y = 30;
    console.log(y); // 30
}
```
3. Ámbito:
La variable z se declara dentro de un bloque if.
Con `const`, el ámbito es de bloque, por lo que z no es accesible fuera del if, lo que produce un ReferenceError si se intenta acceder a z fuera de ese bloque.
```javascript
 // Ámbito
    if (true) {
        const z = 40;
        console.log(z); // 40
    }
    // console.log(z); // ReferenceError: z is not defined (z no es accesible fuera del bloque if)
```
4. Ámbito global:
La variable globalConst se declara en el ámbito global y es accesible tanto dentro de la función pruebaGlobal como fuera de ella.
```Javascript
// Ámbito global
const globalConst = "global";
function pruebaGlobal() {
    console.log(globalConst); // "global"
}
pruebaGlobal();
console.log(globalConst); // "global"

```
# ¿Qué es una función de flecha?
## ¿Qué es?
Las funciones flecha en Javascript son otra forma de definir funciones con una sintaxis más concisa y fácil de leer. Igual que la expresión de función, se trata de una función anónima asociada a una variable.
## Sintaxis

![](https://edteam-media.s3.amazonaws.com/blogs/original/d7917c74-9eb9-495e-bd1f-2f9a2a6a3895.png)

La sintaxis básica siguiente:
```
(param1, param2, ..., paramN) => { // cuerpo de la función }
```
Si solo hay un parámetro, se pueden omitir los paréntesis:
```
param => { // cuerpo de la función }
```
Si el cuerpo de la función solo tiene una expresión, se pueden omitir las llaves y el return:
```
(param1, param2, ..., paramN) => expresión

```

## Ejemplos
1. Función básica

Esta seria la sintaxis de una función suma sencilla:
```javascript
function suma(a, b) {
    return a + b;
}
console.log(suma(2, 3)); // 5

```
En la forma tradicional, se utiliza la palabra clave _function_ seguida del nombre de la función, los parámetros entre paréntesis y el cuerpo de la función entre llaves {}.

Esta seria la misma función con la sintaxis de una función flecha:
```javascript
const suma = (a, b) => {
    return a + b;
};
console.log(suma(2, 3)); // 5

```
Las funciones flecha se definen usando el simbolo `=>` y prescinden de la palabra clave _function_


2. Función con una sola expresión
```javascript
const multiplicar = (a, b) => a * b;
console.log(multiplicar(5, 3)); // 15

```
Si la función flecha solo realiza una única operación o devuelve un valor, se pueden omitir las llaves {} y el return, ya que el retorno es implícito.

3. Función sin parámetros
```javascript
const saludar = () => console.log("Hola, mundo!");
saludar(); // Hola, mundo!

```
Las funciones flecha sin parámetros definen de manera muy sencilla. Simplemente se usan paréntesis vacíos antes de la flecha `=>`

4. Función con un solo parámetro
```javascript
const esPar = num => num % 2 === 0;
console.log(esPar(4)); // true
console.log(esPar(7)); // false

```
Las funciones flecha con un solo parámetro son aún más concisas, ya que los paréntesis alrededor del parámetro se pueden omitir.

# Deconstrucción de variables
## ¿Què es?
La deconstrucción de variables en JavaScript, también conocida como **destructuring assignment**, es una característica introducida en ES6 que permite extraer valores de arrays o propiedades de objetos en variables distintas de manera concisa y legible.
La deconstrucción de variables en JavaScript es una herramienta muy útil que simplifica la extracción de valores de arrays y objetos, haciendo que el código sea más limpio y fácil de entender. Se puede utilizar en una variedad de contextos, desde asignaciones simples hasta parámetros de funciones.

## Operadores Rest y Spread
En JavaScript, los operadores `rest` y `spread` se utilizan para manejar colecciones de datos como arrays y objetos.
### Operador Rest
El operador rest se utiliza en las funciones para agrupar múltiples argumentos en un solo array. También se puede usar en la desestructuración de arrays y objetos para capturar el resto de los elementos o propiedades. Mas abajo veremos un ejemplo de uso de `...rest` en desestructuración de variables

### Operador Spread
El operador spread se utiliza para expandir elementos de un array u objeto en lugares donde se esperan múltiples elementos, como en llamadas a funciones, arrays o incluso objetos.

## Ejemplos de deconstrucción de variables
### Deconstrucción de Arrays
Con la deconstrucción de arrays, puedes asignar elementos de un array a variables individuales fácilmente.

Ejemplo:
```javascript
const numeros = [1, 2, 3];
const [a, b, c] = numeros;
console.log(a); // 1
console.log(b); // 2
console.log(c); // 3

```
Asigna los valores del array numeros a las variables a, b y c.

Ignorar elementos:

```javascript
const numeros = [1, 2, 3, 4];
const [a, , c] = numeros;
console.log(a); // 1
console.log(c); // 3
```
Asigna el primer y tercer elemento del array numeros a a y c, ignorando el segundo elemento.

Operador rest:

```javascript
const numeros = [1, 2, 3, 4, 5];
const [a, b, ...resto] = numeros;
console.log(a); // 1
console.log(b); // 2
console.log(resto); // [3, 4, 5]

```
Asigna los primeros dos elementos a a y b, y el resto de los elementos a resto como un nuevo array.

## Deconstrucción de Objetos
Con la deconstrucción de objetos, puedes asignar propiedades de un objeto a variables con nombres específicos.

Ejemplo básico:

```javascript
const persona = { nombre: 'Juan', edad: 30 };
const { nombre, edad } = persona;
console.log(nombre); // Juan
console.log(edad); // 30

```
Extrae las propiedades nombre y edad del objeto persona en variables con los mismos nombres.

Asignar a variables con nombres diferentes:

```javascript
const persona = { nombre: 'Mikel', edad: 30 };
const { nombre: n, edad: e } = persona;
console.log(n); // Mikel
console.log(e); // 30

```
Asigna las propiedades nombre y edad del objeto persona a variables n y e.

Valores por defecto:
```javascript
const persona = { nombre: 'Mikel' };
const { nombre, edad = 25 } = persona;
console.log(nombre); // Juan
console.log(edad); // 25

```
Asigna nombre del objeto persona y establece edad en 25 si no existe en el objeto.

Anidación de objetos:
```javascript
const persona = { nombre: 'Mikel', direccion: { ciudad: 'Bilbao', pais: 'España' } };
const { nombre, direccion: { ciudad, pais } } = persona;
console.log(nombre); // Mikel
console.log(ciudad); // Bilbao
console.log(pais); // España

```
Extrae nombre, ciudad y país del objeto persona y su propiedad anidada dirección.

Operador rest en objetos:

```javascript
const persona = { nombre: 'Mikel', edad: 30, profesion: 'Ingeniero' };
const { nombre, ...otrosDatos } = persona;
console.log(nombre); // Mikel
console.log(otrosDatos); // { edad: 30, profesion: 'Ingeniero' }

```
Asigna nombre y agrupa las demás propiedades del objeto persona en otrosDatos.

## Deconstrucción en Funciones
La deconstrucción también es útil en parámetros de funciones para extraer valores directamente al recibir argumentos.

Arrays en funciones:
```javascript
function suma([a, b]) {
    return a + b;
}
console.log(suma([1, 2])); // 3

```
Desestructura un array de dos elementos como parámetros a y b dentro de la función.

Objetos en funciones:
```javascript
function saludar({ nombre, edad }) {
    console.log(`Hola, me llamo ${nombre} y tengo ${edad} años.`);
}
const persona = { nombre: 'Mikel', edad: 30 };
saludar(persona); // Hola, me llamo Mikel y tengo 30 años.

```
Desestructura un objeto para extraer nombre y edad como parámetros de la función.


# Operador de extensión
## ¿Qué es?
El operador de extensión (spread operator) en JavaScript, representado por `...`, es una característica que Permite expandir elementos de iterables (como arrays o strings) en lugares donde se esperan cero o más argumentos (en llamadas a funciones) o elementos (en arrays literales) o pares clave-valor (en objetos literales). En JavaScript es una herramienta versátil que simplifica muchas operaciones comunes con arrays, objetos y funciones. Permite copiar y combinar arrays y objetos de manera limpia y concisa, pasar argumentos a funciones de manera más flexible, y trabajar con strings como si fueran arrays. Su uso puede hacer el código más legible y reducir la necesidad de métodos más complejos o manuales para manipular datos.

## Sintaxis
El operador de extensión se representa con tres puntos `...` antes del objeto a expandir. Su sintaxis y uso varían dependiendo del contexto en el que se aplique

### 1. En Arrays:
```javascript
const nuevoArray = [...arrayExistente];
const combinado = [...array1, ...array2];
const extendido = [elemento1, ...arrayExistente, elemento2];

```
### 2. En Objetos:
```javascript
const nuevoObjeto = { ...objetoExistente };
const combinado = { ...obj1, ...obj2 };
const extendido = { ...objetoExistente, nuevaPropiedad: valor };

```
### 3. En Funciones:
```javascript
funcion(...arrayComoArgumentos);

```
### 4. En strings:
```javascript
const caracteres = [...string];

```
## Ejemplos del operador de extensión

### 1. En Arrays
El operador de extensión se puede usar para copiar y combinar arrays.

```javascript
const arrayOriginal = [1, 2, 3];
const arrayCopiado = [...arrayOriginal];
console.log(arrayCopiado); // [1, 2, 3]

```

```javascript
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];
const arrayCombinado = [...array1, ...array2];
console.log(arrayCombinado); // [1, 2, 3, 4, 5, 6]

```
Añadir elementos a un array:
```javascript
const arrayBase = [1, 2, 3];
const arrayExtendido = [0, ...arrayBase, 4];
console.log(arrayExtendido); // [0, 1, 2, 3, 4]

```
### 2. En Objetos
El operador de extensión se puede usar para copiar y combinar objetos.

```javascript
const objOriginal = { a: 1, b: 2 };
const objCopiado = { ...objOriginal };
console.log(objCopiado); // { a: 1, b: 2 }

```

```javascript
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const objCombinado = { ...obj1, ...obj2 };
console.log(objCombinado); // { a: 1, b: 2, c: 3, d: 4 }

```
Tambien se puede usar para añadir o extender las propiedades de un objeto

```javascript
const objBase = { a: 1, b: 2 };
const objExtendido = { ...objBase, b: 3, c: 4 };
console.log(objExtendido); // { a: 1, b: 3, c: 4 }

```
### 3. En Llamadas a Funciones
El operador de extensión se puede usar para pasar elementos de un array como argumentos separados a una función.

```javascript
function sumar(a, b, c) {
    return a + b + c;
}
const numeros = [1, 2, 3];
console.log(sumar(...numeros)); // 6

```
Usando Math para que nos devuelva el número mas alto:

```javascript
const numeros = [1, 2, 3, 4, 5];
console.log(Math.max(...numeros)); // 5

```
### 4. En Strings
El operador de extensión se puede usar para convertir un string en una lista de caracteres individuales.

```javascript
const string = "hola";
const caracteres = [...string];
console.log(caracteres); // ['h', 'o', 'l', 'a']
```

# La programación orientada a objetos

En el mundo de la programación, la POO es un paradigma que ha ganado una gran popularidad en los últimos años debido a su capacidad para crear aplicaciones más robustas, flexibles y fáciles de mantener. Esta metodología de desarrollo se basa en la idea de que los programas se pueden organizar como una colección de objetos interconectados, cada uno con su propio conjunto de datos y funcionalidades.

La Programación Orientada a Objetos (POO) es un paradigma de programación, es decir, un modelo o un estilo de programación que nos da unas guías sobre cómo trabajar con él. Se basa en el concepto de clases y objetos. Este tipo de programación se utiliza para estructurar un programa de software en piezas simples y reutilizables de planos de código (clases) para crear instancias individuales de objetos.

Con el paradigma de Programación Orientado a Objetos lo que buscamos es dejar de centrarnos en la lógica pura de los programas, para empezar a pensar en objetos, lo que constituye la base de este paradigma. Esto nos ayuda muchísimo en sistemas grandes, ya que en vez de pensar en funciones, pensamos en las relaciones o interacciones de los diferentes componentes del sistema.

Un programador diseña un programa de software organizando piezas de información y comportamientos relacionados en una plantilla llamada clase. Luego, se crean objetos individuales a partir de la plantilla de clase. Todo el programa de software se ejecuta haciendo que varios objetos interactúen entre sí para crear un programa más grande.

## Claves de la Programación orientada a objetos

La POO se inspira en la forma en que percibimos y entendemos el mundo que nos rodea. Imagina que estás construyendo un sistema de gestión de una biblioteca. En lugar de pensar en términos de algoritmos y estructuras de datos, la POO te invita a considerar las entidades que existen en el contexto de la biblioteca, como libros, bibliotecarios y usuarios.

En este enfoque, cada una de estas entidades se convierte en un objeto, con propiedades (datos) y comportamientos (funcionalidades). Por ejemplo, un objeto «Libro» puede tener atributos como el título, el autor y el año de publicación, así como métodos para obtener información sobre el libro, prestarlo o devolverlo a la biblioteca.

La clave de la POO radica en la interacción entre estos objetos. Pueden comunicarse entre sí enviándose mensajes y colaborando para lograr un objetivo común. Por ejemplo, un objeto «Usuario» podría enviar un mensaje al objeto «Libro» para solicitar su préstamo, y este último respondería actualizando su estado interno.

## Clases, objetos e instancias

Cómo se crean los programas orientados a objetos? Resumiendo mucho, consistiría en hacer clases y crear objetos a partir de estas clases. Las clases forman el modelo a partir del que se estructuran los datos y los comportamientos.

El primer y más importante concepto de la POO es la distinción entre clase y objeto.

n ejemplo sencillo de un objeto, como decíamos antes, podría ser un animal. Un animal tiene una edad, por lo que creamos un nuevo atributo de ‘edad’ y, además, puede envejecer, por lo que definimos un nuevo método. Datos y lógica. Esto es lo que se define en muchos programas como la definición de una clase, que es la definición global y genérica de muchos objetos.

Una clase es una plantilla. Define de manera genérica cómo van a ser los objetos de un determinado tipo. Por ejemplo, una clase para representar a animales puede llamarse ‘animal’ y tener una serie de atributos, como ‘nombre’ o ‘edad’ (que normalmente son propiedades), y una serie con los comportamientos que estos pueden tener, como caminar o comer, y que a su vez se implementan como métodos de la clase (funciones).

Un ejemplo sencillo de un objeto, como decíamos antes, podría ser un animal. Un animal tiene una edad, por lo que creamos un nuevo atributo de ‘edad’ y, además, puede envejecer, por lo que definimos un nuevo método. Datos y lógica. Esto es lo que se define en muchos programas como la definición de una clase, que es la definición global y genérica de muchos objetos.

Con la clase se pueden crear instancias de un objeto, cada uno de ellos con sus atributos definidos de forma independiente. Con esto podríamos crear un gato llamado Paco, con 3 años de edad, y otro animal, este tipo perro y llamado Pancho, con una de edad de 4 años. Los dos están definidos por la clase animal, pero son dos instancias distintas. Por lo tanto, llamar a sus métodos puede tener resultados diferentes. Los dos comparten la lógica, pero cada uno tiene su estado de forma independiente.

![](https://profile.es/wp-content/media/POO.jpg)

## 4 Principios de la Programación Orientada a Objetos 
### La encapsulación
La encapsulación contiene toda la información importante de un objeto dentro del mismo y solo expone la información seleccionada al mundo exterior. 
Esta propiedad permite asegurar que la información de un objeto esté oculta para el mundo exterior, agrupando en una Clase las características o atributos que cuentan con un acceso privado, y los comportamientos o métodos que presentan un acceso público.

La encapsulación de cada objeto es responsable de su propia información y de su propio estado. La única forma en la que este se puede modificar es mediante los propios métodos del objeto. Por lo tanto, los atributos internos de un objeto deberían ser inaccesibles desde fuera, pudiéndose modificar sólo llamando a las funciones correspondientes. Con esto conseguimos mantener el estado a salvo de usos indebidos o que puedan resultar inesperados. 

Usamos de ejemplo un coche para explicar la encapsulación. El coche comparte información pública a través de las luces de freno o intermitentes para indicar los giros (interfaz pública). Por el contrario, tenemos la interfaz interna, que sería el mecanismo propulsor del coche, que está oculto bajo el capó. Cuando se conduce un automóvil es necesario indicar a otros conductores tus movimientos, pero no exponer datos privados sobre el tipo de carburante o la temperatura del motor, ya que son muchos datos, lo que confundiría al resto de conductores.

### La abstracción
La abstracción es cuando el usuario interactúa solo con los atributos y métodos seleccionados de un objeto, utilizando herramientas simplificadas de alto nivel para acceder a un objeto complejo.

En la programación orientada a objetos, los programas suelen ser muy grandes y los objetos se comunican mucho entre sí. El concepto de abstracción facilita el mantenimiento de un código de gran tamaño, donde a lo largo del tiempo pueden surgir diferentes cambios.

Así, la abstracción se basa en usar cosas simples para representar la complejidad. Los objetos y las clases representan código subyacente, ocultando los detalles complejos al usuario. Por consiguiente, supone una extensión de la encapsulación. Siguiendo con el ejemplo del coche, no es necesario que conozcas todos los detalles de cómo funciona el motor para poder conducirlo.

### La herencia
La herencia define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias. A través de la definición en una clase de los atributos y comportamientos básicos, se pueden crear clases secundarias, ampliando así la funcionalidad de la clase principal y agregando atributos y comportamientos adicionales.

Volviendo al ejemplo de los animales, se puede usar una sola clase de animal y agregar un atributo de tipo de animal que especifique el tipo de animal. Los diferentes tipos de animales necesitarán diferentes métodos, por ejemplo, las aves deben poder poner huevos y los peces, nadan. Incluso cuando los animales tienen un método en común, como moverse, la implementación necesitaría muchas declaraciones «si» para garantizar el comportamiento de movimiento correcto. Por ejemplo, las ranas saltan, mientras que las serpientes se deslizan. El principio de herencia nos permite solucionar este problema.

### El polimorfismo
El polimorfismo consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Es la capacidad de presentar la misma interfaz para diferentes formas subyacentes o tipos de datos. Al utilizar la herencia, los objetos pueden anular los comportamientos principales compartidos, con comportamientos secundarios específicos. El polimorfismo permite que el mismo método ejecute diferentes comportamientos de dos formas: anulación de método y sobrecarga de método.

![](https://i0.wp.com/assemblerinstitute.com/wp-content/uploads/2023/01/2A0F0672-229A-49E3-8F13-8B8F12FE4106.jpg?resize=1024%2C768&ssl=1)

## Beneficios de la POO
* **Modularidad:** Las clases permiten organizar el código en módulos independientes.
* **Reutilización de código:** La herencia y los métodos reutilizables permiten aprovechar el código existente.
* **Mantenibilidad:** El encapsulamiento facilita el mantenimiento y la evolución del software.
* **Escalabilidad:** La POO facilita la creación de aplicaciones grandes y complejas mediante la organización en objetos y clases.

## Ejemplo en JavaScript
JavaScript, aunque no es puramente orientado a objetos como otros lenguajes (por ejemplo, Java o C++), admite la programación orientada a objetos mediante el uso de clases y prototipos.

Definiendo una Clase y Creando Objetos:

```javascript
// Definición de la clase Persona
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre;
        this.edad = edad;
    }

    // Método de la clase
    saludar() {
        console.log(`Hola, soy ${this.nombre} y tengo ${this.edad} años.`);
    }
}

// Crear un objeto (instancia) de la clase Persona
const persona1 = new Persona("Juan", 30);
persona1.saludar(); // Hola, soy Juan y tengo 30 años.

const persona2 = new Persona("María", 25);
persona2.saludar(); // Hola, soy María y tengo 25 años.

```
Herencia:

```javascript
// Definición de la clase Estudiante que hereda de Persona
class Estudiante extends Persona {
    constructor(nombre, edad, grado) {
        super(nombre, edad); // Llamada al constructor de la superclase
        this.grado = grado;
    }

    // Método sobrescrito
    saludar() {
        console.log(`Hola, soy ${this.nombre}, tengo ${this.edad} años y estoy en el grado ${this.grado}.`);
    }
}

const estudiante1 = new Estudiante("Ana", 22, "tercer año");
estudiante1.saludar(); // Hola, soy Ana, tengo 22 años y estoy en el grado tercer año.

```
# Promesas en Javascript

Las promesas en JavaScript son una forma de manejar operaciones asíncronas. Una promesa representa un valor que puede estar disponible ahora, en el futuro o nunca. Las promesas tienen tres estados:

1. **Pendiente (Pending):** Estado inicial, no cumplida ni rechazada.
1. **Cumplida (Fulfilled):** La operación asíncrona se completó con éxito y la promesa tiene un valor resultante.
1. **Rechazada (Rejected):** La operación asíncrona falló y la promesa tiene un motivo del fallo.

![](https://i.ibb.co/d5X2kN5/promises.png)

## Creación de una Promesa

Para crear una promesa, se usa el constructor `Promise`, que toma una función ejecutora con dos parámetros: `resolve` y `reject`. Esta función ejecutora se ejecuta inmediatamente y se utiliza para decidir el resultado de la promesa.

```javascript
const miPromesa = new Promise((resolve, reject) => {
    // Operación asíncrona, por ejemplo, una llamada a una API
    let exito = true; // Simula el resultado de la operación

    if (exito) {
        resolve("Operación exitosa!");
    } else {
        reject("Ocurrió un error.");
    }
});

```

### Consumo de una Promesa
Para consumir una promesa, se usan los métodos `then` y `catch`. El método then se ejecuta cuando la promesa se cumple y el método catch se ejecuta cuando la promesa se rechaza.

```javascript
miPromesa
    .then((resultado) => {
        console.log(resultado); // Operación exitosa!
    })
    .catch((error) => {
        console.log(error); // Ocurrió un error.
    });

```
Ejemplo Completo con una Operación Asíncrona (setTimeout)

```javascript
const miPromesa = new Promise((resolve, reject) => {
    setTimeout(() => {
        let exito = true; // Simula el resultado de una operación asíncrona

        if (exito) {
            resolve("Operación completada después de 2 segundos");
        } else {
            reject("Ocurrió un error después de 2 segundos");
        }
    }, 2000);
});

miPromesa
    .then((resultado) => {
        console.log(resultado); // Operación completada después de 2 segundos
    })
    .catch((error) => {
        console.log(error); // Ocurrió un error después de 2 segundos
    });

```

### Encadenamiento de Promesas
Las promesas se pueden encadenar para manejar múltiples operaciones asíncronas en secuencia. Cada `then` devuelve una nueva promesa, lo que permite encadenar más operaciones.

```javascript
const miPromesa = new Promise((resolve, reject) => {
    resolve(10);
});

miPromesa
    .then((valor) => {
        console.log(valor); // 10
        return valor * 2;
    })
    .then((nuevoValor) => {
        console.log(nuevoValor); // 20
        return nuevoValor * 3;
    })
    .then((ultimoValor) => {
        console.log(ultimoValor); // 60
    })
    .catch((error) => {
        console.log(error);
    });

```
## Métodos de Promesas

### Promise.all
`Promise.all` se utiliza para ejecutar múltiples promesas en paralelo y esperar a que todas se resuelvan.

```javascript
const promesa1 = Promise.resolve(5);
const promesa2 = new Promise((resolve) => setTimeout(resolve, 100, 'foo'));
const promesa3 = 42;

Promise.all([promesa1, promesa2, promesa3]).then((valores) => {
    console.log(valores); // [5, 'foo', 42]
});

```

### Promise.race
`Promise.race` devuelve una promesa que se resuelve o rechaza tan pronto como una de las promesas del iterable se resuelve o rechaza.

```javascript
const promesa1 = new Promise((resolve) => setTimeout(resolve, 500, 'one'));
const promesa2 = new Promise((resolve) => setTimeout(resolve, 100, 'two'));

Promise.race([promesa1, promesa2]).then((valor) => {
    console.log(valor); // two (promesa2 se resuelve primero)
});

```

### Promise.allSettled
`Promise.allSettled` espera a que todas las promesas dadas se cumplan o se rechacen, y devuelve una promesa que se resuelve con una matriz de objetos que describen el resultado de cada promesa.

```javascript
const promesa1 = Promise.resolve(5);
const promesa2 = new Promise((resolve, reject) => setTimeout(reject, 100, 'error'));

Promise.allSettled([promesa1, promesa2]).then((resultados) => {
    resultados.forEach((resultado) => console.log(resultado.status));
    // fulfilled
    // rejected
});

```
![](https://blog.risingstack.com/wp-content/uploads/2021/06/async-await-nodejs-1024x486.png)

# Async y Await
## ¿Que son?
`async` y `await` son palabras clave en JavaScript que facilitan el trabajo con operaciones asincrónicas, evitando la necesidad de encadenar múltiples promesas con `.then()` y `.catch()`.

## Async
La palabra clave `async` se usa para declarar una función asíncrona. Una función marcada con `async` devuelve una promesa, y dentro de esta función puedes usar `await` para esperar a que una promesa se resuelva.

Las funciones `async`: Declaran que la función es asíncrona y, por lo tanto, devuelve una promesa automáticamente. Si la función retorna un valor, JavaScript lo envolverá en una promesa resuelta; si arroja un error, la promesa será rechazada.

## Await
La palabra clave `await` se usa dentro de una función asíncrona para pausar la ejecución de la función hasta que la promesa proporcionada se resuelva o rechace. `await` solo puede usarse dentro de funciones marcadas con `async`.

`await` Pausa la ejecución de la función asíncrona y espera la resolución de la promesa. Una vez que la promesa se resuelve, `await` devuelve el valor de la promesa resuelta. Si la promesa es rechazada, `await` arroja el valor del rechazo.

## Beneficios de Async y Await

* Legibilidad: El código asíncrono escrito con async y await se parece más al código sincrónico, lo que mejora su legibilidad y mantenimiento.
* Manejo de Errores: Se puede usar try y catch para manejar errores de manera más clara y estructurada.
* Evitación de Callback Hell: El uso de async y await ayuda a evitar la anidación excesiva de callbacks, haciendo el flujo de control más simple y limpio.


### Ejemplos

Uso básico de `async` y `await`

Este ejemplo muestra cómo usar `await` para pausar la ejecución de una función asíncrona hasta que una promesa se resuelva, simulando una operación que toma tiempo en completarse.

```javascript
// Simula una operación asíncrona que toma 2 segundos en completarse
function esperar(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}

async function ejemploAsyncAwait() {
    console.log("Esperando 2 segundos...");
    await esperar(2000); // Pausa la ejecución durante 2 segundos
    console.log("¡Listo!");
}

ejemploAsyncAwait();

```

Aquí podemos ver como manejar múltiples operaciones asíncronas en paralelo y esperar a que todas se completen antes de proceder, lo que es útil cuando se necesitan varios recursos simultáneamente.

```javascript
async function operacionesMultiples() {
    try {
        const [respuesta1, respuesta2] = await Promise.all([
            fetch('https://jsonplaceholder.typicode.com/posts/1'),
            fetch('https://jsonplaceholder.typicode.com/posts/2')
        ]);

        const datos1 = await respuesta1.json();
        const datos2 = await respuesta2.json();

        console.log("Datos 1:", datos1);
        console.log("Datos 2:", datos2);
    } catch (error) {
        console.error("Error en las operaciones múltiples:", error);
    }
}

operacionesMultiples();

```


