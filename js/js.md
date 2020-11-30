# Javacript

#### Introducción

Javascript es un lenguaje de programación interpretado, dialecto del estándar **ECMAScript**. Se define como

*	orientado a objetos porque todo es un objeto
*	basado en prototipos, ya que usa prototipos en vez de clases para la herencia
*	débilmente tipado ya que el tipo está asociado al valor, no a la variable 
    dinámico.

Se utiliza principalmente en su forma del lado del cliente, implementado como parte de un navegador web permitiendo mejoras en la interfaz de usuario y páginas web dinámicas aunque existe una forma de JavaScript del lado del servidor. 


#### DOM Document Object Model 

Para interactuar con una página web se provee al lenguaje JavaScript de una implementación del DOM. En DOM todas las etiquetas HTML son nodos:

*	Document, nodo raíz del que derivan todos los demás nodos del árbol.
*	Element, representa cada una de las etiquetas HTML. Se trata del único nodo que puede contener atributos y el único del que pueden derivar otros nodos.
*	Attr, atributos de las etiquetas HTML
*	Text, nodo que contiene el texto encerrado por una etiqueta XHTML.
*	Comment, representa los comentarios incluidos en la página XHTML.


#### Objetos

En javascript todo es un objeto, el objeto Object está contenido en todos los demás objetos de JavaScript; todos sus métodos y propiedades están disponibles en todos los demás objetos. Un objeto es un contenedor de propiedades de tipo clave-valor. Para definir un objeto vacio se puede hacer: 
	var flight  = new Object();  o  var flight={}; o var flight  = Object.create( null );
Pero para definir un objeto es más inmediato mediante la notación JSON JavaScript Object Notation:

      var flight = {
           airline: "Oceanic",
           number: 815,
           departure: {
                IATA: "SYD",
                time: "2004-09-22 14:55",
                city: "Sydney"
           }
      }

Se puede recuperar los valores con dos notaciones

*	notacion array: flight["airline"]  //Oceanic
*	notacion punto: flight.departure.IATA //SYD

Para agregar propiedades a un objeto basta con hacer: flight.status = “ok”;
Para eliminar una propiedad se emplea el operador delete: delete flight.status
Para comprobar si una propiedad pertenece a un objeto se emplea in: status in flight //true

El objeto JSON proporciona dos funciones para la serialización de objetos al formato JSON:

*	JSON.stringify(object) un objeto se transforma a un string
*	JSON.parse(string) para hacer la des-serializacion en el objeto original

Los arrays permiten la creación de matrices de datos.son objetos  y se pueden definir como:

    	miarray = new Array();
    	miarray[0]="cero";
    	miarray[1]="uno";

o bien

	var myArray=new Array("cero","uno");

Con notación JSON sería:

	var myArray=["cero","uno"];

Los arrays pueden anidarse de esta manera:

	var array = ["uno", "dos", [["a","b","c"],"d"]];
	console.log(array[2][0][2]); //c

Algunos métodos de la clase array son: 

*	sort(): devuelve array ordenado
*	reverse(): devuelve array invertido
*	push(e1, .., en): añade e1, ..,en al final del array
*	pop() extrae último elemento del array


	var a = [1, 5, 3];

	console.log(a.sort());//[1,3,5]
	console.log(a.reverse());//[5,3,1]

	console.log(a.push(false)); //4
	console.log(a); //[5,3,1, false]

	console.log(a.pop())//false
	console.log(a);//5,3,1

Las funciones tambien son objetos, para definir una funcion se debe utiliza la palabra function puede ir asociadas a un nombre o ser anonimas:

	var add = function (a, b) {
    	 return a + b;
	};

	//asignacion a sum el valor retornado de la funcion
	var sum = add(3, 4); // 7

	//asignacion de la función
	var sum = add;
	var resultado = sum(2,4); //7

Cuando una funcion se almacena en un objeto como propiedad lo llamamos metodo. Al invocarse a un metodo "this" hace referencia al objeto:

	var myObject = {
    	      value: 0;
        	  increment: function (inc) {
            	   this.value += (typeof inc === 'number') ? inc : 1;
          	}
	};

	myObject.increment( );
	document.writeln(myObject.value); // 1

	myObject.increment(2);
	document.writeln(myObject.value); // 3

En una función podemos utilizar el array arguments que agrupa todos los parámetros que se le han pasado:

    var sum = function () {
         var i, sum = 0;
         for (i = 0; i < arguments.length; i += 1) {
              sum += arguments[i];
         }
         return sum;
    };
	console.log(sum(4, 8, 15, 16, 23, 42)); // 108

#### Herencia entre objetos

Javascript no tiene clases, es un lenguaje de herencia de prototipos. Eso significa que los objetos pueden heredar propiedades directamente desde otros objetos si los instanciamos con el operador new. A las funciones que creamos para ser instanciadas las llamamos contructores y se define con la primera letra mayuscula.

