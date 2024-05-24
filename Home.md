CHECKPOINT 8

**01 ¿Qué tipo de bucles hay en JS?**

Los bucles son una parte fundamental de la programación, permitiendo la ejecución repetida de un bloque de código mientras se cumpla una condición específica. En JavaScript, existen varios tipos de bucles que pueden ser utilizados en diferentes escenarios. En esta guía, exploraremos cada tipo de bucle en detalle, incluyendo su sintaxis, ejemplos prácticos y cuándo es más apropiado usar cada uno.

**1. Bucle for**

**Descripción**

El bucle **for** es ideal cuando conoces de antemano cuántas veces deseas ejecutar un bloque de código. Se compone de tres partes: la inicialización, la condición y el incremento/decremento.

**Sintaxis**

**for (inicialización; condición; incremento) {**

`  `**// Código a ejecutar en cada iteración**

**}**
### **Ejemplo**
**for (let i = 0; i < 5; i++) {**

`  `**console.log(i); // Imprime los números del 0 al 4**

**}**
### **Caso de Uso**
El bucle **for** es útil cuando se necesita iterar un número fijo de veces. Por ejemplo, para recorrer un array de longitud conocida.
## **2. Bucle while**
### **Descripción**
El bucle **while** ejecuta un bloque de código mientras una condición especificada sea verdadera. Es útil cuando no se sabe cuántas veces se necesita iterar.
### **Sintaxis**
**while (condición) {**

`  `**// Código a ejecutar en cada iteración**

**}**

### **Ejemplo**
**let i = 0;**

**while (i < 5) {**

`  `**console.log(i); // Imprime los números del 0 al 4**

`  `**i++;**

**}**
### **Caso de Uso**
El bucle **while** es adecuado cuando la cantidad de iteraciones depende de una condición que se evalúa durante la ejecución del bucle.
## **3. Bucle do...while**
### **Descripción**
El bucle **do...while** es similar al bucle **while**, pero garantiza que el bloque de código se ejecute al menos una vez antes de evaluar la condición.
### **Sintaxis**
**do {**

`  `**// Código a ejecutar en cada iteración**

**} while (condición);**
### **Ejemplo**
**let i = 0;**

**do {**

`  `**console.log(i); // Imprime los números del 0 al 4**

`  `**i++;**

**} while (i < 5);**
### **Caso de Uso**
El bucle **do...while** es útil cuando se desea que el bloque de código se ejecute al menos una vez, independientemente de la condición.
## **4. Bucle for...in**
### **Descripción**
El bucle **for...in** se utiliza para iterar sobre las propiedades enumerables de un objeto. Es particularmente útil para recorrer las claves de un objeto.
### **Sintaxis**
**for (variable in objeto) {**

`  `**// Código a ejecutar en cada iteración**

**}**
### **Ejemplo**
**const objeto = {a: 1, b: 2, c: 3};**

**for (let clave in objeto) {**

`  `**console.log(clave, objeto[clave]); // Imprime "a 1", "b 2", "c 3"**

**}**
### **Caso de Uso**
El bucle **for...in** es ideal para recorrer todas las propiedades de un objeto sin importar su cantidad.
## **5. Bucle for...of**
### **Descripción**
El bucle **for...of** se usa para iterar sobre objetos iterables (como arrays, strings, Map, Set, etc.). Es más adecuado para recorrer valores de elementos.
### **Sintaxis**
**for (variable of iterable) {**

`  `**// Código a ejecutar en cada iteración**

**}**
### **Ejemplo**
**const array = [10, 20, 30];**

**for (let valor of array) {**

`  `**console.log(valor); // Imprime "10", "20", "30"**

**}**
### **Caso de Uso**
El bucle **for...of** es preferido cuando se desea acceder directamente a los valores de un array o cualquier otro objeto iterable.
## **Manejo de Errores en Bucles Asíncronos**
Cuando trabajamos con bucles en operaciones asíncronas, es crucial manejar los errores adecuadamente. Aquí exploramos cómo hacerlo con **try...catch** en combinación con **async/await**.
### **Ejemplo Completo con async/await y try...catch**
#### *Código de Ejemplo*
**async function obtenerDatos() {**

`  `**try {**

`    `**const respuesta = await fetch('https://api.dailysmarty.com/posts');**

`    `**const datos = await respuesta.json();**

`    `**console.log(datos);**

`  `**} catch (error) {**

`    `**console.error('Error al obtener datos:', error);**

`  `**}**

`  `**try {**

`    `**const respuesta = await fetch('https://api.github.com/users/tu-usuario/repos');**

`    `**const repos = await respuesta.json();**

`    `**console.log(repos);**

`  `**} catch (error) {**

`    `**console.error('Error al obtener repos:', error);**

`  `**}**

**}**

