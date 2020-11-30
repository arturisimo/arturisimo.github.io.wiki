# Apache Maven

[maven.apache.org](https://maven.apache.org)

Es una herramienta open source de la fundación Apache de gestión de proyectos de software. Un proyecto en Maven se define mediante un archivo xml **POM (Project Object Model)** donde se define todo lo que necesita tu proyecto. 
Maven maneja las **dependencias** del proyecto, compila, empaqueta y ejecuta los test. 

Mediante plugins, se añaden más funcionalidades (aparte de los que ya trae por defecto) como por ejemplo generación de mapas de Hibernate a partir de una base de datos, desplegar la aplicación en un servidor...

La ejecución del POM genera un **artefact**. Un artefacto es un componente de software que además podemos incluir en un proyecto como dependencia. Normalmente será un jar, pero podría ser de otro tipo, como un war por ejemplo. Los artefactos pueden tener dependencias entre sí, por lo tanto, si incluimos un artefacto en un proyecto, también obtendremos sus dependencias.
Un **grupo** es un conjunto de artefactos. Así por ejemplo todos los artefactos de Spring Framewok se encuentran en el grupo org.springframework. 

Las dependencia de un artefacto de declara como **<dependency>**. Se indica el identificador de grupo, el identificador del artefacto y la versión.

	<dependency>
		<groupid>org.springframework</groupid>
		<artifactid>spring-orm</artifactid>
		<version>3.0.5.RELEASE</version>
		<scope>runtime</scope>
	</dependency>

**scope** sirve para indicar el alcance de nuestra dependencia y su transitividad. 

La primera vez que se ejectua maven, se genera **repositorio local** en la carpeta **.m2** en la carpeta home del usuario. En ella se guardarán todos los artefactos que maneje maven

	[carpeta_del_usuario]/.m2/repository


La manera de ejecutar maven por linea de comando 

		mvn plugin:comando

Al comando que recibe como parámetro se llama **goal**. Ejemplos de goals nativos (para las funcionalidades básicas) són:

* mvn clean: limpia todas las clases compiladas del proyecto.
* mvn compile: compila el proyecto
* mvn package: empaqueta el proyecto (si es un proyecto java simple, genera un jar, si es un proyecto web, un war... )
* mvn install: instala el artefacto en el repositorio local (/Users/home/.m2)
* mvn test: ejecución de test

Son goal de plugin externos

* mvn hibernate3:hbm2hbmxml el goal es hbm2hbmxml de hibernate 3.X genera los mapas de hibernate a partir de BBDD.
* mvn eclipse:eclipse Para convertir en proyecto de eclipse
* appengine:devserver deploy de un proyecto de Google App Engine en un servidor local 
* appengine:update deploy de un proyecto GAE en un servidor remoto
* mvn tomcat7:run

Los plugins son artefactos, y se incluyen en el pom como **<plugin>**

	<plugin>
        <groupId>com.google.appengine</groupId>
        <artifactId>appengine-maven-plugin</artifactId>
        <version>${appengine.target.version}</version>
        <configuration>
            <enableJarClasses>false</enableJarClasses>
            <disableUpdateCheck>true</disableUpdateCheck>
        </configuration>
        <executions>
            <execution>
                <goals>
                    <goal>endpoints_get_discovery_doc</goal>
                </goals>
            </execution>
        </executions>
    </plugin>




Para crear un proyecto en maven se suelen utilizar los **archetypes** que son unos artefacts que sirven como plantillas para crear proyectos:

	mvn archetype:generate -B -DgroupId=com.app.strutajs -DartifactId=strutajs \ 
		-DarchetypeGroupId=org.apache.struts -DarchetypeArtifactId=struts2-archetype-angularjs \
		-DarchetypeVersion=2.3.24 -DremoteRepositories=http://struts.apache.org


	mvn archetype:generate -Dappengine-version=1.9.27 -Dfilter=com.google.appengine.archetypes:

	mvn archetype:generate -DgroupId=com.app.test.spring  -DartifactId=spring-sample-dao


	    mvn archetype:generate \
        -DarchetypeGroupId=com.github.spring-mvc-archetypes \
        -DarchetypeArtifactId=spring-mvc-quickstart \
        -DarchetypeVersion=1.0.0 \
        -DgroupId=com.app.test.spring \
        -DartifactId=test-spring \
        -Dversion=0.0.1



 Cuando un proyecto maven depende de otros jar maven lo busca en determinados servidores de jars de internet. Archiva es un servidor de jars compatible con maven. De esta forma, podemos montar nuestro propio servidor de jars para maven, en el que almacenar nuestras propias librerías y proyectos. Podremos entonces hacer proyectos que dependan de estas librerías propias y maven sabrá encontrar los jar correspondientes.

Hay además lo que se conocen como repositorios de snapshots. Son repositorios que guardan jar que están todavía en desarrollo, por lo que cambian con frecuencia. En dicho repositorio se guardan los jar que se van generando con su fecha y hora de compilado.
Comandos
mvn install - Con el comando install, crea el artefacto de tu proyecto y lo instala en tu repositorio central


#### Enlaces

* buena introducción a maven2 en [http://today.java.net/pub/a/today/2007/03/01/building-web-applications-with-maven-2.html java.net]
* un enlace a un breve tutorial en español de maven en [http://www.adictosaltrabajo.com/tutoriales/tutoriales.php?pagina=maven adictosaltrabajo]
* una wiki con bastante información sobre maven en [http://www.chuidiang.com/chuwiki/index.php?title=Categor%C3%ADa:Maven Chuwiki]
* otro tutorial de maven en español, esta vez en[http://www.chuidiang.com/java/herramientas/maven.php chuidiang]
* un enlace que explica la creación de arquetipos (en ingles) sacado de la página de maven en [http://maven.apache.org/guides/mini/guide-creating-archetypes.html apache]
* estructura de directorios propuesta por Maven2 completa (en ingles), también sacado de maven en [http://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html apache]
* información de como organizar los recursos de una aplicación web en el despliegue(en ingles), de nuevo en maven en [http://maven.apache.org/plugins/maven-war-plugin/examples/adding-filtering-webresources.html apache]
*Enlace a FAQ de maven http://maven.apache.org/general.html


#### Desarrollo de un proyecto con Maven en eclipse

Los proyectos maven son totalmente enfocados a la modularización, así que el desarrollo viene influido por esta filosofía.

Como primer paso debemos crear el proyecto maven o descargarlo de algún soporte de control de versiones. Una vez que tenemos el proyecto creado normalmente suele seguirse los siguientes pasos:

* Ejecutar el comando mvn eclipse:eclipse para crear el proyecto en eclipse y que incluya las dependencias que tiene nuestro proyecto declaradas en el fichero .pom.

* Desarrollamos el código.

* Una vez terminado el desarrollo se ejecuta el comando mvn install para que todos los proyectos a nivel local puedan tener acceso a la nueva versión de la libreria.

* Una vez que se tiene una release, se ejecua el comando mvn deploy para subirlo al repositorio y que todos los proyectos a nivel de repositorio puedan tener acceso a esta nueva release del proyecto.