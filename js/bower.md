
Bower es un proyecto open-source salido de Twitter. Funciona de forma parecida a NPM en Node.js. En un fichero JSON anotamos las librerías que necesitamos y con un simple comando se nos descargarán en el directorio que queramos de nuestra aplicación.
	
## Instalacion
	
		$ sudo npm install -g bower
	
	
## Descarga de librerias</h3>

En el directorio principal de nuestro proyecto creamos un fichero **bower.json** en el cual indicamos el nombre de nuestra aplicación, versión y las librerías que necesitamos:
	
		{
			"name": "MiApp",
			"version": "0.0.1",
			"dependencies": {
				"normalize-css": "*",
				"modernizr": "*",
				"jquery": "~2.0.2",
				"underscore": "*",
				"backbone": "*",
				"requirejs": "*",
				"mustache": "*"
			}
		}
	

Mediante el fichero **.bowerrc** indicamos el directorio donde queremos que se queden guardados
	

	{
		"directory": "public/vendor",
		"json": "bower.json"
	}

	
y con el comando **install** se descargan
	
	$ bower install
	

## Comandos
	

* Buscar paquetes $ bower search bootstrap
* Info de la libreria
* Actualizacion de librerias bower update

	
## Bibliografia
	 
* http://bower.io/
* https://carlosazaustre.es/blog/manejando-librerias-javascript-con-bower
	
	
