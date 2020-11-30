##Gradle

http://gradle.org

Gradle es una herramienta de **project automation**, automatizar la construcción de nuestros proyectos (tareas de compilación, testing, empaquetado y el despliegue). Emplea **DSL Domain Specific Language** para declarar la formas de construir el proyecto en vez de XML. DSL está basado en Groovy 

Tiene soporte para tareas “Ant” y coporta para publicar o tomar dependencias a los repositorios de “Maven” o “Ivy”, así que podemos reutilizar todo lo que usabamos de ellos.

####Hola mundo

	$ gradle -version

		------------------------------------------------------------
		Gradle 2.2
		------------------------------------------------------------

		Build time:   2014-11-10 13:31:44 UTC
		Build number: none
		Revision:     aab8521f1fd9a3484cac18123a72bcfdeb7006ec

		Groovy:       2.3.6
		Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
		JVM:          1.7.0_51 (Oracle Corporation 24.45-b08)
		OS:           Linux 3.8.0-35-generic amd64

	$ vi build.gradle

		task holaMundo << {
			println 'Hola mundo!!!'
		}

	$ gradle holaMundo

		:holaMundo
		Hola mundo!!!

		BUILD SUCCESSFUL

		Total time: 4.628 secs
	
	$ gradle -q holaMundo
		
		Hola mundo!!!


####Tareas
El fichero consiste en una serie de tareas **tasks** y cada una de ellas depende del resultado de la anterior. En realidad, toda tarea es una clase de Groovy, del tipo DefaultTask. Se define una **clausura** entre {} a la instancia de DefaultTask
	
	//declaracion de un variable
	def greeting = 'Hello Gradle'

	//nueva tarea
	task hello << {
	    println greeting
	}
	 
	//añade a la tarea ya definida 
	hello << {
	    println 'Under the hood lays all the power of Groovy'
	}




    

http://www.cocoaosx.com/2014/01/21/tutorial-de-gradle-y-groovy-en-espanol/