**obtenerDatos();**
### **Explicación**
1. **Primera Solicitud**:
   1. Intenta obtener datos de la API **DailySmarty**.
   1. Si falla, captura el error y lo muestra en la consola.
1. **Segunda Solicitud**:
   1. Intenta obtener repositorios de la API de GitHub.
   1. Si falla, captura el error y lo muestra en la consola.
### **Imagen Representativa**
## **Consideraciones Finales**
- **Optimización**: Asegúrate de elegir el bucle adecuado según la estructura de datos y la tarea que deseas realizar.
- **Legibilidad**: Utiliza bucles que hagan tu código más legible y mantenible.
- **Rendimiento**: En grandes volúmenes de datos, ciertos bucles pueden ser más eficientes que otros.
### **Ejercicio Práctico**
Intenta implementar un programa que recorra un array de números y calcule la suma de todos sus elementos usando cada uno de los tipos de bucles descritos.

**const numeros = [1, 2, 3, 4, 5];**

**// Usando bucle for**

**let sumaFor = 0;**

**for (let i = 0; i < numeros.length; i++) {**

`  `**sumaFor += numeros[i];**

**}**

**console.log('Suma con for:', sumaFor);**

**// Usando bucle while**

**let sumaWhile = 0;**

**let i = 0;**

**while (i < numeros.length) {**

`  `**sumaWhile += numeros[i];**

`  `**i++;**

**}**

**console.log('Suma con while:', sumaWhile);**

**// Usando bucle do...while**

**let sumaDoWhile = 0;**

**let j = 0;**

**do {**

`  `**sumaDoWhile += numeros[j];**

`  `**j++;**

**} while (j < numeros.length);**

**console.log('Suma con do...while:', sumaDoWhile);**

**// Usando bucle for...in**

**let sumaForIn = 0;**

**for (let indice in numeros) {**

`  `**sumaForIn += numeros[indice];**

**}**

**console.log('Suma con for...in:', sumaForIn);**

**// Usando bucle for...of**

**let sumaForOf = 0;**

**for (let valor of numeros) {**

`  `**sumaForOf += valor;**

**}**

**console.log('Suma con for...of:', sumaForOf);**

**Conclusión**

Los bucles son herramientas poderosas en JavaScript que permiten realizar tareas repetitivas de manera eficiente y controlada. Entender cuándo y cómo usar cada tipo de bucle es esencial para escribir código limpio, eficiente y libre de errores. A través de esta guía, ahora tienes una comprensión profunda de los diferentes tipos de bucles en JavaScript y cómo aplicarlos en tus proyectos.

**02 ¿Cuáles son las diferencias entre const, let y var?**

JavaScript ofrece tres maneras principales de declarar variables: **var**, **let** y **const**. Cada una tiene sus propias características y comportamientos específicos. A continuación, se detallan las diferencias entre ellas de manera completa y detallada, con ejemplos y explicaciones gráficas.

