# Integración continua

Se entiende por **integración** la compilación y ejecución de tests y generar informes de todo un proyecto.

La **integración continua** consiste en hacer integraciones automáticas de un proyecto lo más a menudo posible para así poder detectar fallos cuanto antes.

![Integración continua](static/img/integracion-continua.jpg "Integración continua")


### Jenkins
Jenkins es una herramienta para la integración continua open source escrito en Java, corre en un servidor que es un contenedor de servlets. Soporta herramientas de control de versiones como Subversion  y puede ejecutar proyectos basados en Apache Ant y Apache Maven, así como scripts de shell y programas batch de Windows. Jenkins se encargará de mirar periódicamente si ha habido cambios en los fuentes en el SVN. Si ha habido cambios, sacará los fuentes y los compilará. Si todo el proceso es correcto, dejará los jar a disposición del que los necesite. Si el compilado falla, enviará un correo.

https://wiki.jenkins-ci.org/display/JENKINS/Installing+Jenkins+on+Ubuntu
https://enmejoracontinua.wordpress.com/2012/10/06/instalacion-jenkins-ubuntu/


http://agilebox.lebrijo.com/index.php/documentation/configuration-cheatsheet
http://javablog.eliumontoya.com/home/integracioncontinua%C2%BFquees

Configuration Cheatsheet
E-mail	
Print	
PDF	

This is a little resume for quickly reference of the AgileBox configuration parameters.
Basic Conf
Operating System

VirtualBox image system characteristics:

    Ubuntu Desktop 10.10
    40 GB Hard Disk
    1024 MB Ram

OS Credentials: devsys/devsys

Manual Network conf:

    Computer Name: devmansys
    IP: 192.168.0.1/24
    Gateway: 192.168.0.1
    DNS: 192.168.0.1

LAMP Server

Apache/2.2.16 base dir: /var/www

MySQL 5.1.49

    Credentials: root/devsys
    PhpMyAdmin: http://localhost/phpmyadmin

Tomcat

    URL: http://localhost:8080/
    CATALINA_HOME=/usr/share/tomcat6
    webapps: /var/lib/tomcat6/webapps/
    Manager app credentials: devsys/devsys

Maven

Environment variables:

    JAVA_HOME=”/usr/lib/jvm/java-6-openjdk/”
    M2_HOME=”/usr/local/apache-maven”
    M2=”/usr/local/apache-maven/bin”
    MAVEN_OPTS=”-Xms256m -Xmx512m”

Servers
Subversion

System directory: /var/svn Credentials (Read/Write): devsys/devsys URL: http://localhost/svn/
Nexus

Important nexus locations:

    Installation dir: /usr/local/nexus
    Configuration: nexus/conf/plexus.properties
    Lib Store: /usr/local/sonatype-work/nexus
    Log: /usr/local/nexus/logs/wrapper.log

The nexus webapp: http://localhost:8081/nexus/

Default nexus credentials: admin/admin123, and I added devsys/devsys
Jenkins

Installation caracts:

    Daemon /etc/init.d/jenkins
    Log file will be placed in /var/log/jenkins/jenkins.log
    /etc/default/jenkins will capture configuration parameters for the launch.

URL: http://localhost:8082/
Sonar

Created database:

    name: sonar
    credentials: sonar/sonar

Credentials:

    Default: admin/admin
    I created: devsys/devsys

URL: http://localhost:9000/
