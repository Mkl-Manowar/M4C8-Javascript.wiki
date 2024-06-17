### Qué tipo de bucles hay en JS?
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

### ¿Cuáles son las diferencias entre const, let y var? 

### ¿Qué es una función de flecha? 

### ¿Qué es la desestructuración variable? 

### ¿Qué hace el operador de extensión JS? 

### ¿Qué es la programación orientada a objetos? 

### ¿Qué es una promesa JS? 

### ¿Qué hacen async y await por nosotros? 