-----
## **var**
### **Características**
1. **Ámbito de función**: Las variables declaradas con **var** tienen ámbito de función, lo que significa que están disponibles dentro de la función en la que se declaran.
1. **Hoisting**: Las declaraciones con **var** son "elevadas" (hoisted) al inicio de su contexto, lo que permite su uso antes de su declaración.
1. **Redefinición y reasignación**: Se puede redefinir y reasignar una variable declarada con **var**.
### **Ejemplo**
### **function ejemploVar() {**
### `    `**console.log(a); // undefined debido a hoisting**
### `    `**var a = 10;**
### `    `**console.log(a); // 10**
### **}**
### **ejemploVar();**
En este ejemplo, la declaración de **a** se eleva al inicio de la función, pero su asignación de valor sigue ocurriendo en la línea original.
### **Hoisting Visual**
-----
## **let**
### **Características**
1. **Ámbito de bloque**: Las variables declaradas con **let** tienen ámbito de bloque, lo que significa que solo están disponibles dentro del bloque **{}** donde se declaran.
1. **No se eleva igual que var**: Aunque **let** también es elevado, no se puede acceder a la variable antes de su declaración en el código.
1. **Reasignación permitida, redefinición no permitida**: Se puede reasignar una variable declarada con **let**, pero no se puede redeclarar en el mismo ámbito.
### **Ejemplo**
### **function ejemploLet() {**
### `    `**console.log(b); // ReferenceError: b is not defined**
### `    `**let b = 20;**
### `    `**console.log(b); // 20**
### **}**
### **ejemploLet();**
Aquí, **b** no está disponible antes de su declaración debido al ámbito de bloque y la forma en que **let** maneja el hoisting.
### **Ámbito de Bloque Visual**
-----
## **const**
### **Características**
1. **Ámbito de bloque**: Al igual que **let**, las variables declaradas con **const** tienen ámbito de bloque.
1. **No se puede reasignar ni redeclarar**: Una vez que una variable es declarada con **const**, no se puede cambiar su valor ni redeclarar en el mismo ámbito.
1. **Debe ser inicializada**: Las variables **const** deben ser inicializadas en el momento de su declaración.
### **Ejemplo**
### **function ejemploConst() {**
### `    `**const c = 30;**
### `    `**console.log(c); // 30**
### `    `**c = 40; // TypeError: Assignment to constant variable.**
### **}**
### **ejemploConst();**
En este caso, **c** no puede ser reasignada después de su inicialización.
### **Const Visual**
-----
## **Comparación de Ámbitos y Hoisting**
### **Ámbito de Bloque vs. Ámbito de Función**
- **Ámbito de función (var)**: La variable existe dentro de toda la función.
- **Ámbito de bloque (let y const)**: La variable existe solo dentro del bloque **{}** donde se declara.
### **Hoisting**
- **var**: La declaración se eleva y la variable se inicializa con **undefined**.
- **let y const**: La declaración se eleva, pero no se puede acceder a la variable antes de la línea de declaración en el código.
### **Ejemplo Comparativo**
### **function comparacion() {**
### `    `**if (true) {**
### `        `**var x = 1;**
### `        `**let y = 2;**
### `        `**const z = 3;**
### `    `**}**
### `    `**console.log(x); // 1 (ámbito de función)**
### `    `**console.log(y); // ReferenceError: y is not defined (ámbito de bloque)**
### `    `**console.log(z); // ReferenceError: z is not defined (ámbito de bloque)**
### **}**
### **comparacion();**
## **Buenas Prácticas**
1. **Prefiere const por defecto**: Declara las variables como **const** a menos que necesites reasignarlas.
1. **Usa let para variables que cambian**: Si una variable necesita ser reasignada, usa **let**.
1. **Evita var**: **var** tiene un comportamiento más propenso a errores y debería evitarse en favor de **let** y **const**.
### **Ejemplo de Buenas Prácticas**
### **const max = 100;**
### **let count = 0;**
###
### **for (let i = 0; i < max; i++) {**
### `    `**count += i;**
### **}**
###
### **console.log(count);**
En este ejemplo, **max** es una constante que no cambia, y **count** e **i** son variables que cambian durante la ejecución del bucle.

-----
### **Conclusión**
Elegir entre **var**, **let** y **const** depende del uso y el comportamiento esperado de las variables en tu código. **const** y **let** ofrecen un control más estricto y seguro sobre el ámbito y el hoisting, lo que los hace preferibles en la mayoría de los casos frente a **var**.
###
**03 ¿Qué es una función de flecha?**

Las funciones de flecha (arrow functions) son una característica introducida en ECMAScript 6 (ES6) que proporciona una sintaxis más corta para escribir funciones. A continuación, se presenta una documentación completa sobre las funciones de flecha, explicando su sintaxis, características, diferencias con las funciones tradicionales y proporcionando numerosos ejemplos.-----

**Sintaxis Básica**

La sintaxis básica de una función de flecha es:

(param1, param2, ..., paramN) => expresión

Si solo hay un parámetro, los paréntesis pueden omitirse:

param => expresión

Si la función no tiene parámetros, se usan paréntesis vacíos:

() => expresión

Para funciones de múltiples líneas, se usa un bloque de código con llaves **{}** y la palabra clave **return** si es necesario:

(param1, param2, ..., paramN) => {

`    `// cuerpo de la función

`    `return expresión;

}

**Ejemplos Básicos**

**Sin Paréntesis**

let saludo = nombre => `Hola, ${nombre}!`;

console.log(saludo("Juan")); // "Hola, Juan!"

**Con Paréntesis**

**let suma = (a, b) => a + b;**

**console.log(suma(5, 3)); // 8**

**Sin Parámetros**

**let saludar = () => "Hola, mundo!";**

**console.log(saludar()); // "Hola, mundo!"**

**Múltiples Líneas**

**let sumaCompleja = (a, b) => {**

`    `**let resultado = a + b;**

`    `**return resultado;**

**};**

**console.log(sumaCompleja(5, 3)); // 8**

**Características de las Funciones de Flecha**

**Sintaxis Concisa**

Las funciones de flecha son más concisas, eliminando la necesidad de la palabra clave **function** y, en muchos casos, **return**.

**Sin su Propio this**

Las funciones de flecha no tienen su propio contexto **this**. En su lugar, heredan **this** del contexto de ejecución donde se definieron.

