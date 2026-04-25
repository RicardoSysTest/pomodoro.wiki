#
## Setup

1. Inicializa una aplicacion de node
```bash
>npm init -y
```
2. Crear un archivo llamado `index.js`

## Write Functions
3. Dentro del archivo inportar la libreria `readline`:
```js
const readline = require('readline')
```
4. Crear una variable que funcione como interfaz de la instacia de la libreria
```
const readline = require('readline')

const rl = readline.createInterface({

})
```
5. Creamos dos procesos uno para las entradas que llamaremos standar input y otro para las salidas que llamaremos standar output
```js
const readline = require('readline')

const rl = readline.createInterface({
   input: process.stdin,
   output: process.stdout
})
```
6. Creamos tres variables para guardar el tiempo de inicion, fin y una vandera para saber si estamos ejecuando o no.
```js
const readline = require('readline')

const rl = readline.createInterface({
   input: process.stdin,
   output: process.stdout

let startTime;
let endTime;
let runnning = false;
})
```
7. Creamos una Fat arrow function para conmenzar nuestro timer:
```js
const readline = require('readline')

const rl = readline.createInterface({
   input: process.stdin,
   output: process.stdout

   let startTime;
   let endTime;
   let runnning = false;

   const start- () =>{
     if(runnning){
       startTime = new Date();
       running = true;
       console.log("Stopwatch Started.");
    }
    else{
       console.log("Stopwath is already running")
    }
  }
})
```

## Fuente de informacion
* [Build a Simple Stopwatch in Node.Js](https://www.youtube.com/watch?v=ECMccEu1Kzk)