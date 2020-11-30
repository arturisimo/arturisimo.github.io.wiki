# Node.js

Node.js es un entorno de programación en la capa del servidor basado en javascript, pero no se ejecuta en un navegador, sino en el lado del servidor.

Para ejecutar el código JavaScript en el backend, este necesita ser interpretado y, bueno, ejecutado, Esto es lo que Node.js realiza, haciendo uso de la **Maquina Virtual V8 de Google**, el mismo entorno de ejecución para JavaScript que Google Chrome utiliza. [code.google.com/p/v8/](https://code.google.com/p/v8/)

Está pensada para facilitar el desarrollo de aplicaciones basadas en red, rápidas y fiables. Node.js utiliza un modelo I/O (entrada/salida) orientado a eventos y es especialmente atractivo para realizar aplicaciones ‘no bloqueantes’ y de alta concurrencia y disponibilidad, lo que han venido a llamar aplicaciones DIRTy Data-Intensive Real-Time. La concurrencia no se hace dividiendo la tarea en hilos (threads), una aplicación para Node se programa sobre un solo hilo thread, en vez de eso lo hace ejecutando un loop de eventos y para que exista concurrencia debemos evitar operaciones bloqueantes donde sea posible, y utilizar operaciones no-bloqueantes en su lugar mediante el uso de callbacks:

      // importacion del nodo fs file system
      var fs = require('fs');

      //bloqueante
      var contents = fs.readFileSync('index.html');
      console.log(contents);

      //código no bloqueante puesto que utiliza un callback
      fs.readFile("index.html", funcion(err, contents){
           console.log(contents); 
      });

En este ejemplo se emplea el módulo fs para un streaming de datos; el evento se dispara al recibir cada chunk de datos:

      var fs = require('fs');
      var stream = fs.createReadStream('./resource.json');
      stream.on('data', function (chunk) {
           console.log(chunk);
      })
      stream.on('end', function () {
           console.log('finished')
      })

#### Servidor HTTP. nodo http

Un uso muy común para node es para contruir servidores http, mediante el uso del node http que integra un completo servidor (y cliente) web. En este ejemplo el callback onRequest se dispara cuando un usuario navega a http://localhost:8888.

      var http = require("http");
      function onRequest(request, response) {
        response.writeHead(200, {"Content-Type": "text/html"});
        response.write("Hola Mundo");
        response.end();
      }
      http.createServer(onRequest).listen(8888);

#### Node Packaged Modules

Una gran virtud de Node.js es que es posible elegir bibliotecas o módulos de ‘manera arbitraria’ y combinarlas en el mismo programa sin tener que preocuparte demasiado por posibles incompatibilidades entre ellas. Para facilitar esta tarea disponemos de npm Node Packaged Modules que es el gestor de paquetes para node se utiliza para instalar paquetes, publicar gestiona los conflictos de dependencia. 

La dependendencias de una aplicación se especifican en package.json que se coloca en el directorio raiz y sigue la notación para la descripción de paquetes de CommonJS:

    {
         "name": "chatrooms",
         "version": "0.0.1",
         "description": "Minimalist multi-room chat server",
         "dependencies": {
              "socket.io": "~0.9.6",
              "mime": "~1.2.7"
    }

con npm la instalacion de dependencias detalladas en este se hace con este comando npm install que genera el directorio node_modules con todas las dependencias. Para una instalación global se utiliza npm install -g y para descarga un modulo en concreto se espefica 

#### Websocket server modulo socket.io

#### Express web framework

Es un paquete para crear servicios Web, estpo es una aplicación express responde a las peticiones HTTP.

Para instalar el modulo:

    $ npm install express@4.9.0 // Instala express v4.9.0 en el directorio node_modules/express


Un ejemplo de aplicacion express sería

    var express = require('express');
    //procesa rutas
    var path = require('path');

    var app = express();
    
    //middleware static al que le pasamos el path al directorio de recursos estaticos
    app.use(express.static(path.join(__dirname, 'public')))

    //recibe peticiones en el puerto que definamos
    app.listen(8000);


Las aplicaciones express se construyen con middlewares (MWs). Un **middleware** es una función que se instala en la aplicación express con el método. 

    app.use(MW) //Doc: http://expressjs.com/4x/api.html#app.use

Una vez instalado, un ‘MW’ se ejecuta con cada transaccion HTTP que llega a app. Recibe la solicitud HTTP en el parámetro **req** y prepara la respuesta en el parámetro **res**

El middleware **static** aporta la funcionalidad de un servidor web estático, sirve html, css. js img... para ello instalamos 

    app.use(express.static(path.join(__dirname, 'public'))) 

instala el middleware con el servidor de páginas Web estáticas, incluido en express. Las páginas deben alojarse en el directorio ‘public’.
Mas info en: http://expressjs.com/4x/api.html#middleware.builtin path es un módulo de node.js de gestión de rutas. Y path.join(..) concatena dos rutas. Mas info: http://nodejs.org/api/path.html

__dirname: ruta (path) al directorio de ejecución de la aplicación. Mas info en: http://nodejs.org/api/globals.html

Express permite instalar MWs asociados a transacciones HTTP get(path, MW), post(path, MW), put(path, MW), delete(path, MW), all(path, MW) Doc: http://expressjs.com/4x/api.html#app.VERB
 
    app.get('/mi-ruta', function(req, res){
      res.send('hello world');
      //tipo MIME
      res.type(‘text/plain’);
      //estado de la peticion
      res.status(200);
      //info de la peticion
      console.log('%s %s %s %s', req.method, req.url, req.path, req.get('host'));
    });

express.js permite identificar parámetros en las rutas mediante expresiones regulare “:”

    http://servidor/service/:op/user/:id'

Composición y terminación de middlewares
express estructura la respuesta a una solicitud HTTP como una secuencia de MWs donde cada uno procesa algún elemento u opción de la transacción HTTP. Los MWs se ejecutan en el orden en que se ha
instalado. La función next() permite pasar control al siguiente MW.

Los MW tienen parametros predefinidos: MW(), MW(req, res), MW(req, res, next, id), ...
Un middleware de error incluye un error como primer parámetro 
middleware_de_error(err, req, res, next)

Un middleware puede terminar de 3 formas

 * Finalizando el proceso (si MW finaliza sin invocar next()) En este caso se suele enviar la respuesta HTTP al cliente invocando send() La atención a la solicitud HTTP acaba y los siguientes MWs ya no se ejecutarán 
 * Pasando control al siguiente middleware invocando la función next()
 * Pasando control al siguiente middleware de error invocando la función next(err)


    $ mkdir mis_proyectos
    ..$ cd mis_proyectos
    .$ npm install express-generator@4.9.0



### jade

Basado en Sinatra Framework para ruby. Para instalarlo 

$ npm install -g express

Al ejecutar el comando express te genera el esqueleto de la aplicación con los directorios:

    public con el contenido estatico
    routes 
    views con las plantillas jade

Utilizamos el motor de plantillas jade que no se utiliza los tag html y la identación es obligatoria para identificar la jerarquia de elementos. Se basa en HAML motor de plantillas de ruby:

  doctype html
  html(lang="en")
       head
            title= pageTitle
            script(type='text/javascript').
                 if (foo) {
                      bar(1 + 5)
                 }
       body
            h1 Jade - node template engine
            #container.col
                 if youAreUsingJade
                      p You are amazing
                 else
                     p Get on it!
                     p.
                       Jade is a terse and simple
                       templating language with a
                       strong focus on performance
                       and powerful features.                          

                 -var nombre = "hola mundo"
                      p paso de una variable #{nombre}

                      p. uso de bucles para recorrer un JSON
                      - obj = {nombre:'Arturo', apellido: 'qtq'}
                      - each val,key in obj
                           li #{key}: #{val}

http://expressjs.com/

http://jade-lang.com/

Bibliografía

http://debuggable.com/posts/understanding-node-js:4bd98440-45e4-4a9a-8ef7-0f7ecbdd56cb

http://www.nodebeginner.org/index-es.html

https://npmjs.org/

http://www.nodehispano.com/2012/04/una-introduccion-a-npm-nodejs/

https://nodejsmodules.org/interesting

https://github.com/Pana/node-books libros en pdf de node