**Ejemplo de this en Funciones Tradicionales**

function Persona() {

`    `this.edad = 0;

`    `setInterval(function() {

`        `this.edad++;

`        `console.log(this.edad);

`    `}, 1000);

}

let p = new Persona(); // NaN, porque `this` dentro de setInterval no apunta a la instancia de Persona

**Ejemplo de this en Funciones de Flecha**

function Persona() {

`    `this.edad = 0;

`    `setInterval(() => {

`        `this.edad++;

`        `console.log(this.edad);

`    `}, 1000);

}

let p = new Persona(); // 1, 2, 3, ... porque `this` apunta a la instancia de Persona

**No arguments Object**

Las funciones de flecha no tienen su propio objeto **arguments**. Para acceder a los argumentos, se debe usar una función tradicional o utilizar el operador rest.

**Ejemplo sin arguments**

**let mostrarArguments = () => {**

`    `**console.log(arguments);**

**};**

**mostrarArguments(1, 2, 3); // ReferenceError: arguments is not defined**

**Ejemplo con Rest Parameters**

let mostrarArguments = (...args) => {

`    `console.log(args);

};

mostrarArguments(1, 2, 3); // [1, 2, 3]

**Uso en Métodos de Objeto**

Las funciones de flecha no deben usarse como métodos de objetos porque **this** no se comportará como se espera.

**Ejemplo Incorrecto**

let objeto = {

`    `nombre: "Objeto",

`    `metodo: () => {

`        `console.log(this.nombre);

`    `}

};

objeto.metodo(); // undefined

**Ejemplo Correcto**

let objeto = {

`    `nombre: "Objeto",

`    `metodo() {

`        `console.log(this.nombre);

`    `}

};

objeto.metodo(); // "Objeto"

**Ejemplos Avanzados**

**Función de Flecha como Callback**

let numeros = [1, 2, 3, 4, 5];

let cuadrados = numeros.map(n => n \* n);

console.log(cuadrados); // [1, 4, 9, 16, 25]

**Función de Flecha en Promesas**

let promesa = new Promise((resolve, reject) => {

`    `setTimeout(() => resolve("Éxito!"), 2000);

});

promesa.then(mensaje => console.log(mensaje)); // "Éxito!" después de 2 segundos

**Ejemplos Visuales**

**Sintaxis Concisa**

**Herencia de this**

**Diferencias con Funciones Tradicionales**

|**Característica**|**Función Tradicional**|**Función de Flecha**|
| :-: | :-: | :-: |
|Sintaxis|**function() { ... }**|**() => { ... }**|
|**this**|Dinámico, depende de cómo se llame|Léxico, hereda del contexto donde se define|
|**arguments**|Sí|No|
|Uso como método de obj.|Adecuado|No recomendado|

-----
**Conclusión**

Las funciones de flecha proporcionan una sintaxis más limpia y concisa para escribir funciones en JavaScript, con características únicas como la herencia léxica de **this** y la falta de su propio objeto **arguments**. Son especialmente útiles para callbacks y funciones de una sola línea, pero se deben usar con cuidado en el contexto de métodos de objetos y cuando se necesite el objeto **arguments**.


**04 ¿Qué es la deconstrucción de variables?**

La desestructuración (o deconstrucción) de variables es una característica de ECMAScript 6 (ES6) que permite extraer valores de arrays o propiedades de objetos y asignarlos a variables individuales de una manera más concisa y legible. A continuación, se proporciona una documentación completa sobre la desestructuración de variables, cubriendo su sintaxis, usos, ejemplos, y las diferencias entre la desestructuración de arrays y objetos.

-----
**Desestructuración de Arrays**

La desestructuración de arrays permite asignar elementos del array a variables individuales mediante una sintaxis concisa.

**Sintaxis Básica**

**let [a, b, c] = [1, 2, 3];**

**console.log(a); // 1**

**console.log(b); // 2**

**console.log(c); // 3**

#### *Ejemplo de Desestructuración de Arrays*
**let frutas = ['manzana', 'naranja', 'plátano'];**

**let [primeraFruta, segundaFruta, terceraFruta] = frutas;**

**console.log(primeraFruta); // "manzana"**

**console.log(segundaFruta); // "naranja"**

**console.log(terceraFruta); // "plátano"**

#### *Saltar Elementos del Array*
Puedes omitir elementos del array utilizando comas.

**let [primero, , tercero] = [10, 20, 30];**

**console.log(primero); // 10**

**console.log(tercero); // 30**

#### *Valores Predeterminados*
Puedes asignar valores predeterminados a las variables en caso de que los elementos del array sean **undefined**

