# Tema: Node App - Introducción a configuración con Koa 🌳 

### Versión: 1.0

Por **Benjamín Domínguez** (bidominguez@uc.cl) | **Ian Basly** (igbasly@uc.cl)

### Video 🖼️ 
La cápsula contempla un video con explicaciones y ejemplos, disponible en [este enlace](https://drive.google.com/file/d/1-Ot03f7XDVR_OCkY4C3z6OtZFfanZF7T/view?usp=sharing)

### Código de ejemplo 👨‍💻 
El código de ejemplo se encuentra en la dirección Material/carrito de este repositorio. Este es el [enlace a la PR](https://github.com/PUCIIC2513/2020-2/tree/edf043e593eab1469d7aef1ed3c7d515dfa353d5/Material/carrito) con los _commits_ del video .

### Contenidos del ejemplo 📑 
* Hola mundo con Koa
* Demostración de Koa-Router
* Demostración de Koa-Session

### Contexto 📖 

Nuestro entorno de desarrollo (Node) tiene a su disposición una serie de *frameworks* para facilitar y manejar gran parte de la infraestructura del servidor. Tal vez, sea familiar el nombre *Express.js*.
En esta ocasión se trabajará con un *framework* similar: Koa, desarrollado por el mismo equipo de *Express* con el objetivo de crear un marco más liviano, rápido y robusto para el desarrollo web.

### ¿Por qué Koa? :thinking: 
Koa aún no es un marco de desarrollo tan grande como Express, pero sin duda nos ofrece toda la confianza debido a que fueron desarrollados por el mismo equipo. Además de eso, Koa ofrece una serie de ventajas:
* Es muy liviano.
* Mejora la robustez e interoperabilidad (comunicación entre sistemas)
* Mejora la experiencia de usuario y manejo de errores.
* Las funciones *async* incluidas son mucho más legibles.
* Ya no hay llamadas a *callbacks* para el control de flujo.

En general nos ofrece excelentes características para comenzar desarrollando en Node y crear aplicaciones "sencillas".

> Fuente: [https://nodesource.com/blog/Express-Koa-Hapi](https://nodesource.com/blog/Express-Koa-Hapi)

### Instalación :arrow_down: 
La instalación de Koa es muy simple utilizando NVM, por supuesto que necesita la instalación previa de Node desde la versión 7.6.0, debido al uso de funciones `async`.

Un ejemplo de instalación:
```bash=
nvm install 7        #Instalar Node V7
npm install koa      #Equivalente a yarn add koa
```
>Fuente: [https://koajs.com](https://koajs.com)

### Hello World App :computer: 
Koa permite crear una aplicación "Hello World" con solo un par de líneas.
Considerando que ya instalamos Koa en algún directorio `hello-app/`, entonces dentro deberíamos ver algo así:
```
./hello-app
+-- package.json
+-- node_modules/
```
A esto podemos agregar un archivo para la aplicación `hello-world.js`, obteniendo:
```
./hello-app
+-- hello-world.js
+-- package.json
+-- node_modules/
```
Dentro de este archivo, podemos agregar:
```javascript
const Koa = require('koa');
const app = new Koa();

app.use(async ctx => {
  ctx.body = 'Hello World';
});

app.listen(3000);
```
> Fuente: [https://koajs.com](https://koajs.com)

Y ejecutamos la aplicación mediante:
```bash=
node hello-world.js
```
¡Ya podemos ver nuestra app en `http://localhost:3000`! :raised_hands: 

 

### Enlaces útiles :chains:
En los siguientes enlaces, algunos referenciados en el video, pueden encontrar información sobre lo expuesto y más.

* [Sitio oficial de koa](https://koajs.com/)
* [Guía para escribir _middlewares_ con Koa](https://github.com/koajs/koa/blob/master/docs/guide.md)
* [Ejemplo de Hola Mundo con Koa, Koa-Router y Koa-Ejs (para renders)](https://www.digitalocean.com/community/tutorials/how-to-build-a-hello-world-application-with-koa)
* [Ejemplo original de Koa-Session](https://www.tutorialspoint.com/koajs/koajs_sessions.html)