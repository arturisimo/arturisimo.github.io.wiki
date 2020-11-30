Grunt.js es una librería JavaScript que nos permite configurar tareas automáticas y así ahorrarnos tiempo en nuestro desarrollo y despliegue de aplicaciones webs.
Mediante el archivo Gruntfile.js, indicamos las tareas que queremos automatizar con un simple comando y las escribimos en él en formato JSON.

## Instalacion

		$ sudo npm install -g grunt
		$ npm install -g grunt-cli

	
## Gruntfile

El archivo **>grunt.file** define qué tareas se ejecutan. El esquema seria:
	
		module.exports = function(grunt) {
			grunt.initConfig({
				propiedadExterna: ...,
				tarea: {
					options: {
						// opciones especificas de tarea que sobreescribirán las por defecto.
					},
					destino: {
						options: {
							// opciones especificas de destino que sobreescribirán las de la tarea.
						},
						propiedad1: ...,
						propiedad2: ...
					}
				}
			});
			
			//descarga de los pluggins
			grunt.loadNpmTasks('...');
			grunt.registerTask('default', ['tarea']);
		}

	
un ejemplo
	
	{
	  "name": "prueba-grunt",
	  "version": "0.0.1",
	  "description": "Pequeña prueba de Grunt.js",
	  "author": "Jonathan Wiesel",
	  "license": "MIT",
	  "devDependencies": {
	    "grunt": "^0.4.4",
	    "grunt-contrib-uglify": "^0.4.0"
	  }
	}
		
	
	grunt.loadNpmTasks('grunt-contrib-uglify')
	grunt.loadNpmTasks('grunt-contrib-watch');  
	grunt.loadNpmTasks('grunt-contrib-stylus');  
	grunt.loadNpmTasks('grunt-contrib-cssmin');  
	grunt.loadNpmTasks('grunt-bg-shell')
	

## Bibliografia
	
* <a href="http://gruntjs.com/" target="_blank">http://gruntjs.com/</a></li>
* <a href="http://codehero.co/como-utilizar-gruntjs/" target="_blank">http://codehero.co/como-utilizar-gruntjs/</a></li>
* <a href="https://carlosazaustre.es/blog/automatizar-tareas-en-javascript-con-grunt-js/" target="_blank">https://carlosazaustre.es/blog/automatizar-tareas-en-javascript-con-grunt-js/</a></li>

