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

# ¿Qué es la desestructuración variable? 

# ¿Qué hace el operador de extensión JS? 

# ¿Qué es la programación orientada a objetos? 

# ¿Qué es una promesa JS? 

# ¿Qué hacen async y await por nosotros? 