**let [x = 1, y = 2, z = 3] = [10];**

**console.log(x); // 10**

**console.log(y); // 2**

**console.log(z); // 3**

### **Desestructuración de Objetos**
La desestructuración de objetos permite asignar propiedades de un objeto a variables individuales mediante una sintaxis concisa.
#### *Sintaxis Básica*
**let {prop1, prop2} = {prop1: "valor1", prop2: "valor2"};**

**console.log(prop1); // "valor1"**

**console.log(prop2); // "valor2"**

#### *Ejemplo de Desestructuración de Objetos*
**let persona = {**

`    `**nombre: "Juan",**

`    `**edad: 30,**

`    `**ciudad: "Madrid"**

**};**

**let {nombre, edad, ciudad} = persona;**

**console.log(nombre); // "Juan"**

**console.log(edad); // 30**

**console.log(ciudad); // "Madrid"**

#### *Asignar a Nuevos Nombres de Variables*
Puedes asignar propiedades a variables con nombres diferentes.

**let {nombre: nombrePersona, edad: edadPersona} = persona;**

**console.log(nombrePersona); // "Juan"**

**console.log(edadPersona); // 30**

#### *Valores Predeterminados*
Puedes asignar valores predeterminados a las variables en caso de que las propiedades del objeto sean **undefined**.

**let {a = 10, b = 5} = {a: 3};**

**console.log(a); // 3**

**console.log(b); // 5**

### **Desestructuración Anidada**
Puedes desestructurar arrays y objetos anidados.
#### *Ejemplo de Array Anidado*
**let colores = ["rojo", ["verde", "amarillo"], "azul"];**

**let [color1, [color2, color3], color4] = colores;**

**console.log(color1); // "rojo"**

**console.log(color2); // "verde"**

**console.log(color3); // "amarillo"**

**console.log(color4); // "azul"**

#### *Ejemplo de Objeto Anidado*
**let usuario = {**

`    `**nombre: "María",**

`    `**direccion: {**

`        `**calle: "Calle Principal",**

`        `**ciudad: "Barcelona"**

`    `**}**

**};**

**let {nombre, direccion: {calle, ciudad}} = usuario;**

**console.log(nombre); // "María"**

**console.log(calle); // "Calle Principal"**

**console.log(ciudad); // "Barcelona"**

### **Desestructuración en Funciones**
Puedes utilizar la desestructuración directamente en los parámetros de las funciones para extraer valores de arrays u objetos.
#### *Desestructuración de Parámetros de Arrays*
**function sumar([a, b]) {**

`    `**return a + b;**

**}**

**console.log(sumar([1, 2])); // 3**

#### *Desestructuración de Parámetros de Objetos*
**function mostrarInfo({nombre, edad}) {**

`    `**console.log(`Nombre: ${nombre}, Edad: ${edad}`);**

**}**

**mostrarInfo({nombre: "Luis", edad: 25}); // "Nombre: Luis, Edad: 25"**

### **Usos Comunes de la Desestructuración**
#### *Intercambio de Valores*
Puedes intercambiar valores de dos variables sin una variable temporal.

**let a = 1, b = 2;**

**[a, b] = [b, a];**

**console.log(a); // 2**

**console.log(b); // 1**

#### *Desestructuración de Retornos de Funciones*
**function obtenerCoordenadas() {**

`    `**return [10, 20];**

**}**

**let [x, y] = obtenerCoordenadas();**

**console.log(x); // 10**

**console.log(y); // 20**
#### *Desestructuración de Objetos con Rest Properties*
Puedes extraer propiedades restantes en un nuevo objeto.

**let usuario = {nombre: "Carlos", edad: 28, ciudad: "Valencia"};**

**let {nombre, ...resto} = usuario;**

**console.log(nombre); // "Carlos"**

**console.log(resto); // {edad: 28, ciudad: "Valencia"}**

### **Diferencias entre Arrays y Objetos**

|**Característica**|**Arrays**|**Objetos**|
| :-: | :-: | :-: |
|Sintaxis|**[a, b] = [1, 2]**|**{a, b} = {a: 1, b: 2}**|
|Orden de elementos|Importante|No importa|
|Asignación de nombres|Posicional|Basada en nombre de propiedades|
|Valores predeterminados|**[a = 1, b = 2] = []**|**{a = 1, b = 2} = {}**|
|Rest properties/elementos|**[a, ...resto] = [1, 2, 3]**|**{a, ...resto} = {a: 1, b: 2, c: 3}**|
### **Conclusión**
La desestructuración de variables en JavaScript es una herramienta poderosa y flexible que facilita la extracción de datos de arrays y objetos, mejorando la legibilidad y reduciendo el código redundante. Esta técnica es fundamental para escribir código moderno y eficiente en JavaScript, y se utiliza ampliamente en aplicaciones de todo tipo.