Todos los objetos tienen una propiedad llamada prototype. nos permite generar nuevas propiedadades y métodos:

    // Creamos una función llamada Quo que genera un objeto con una propiedad status
    var Quo = function (string) {
         this.status = string;
    };

    // Con protoype le damos a todas las instancias un metodo llamado get_status
    Quo.prototype.get_status = function () {
         return this.status;
    };

    // Al instanciar heradamos los prototipos
    var myQuo = new Quo("hola");
    console.log(myQuo.get_status()); // hola

El operador instanceof nos informa si un objeto es instancia de un constructor:
console.log(Quo instanceof myQuo); // true

#### Tratamiento de errores

En javascript hay dos tipos de errores

*	Errores en tiempo de ejecución cuando el script intenta realizar una acción que el sistema no puede ejecutar
*	Errores de sintaxis

Javascript cuenta con manejo de excepciones con las palabras reservadas try, catch y finally. De esta manera de puede separar el código para el manejo de errores de la lógica de aplicación del programa

    a = "XXX";
    try {
         if(typeof a == "undefined" || isNaN(a)) {
              throw new Error('La variable "a" no es un número');
         }
         console.log(a/5);
    } catch(excepcion) {
         console.log(excepcion);
    } finally {
         console.log("estoy en el finally");
    }
    
    //[Error: La variable "a" no es un número]
    //estoy en el finally

#### Pruebas unitarias

#### Eventos, manejadores de eventos(callbacks)
Un evento es una interacción con el entorno (normalmente una acción de un usuario). En el modelo de programación orientada a eventos los scripts se dedican a esperar al evento y el script responde a la acción normalmente procesando esa información y generando un resultado. JavaScript permite asignar una función a cada uno de los eventos de manera que cuando se produce un evento se ejecuta un función manejadora llamadas callback. Los modelos para manejar los eventos pueden ser

*	Modelo básico de eventos definidos como atributos de un elemento HTML, se introdujo en HTML4 y es compatible en todos los navegadores
*	Modelo de eventos estándar. Las versiones más avanzadas del estándar DOM (DOM nivel 2) permiten asociar eventos a objetos del DOM:

    img.onClick = function(){
    }

o bien 

    img.addEventListener("onClick", function(){
    })

#### Ajax Asynchronous JavaScript And XML

El usuario interacciona con la aplicación y la tecnología AJAX mientras se mantiene la comunicación de forma asíncrona con el servidor; de esta forma es posible realizar cambios sobre las páginas sin necesidad de recargarlas. Dio lugar al desarrollo de RIA rich Internet applications, aplicaciones web con características de las aplicaciones de escritorio tradicionales.

AJAX se fundamenta en el uso del objeto XMLHttpRequest (XHR) soportado por los navegadores modernos IE7+, Firefox, Chrome, Safari, and Opera. Se usa para el intercambio de información el servidor. El objeto XHR tiene una propiedad readyState que informa del estado de la petición al servidor, que pasa de 0 petición no emitida a 4 petición finalizada. El evento onreadystatechange se dispara con los cambios de estado:

    xmlhttp = new XMLHttpRequest();
    xmlhttp.onreadystatechange = function() {
         if (xmlhttp.readyState == 4) {
              document.getElementById("hello").innerHTML = xmlhttp.responseText;
         }
    }
    xmlhttp.open("GET", "sayHello.php?name ="+document.getElementById("name").value, true);
    xmlhttp.send(null);

#### Librerias 

También llamados frameworks facilitan el desarrollo de las RIA, implementan utilidades para AJAX, animaciones... Algunos ejemplos de libreria son:

*	Jquery usa selectores CSS para acceder y manipular el DOM. 
*	Prototype implementa las técnicas AJAX y su potencial es aprovechado al máximo cuando se desarrolla con Ruby On Rails.
*	MooTools My object oriented tools cuenta con componentes avanzado de efectos y transiciones para animaciones
*	YUI Yahoo! User Interface Framework se compone de varios componentes: Núcleo YUI, utilidades, controles UI....
*	Ext JS Originalmente construida como una extensión de YUI  puede usarse como extensión jQuery y Prototype, dispone de widgets con distintas funcionalidades
*	Dojo provee de un sistema de paquetes para facilitar el desarrollo modular, es conocido como "la navaja suiza del ejército de las bibliotecas Javascript". 

#### Bibliografía

*	w3schools: http://www.w3schools.com/js/default.asp
*	Introducción a AJAX: http://librosweb.es/ajax/
*	Javascript: The good parts  http://javascript.crockford.com/
*	Eloquent JavaScript: http://eloquentjavascript.net/
*	Learning JavaScript Design Patterns http://addyosmani.com/resources/essentialjsdesignpatterns/boo
*	http://devdocs.io/




