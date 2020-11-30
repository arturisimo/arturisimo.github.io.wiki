Una aplicación es **modular** si las distintas funcionalidades estan encapsuladas en distintos módulos. Se entiende por **acoplamiento** el nivel de dependencia entre los módulos.  El bajo acoplamiento permite:

* Mejorar la mantenibilidad de las unidades de software.
* Aumentar la reutilización de las unidades de software.
* Evitar el efecto onda, ya que un defecto en una unidad puede propagarse a otras, haciendo incluso más difícil de detectar dónde está el problema.
* Minimiza el riesgo de tener que cambiar múltiples unidades de software cuando se debe alterar una.


#### Patron módulo en javascript
Si tenemos una función anónima, el código que se ejecuta internamente en un contexto o **closure**, en cual nos provee de un entorno de ejecución privado:

      (function () {
        .....
      }());
Al tener al final "()" significa que se ejecuta al momento. Por lo que se llama **IIFE Inmediately Invoked Function Expression**

A esta funcion se le pueden pasar variables globales como parámetros de esta manera:

    (function ($, YAHOO) {
        .....  
    }(jQuery, YAHOO));


Un **módulo** trata de encapsular este closure. Las propiedades y métodos definidos en el módulo pueden ser **privadas** (implementación) sólo tienen acceso otros métodos dentro del módulo o **públicas** (interfaz) se pueden llamar desde fuera, si se incluyen dentro del return. Esto nos permite tener un código reusable y modular evitando el spaguetti code.

    var myApp = ( function(){
      //propiedades privadas
      var foo = 'Module Pattern';
      var bar = 'ver 1.0';
     
      //metodo privado
      var sum = function( param1, param2 ){
        return param1 + param2;
      }
     
      return {
        //metodo público
        myMessage: function(){
          return foo + ' ' + bar;
        }
      }
    })();


Los métodos se exportan individualmente con:
exports.metodo_individual = <metodo>

El objeto interfaz completo se exporta con:
module.exports =<objeto_interfaz>




#### Especificación AMD ( Asynchronous Module Definition )

Sirve para definir módulos y declarar explícitamente las dependencias necesarias para cada modulo así como su carga de manera asíncrona.
AMD es una propuesta de **CommonJS**. CommonJS es una iniciativa que trata de ir más allá de la especificación estándar de JavaScript mediante la definición de un conjunto común de APIs: http://www.commonjs.org/specs/
    
    define(
        module_id /*opcional*/,
        [dependencies] /*opcional*/,
        definition function /*function para la intacia del modulo */
    );

    // miModulo.js
    define(['dep1', 'dep2'], function (dep1, dep2) {
        var miModulo = function(){
             ....
            //Usa cualquier atributo de las dependencias
            dep1.atributo
        }
        return miModulo;
    });


#### Requirejs
Requirejs es una libreria que implementa la especificación AMD Para cargar requirejs se hace así:
	
  <script data-main="scripts/main" src="scripts/require.js"></script>

Esta linea cargará require.JS, y después cargará el modulo main ( en scripts/main.js ), el cual tendrá el grueso de la aplicación, Require se encargará de cargar los módulos que sean necesarios nada mas arrancar la aplicación leyendo las dependencias de todos los módulos que sean requeridos:


#### Bibliografía

* http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.html
* API requirejs http://requirejs.org/docs/api.html
* http://abiee.blogspot.com.es/2012/05/descubriendo-requirejs.html
* http://www.adictosaltrabajo.com/tutoriales/tutoriales.php?pagina=introduccionarequirejs