**05 ¿Qué hace el operador de extensión en JS?**

El operador de extensión (spread operator) en JavaScript es una característica introducida en ECMAScript 6 (ES6) que permite expandir elementos de un array o propiedades de un objeto. Representado por tres puntos **...**, este operador facilita diversas operaciones como copiar arrays y objetos, fusionar arrays y objetos, y pasar elementos de un array como argumentos a funciones. A continuación, se proporciona una documentación completa sobre el operador de extensión, explicando su sintaxis, usos, ejemplos y consideraciones.

**Sintaxis Básica**

El operador de extensión se utiliza con tres puntos **...** seguidos del nombre del array u objeto que se desea expandir.

let arrayExpandido = [...arrayOriginal];

let objetoExpandido = {...objetoOriginal};

### **Usos Comunes del Operador de Extensión**
#### *1. Expansión de Arrays*
El operador de extensión puede utilizarse para copiar y fusionar arrays, así como para pasar elementos de un array como argumentos a funciones.
##### Copiar Arrays

let arrayOriginal = [1, 2, 3];

let arrayCopia = [...arrayOriginal];

console.log(arrayCopia); // [1, 2, 3]

##### Fusionar Arrays

let array1 = [1, 2, 3];

let array2 = [4, 5, 6];

let arrayFusionado = [...array1, ...array2];

console.log(arrayFusionado); // [1, 2, 3, 4, 5, 6]

##### Pasar Elementos como Argumentos

let numeros = [10, 20, 30];

let suma = (a, b, c) => a + b + c;

console.log(suma(...numeros)); // 60

#### *2. Expansión de Objetos*
El operador de extensión también puede utilizarse para copiar y fusionar objetos, así como para agregar nuevas propiedades.
##### Copiar Objetos

let objetoOriginal = {a: 1, b: 2};

let objetoCopia = {...objetoOriginal};

console.log(objetoCopia); // {a: 1, b: 2}

##### Fusionar Objetos

let objeto1 = {a: 1, b: 2};

let objeto2 = {c: 3, d: 4};

let objetoFusionado = {...objeto1, ...objeto2};

console.log(objetoFusionado); // {a: 1, b: 2, c: 3, d: 4}

##### Agregar Nuevas Propiedades

let objeto = {a: 1, b: 2};

let objetoConNuevasPropiedades = {...objeto, c: 3};

console.log(objetoConNuevasPropiedades); // {a: 1, b: 2, c: 3}

### **Ejemplos Avanzados**
#### *Uso en Funciones de Orden Superior*
El operador de extensión es útil en funciones de orden superior como **Math.max**.

let numeros = [1, 5, 10, 15];

console.log(Math.max(...numeros)); // 15

#### *Clonar y Modificar Objetos Anidados*

let objetoOriginal = {a: 1, b: {c: 2, d: 3}};

let objetoClonado = {...objetoOriginal, b: {...objetoOriginal.b}};

objetoClonado.b.c = 42;

console.log(objetoOriginal.b.c); // 2 (objeto original no se modifica)

console.log(objetoClonado.b.c); // 42 (objeto clonado se modifica)

### **Consideraciones y Buenas Prácticas**
#### *Evitar Mutaciones Involuntarias*
El operador de extensión crea copias superficiales (shallow copies). Para objetos anidados, solo se copia la referencia a los objetos internos.

let objetoOriginal = {a: 1, b: {c: 2}};

let objetoCopia = {...objetoOriginal};

objetoCopia.b.c = 42;

console.log(objetoOriginal.b.c); // 42 (objeto original modificado)

#### *Uso con Precaución en Objetos Grandes*
Al copiar objetos grandes, el operador de extensión puede afectar el rendimiento debido a la copia de todas las propiedades.
### **Diferencias con el Operador de Rest (Rest Operator)**
El operador de extensión se utiliza para expandir elementos, mientras que el operador de rest (también representado por **...**) se utiliza para recopilar múltiples elementos en una sola variable.
#### *Operador de Extensión*

let array = [1, 2, 3];

console.log(...array); // 1 2 3

#### *Operador de Rest*

let [a, ...resto] = [1, 2, 3, 4];

console.log(a); // 1

console.log(resto); // [2, 3, 4]

### **Conclusión**
El operador de extensión es una herramienta poderosa y versátil en JavaScript, que simplifica la manipulación de arrays y objetos, mejorando la legibilidad y concisión del código. Es esencial para escribir código moderno y eficiente, especialmente en aplicaciones que requieren manipulación frecuente de datos.

**06 ¿Qué es la programación orientada a objetos?**

La programación orientada a objetos (POO) es un paradigma de programación que se basa en el concepto de "objetos", que pueden contener datos en forma de atributos y funciones en forma de métodos. Este enfoque permite modelar entidades del mundo real de manera más precisa y modular, lo que facilita la organización y mantenimiento del código.

**Índice**

1. Introducción a la Programación Orientada a Objetos
1. Principios Fundamentales de la POO
1. Componentes de la POO
   1. Clases
   1. Objetos
   1. Atributos
   1. Métodos
1. Conceptos Avanzados de la POO
   1. Encapsulamiento
   1. Herencia
   1. Polimorfismo
   1. Abstracción
1. Ejemplos Prácticos
1. Aplicaciones de la POO
1. Conclusiones

**1. Introducción a la Programación Orientada a Objetos**

La Programación Orientada a Objetos (POO) es un paradigma de programación que se basa en el concepto de "objetos", los cuales representan entidades del mundo real y contienen tanto datos como funciones. Este enfoque permite modelar sistemas complejos de manera modular y organizada.

**2. Principios Fundamentales de la POO**

La POO se rige por varios principios fundamentales, incluyendo la encapsulación, la herencia, el polimorfismo y la abstracción. Estos principios son clave para comprender y aplicar correctamente este paradigma de programación.

**3. Componentes de la POO**

**Clases**

Una clase es una plantilla para crear objetos. Define las propiedades y comportamientos comunes a todos los objetos de ese tipo.

**Objetos**

Un objeto es una instancia de una clase. Contiene datos (atributos) y funciones (métodos) que operan en esos datos.

**Atributos**

Los atributos son variables que representan las características de un objeto. Pueden ser de diferentes tipos de datos, como enteros, cadenas, booleanos, etc.

**Métodos**

Los métodos son funciones asociadas a un objeto que pueden acceder y manipular sus atributos. Proporcionan la funcionalidad del objeto.

**4. Conceptos Avanzados de la POO**

**Encapsulamiento**

El encapsulamiento es el proceso de ocultar los detalles internos de un objeto y exponer solo los aspectos relevantes a través de interfaces bien definidas.

**Herencia**

La herencia es un mecanismo que permite que una clase herede los atributos y métodos de otra clase. Facilita la reutilización de código y la creación de jerarquías de clases.

**Polimorfismo**

El polimorfismo permite que los objetos de diferentes clases respondan al mismo mensaje de manera diferente. Esto se logra mediante el uso de métodos con el mismo nombre pero comportamientos distintos.

**Abstracción**

La abstracción es el proceso de identificar las características esenciales de un objeto y eliminar los detalles innecesarios. Permite crear modelos simplificados de la realidad.

**5. Ejemplos Prácticos**

**Ejemplo 1: Clase Persona**

**class Persona:**

`    `**def \_\_init\_\_(self, nombre, edad):**

`        `**self.nombre = nombre**

`        `**self.edad = edad**
**


`    `**def saludar(self):**

`        `**print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")**

**Ejemplo 2: Herencia**

**class Estudiante(Persona):**

`    `**def \_\_init\_\_(self, nombre, edad, curso):**

`        `**super().\_\_init\_\_(nombre, edad)**

`        `**self.curso = curso**
**


`    `**def estudiar(self):**

`        `**print(f"{self.nombre} está estudiando en el curso de {self.curso}.")**

**6. Aplicaciones de la POO**

La POO se utiliza en una amplia variedad de aplicaciones, incluyendo el desarrollo de software, el diseño de sistemas, la simulación, los videojuegos y mucho más.

**7. Conclusiones**

La Programación Orientada a Objetos es un paradigma poderoso que ofrece una forma estructurada y eficiente de desarrollar software. Comprender sus principios y componentes es esencial para escribir código limpio, modular y mantenible.

**07 ¿Qué es una promesa en JS?**
## **Índice**
1. Introducción a las Promesas en JavaScript
1. Estados de una Promesa
1. Métodos de las Promesas
1. Ejemplos Prácticos
1. Manejo de Errores
1. Ventajas de las Promesas
1. Conclusiones
1. Referencias
## **1. Introducción a las Promesas en JavaScript**
Las promesas en JavaScript son objetos que representan el resultado de una operación asíncrona. Permiten realizar tareas como llamadas a APIs, operaciones de lectura/escritura de archivos, entre otras, de manera más legible y fácil de manejar.
## **2. Estados de una Promesa**
Las promesas pueden estar en uno de los siguientes estados:

- **Pending (Pendiente)**: Estado inicial, la promesa está en curso.
- **Fulfilled (Cumplida)**: La operación se completó satisfactoriamente.
- **Rejected (Rechazada)**: La operación falló.
## **3. Métodos de las Promesas**
### **then()**
Se utiliza para manejar el resultado de una promesa cuando esta se cumple.
### **catch()**
Se utiliza para manejar los errores que puedan ocurrir en una promesa.
### **finally()**
Se ejecuta siempre, tanto si la promesa se cumple como si es rechazada.
## **4. Ejemplos Prácticos**
### **Ejemplo 1: Promesa Básica**
### **const miPromesa = new Promise((resolve, reject) => {**
### `    `**setTimeout(() => {**
### `        `**resolve("¡Promesa cumplida!");**
### `    `**}, 2000);**
### **});**
###
### **miPromesa.then((resultado) => {**
### `    `**console.log(resultado);**
### **}).catch((error) => {**
### `    `**console.error(error);**
### **});**
###
### **Ejemplo 2: Promesa con Fetch**
### **fetch('https://api.example.com/data')**
### `    `**.then(response => {**
### `        `**if (!response.ok) {**
### `            `**throw new Error('Error al obtener los datos');**
### `        `**}**
### `        `**return response.json();**
### `    `**})**
### `    `**.then(data => {**
### `        `**console.log(data);**
### `    `**})**
### `    `**.catch(error => {**
### `        `**console.error(error);**
### `    `**});**
###
## **5. Manejo de Errores**
Las promesas permiten un manejo más elegante de los errores mediante el método **catch()**, que captura cualquier error que ocurra durante la ejecución de la promesa.
## **6. Ventajas de las Promesas**
- Mejora la legibilidad del código en operaciones asíncronas.
- Facilita el manejo de errores.
- Permite encadenar múltiples operaciones de manera más clara.
## **7. Conclusiones**
Las promesas son una herramienta fundamental en JavaScript para trabajar con operaciones asíncronas de forma eficiente y legible. Su uso adecuado puede mejorar significativamente la calidad y mantenibilidad del código.
###
**08 ¿Qué hacen async y await por nosotros?**

## **Índice**
1. Introducción a **async** y **await**
1. Funciones Asíncronas (**async**)
1. Palabra Clave **await**
1. Ejemplos Prácticos
1. Manejo de Errores
1. Ventajas de **async** y **await**
1. Conclusiones
## **1. Introducción a async y await**
**async** y **await** son características introducidas en ECMAScript 2017 (ES8) que simplifican la escritura de código asíncrono en JavaScript. Permiten trabajar con promesas de una manera más sincrónica y legible.
## **2. Funciones Asíncronas (async)**
Las funciones **async** son funciones que devuelven una promesa. Permiten escribir código asíncrono como si fuera síncrono, lo que mejora la legibilidad y mantenibilidad del código.

async function miFuncionAsincrona() {

`    `return "¡Hola desde una función asíncrona!";

}

## **3. Palabra Clave await**
La palabra clave **await** se utiliza dentro de funciones **async** para esperar a que una promesa se resuelva antes de continuar con la ejecución del código. Esto evita el uso de callbacks o promesas encadenadas.

async function obtenerDatos() {

`    `const respuesta = await fetch('https://api.example.com/data');

`    `const datos = await respuesta.json();

`    `return datos;

}

## **4. Ejemplos Prácticos**
### **Ejemplo 1: Obtener Datos de una API**
async function obtenerDatos() {

`    `try {

`        `const respuesta = await fetch('https://api.example.com/data');

`        `const datos = await respuesta.json();

`        `console.log(datos);

`    `} catch (error) {

`        `console.error('Error al obtener los datos:', error);

`    `}

}

### **Ejemplo 2: Leer un Archivo de Forma Asíncrona**
const fs = require('fs');

async function leerArchivo(nombreArchivo) {

`    `try {

`        `const contenido = await fs.promises.readFile(nombreArchivo, 'utf-8');

`        `console.log(contenido);

`    `} catch (error) {

`        `console.error('Error al leer el archivo:', error);

`    `}

}

## **5. Manejo de Errores**
El manejo de errores en **async** y **await** se realiza con bloques **try...catch**, lo que simplifica la detección y gestión de errores en código asíncrono.
## **6. Ventajas de async y await**
- Mejora la legibilidad del código al escribir código asíncrono de forma similar a código síncrono.
- Facilita el manejo de errores con bloques **try...catch**.
- Permite evitar la anidación excesiva de callbacks o promesas encadenadas.
## **7. Conclusiones**
**async** y **await** son herramientas poderosas que simplifican la escritura de código asíncrono en JavaScript, mejorando su legibilidad y mantenibilidad. Su uso adecuado puede conducir a un código más limpio y fácil de entender.




