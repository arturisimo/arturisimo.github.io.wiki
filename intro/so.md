Introducción

Características y elementos constitutivos. Sistemas Windows. Sistemas Unix y Linux. Sistemas operativos para dispositivos móviles. 

El Sistema operativo SO es el  programa básico que utiliza un ordenador. Se encarga de controlar y gestionar eficazmente todos los dispositivos y recursos de hardware. Las aplicaciones no interactúan directamente sobre el hardware sino que se apoyan en el sistema operativo. 

Tareas de un SO:
Comunicación con los dispositivos de E/S
Coordinación de procesos simultáneos ( Para SO Multitarea )
Gestión de la Memoria ( Memoria Virtual )
Administración de Recursos y Permisos ( Para SO Multiusuario)
Gestión de Programas y Datos
Coordinación y Gestión de Comunicaciones y Redes 

Se pueden clasificar, por el número de Usuarios, por el número de Tareas (multitarea), por el número de Procesadores (Uniproceso, Multiproceso).

La interacción del Usuario con el SO se realiza mediante la Interfaz, podemos distinguir la linea de comandos (MS-DOS Microsoft Disk Operative System se convirtió en un 
estándar para los PC compatibles con IBM PC)y la interfaz Gráfica GUI (El primer ordenador en el que apareció con un interfaz gráfico fue el primer Apple Machintosh 1984).
Algunos SO son:
Unix 1970 SO escrito en C multiusuario y multitarea ampliamente en servidores
Linux 1991
Windows: MS-DOS 1981, Windows 1990
Mac OS 1984

Gestión de procesos
Un proceso es el conjunto de datos que representa a un programa en ejecución. Un proceso se compone de:
Código ejecutable: Instrucciones que ejecuta el programa.
Datos de programa: Variables que usará el programa en su ejecución.
Contexto: Estado de la CPU, así como otras informaciones relevantes para describir al proceso.
Los SO son entornos de multiprogramación, en los que hay varios programas ejecutándose pseudo-simultáneamente, caada uno de estos programas está representado mediante un proceso.
Históricamente, los sistemas han evolucionado en la siguiente progresión:
Proceso en serie: Los programas se introducían de forma manual en el ordenador. No hay multiprogramación.
Proceso batch: Se establece un sistema para encolar los programas y que se ejecuten en sucesión. Sigue sin haber multiprogramación.
Batch con multiprogramación: Para aprovechar mejor la CPU, cuando un programa del proceso batch ejecuta una operación de E/S, se conmuta a otro programa hasta que ésta acabe.
Tiempo compartido: Se divide el tiempo de CPU en pequeñas fracciones, asignándose cada una de ellas a un programa. De esta manera se simula la ejecución en paralelo de todos los programas.
Planificación de procesos

En un sistema multiprogramado, en el que hay varios procesos en ejecución, la política que definirá a qué proceso se le asigna la CPU en un momento dado es crucial para el buen rendimiento del sistema. 
El planificador se encargará de decidir qué proceso debe ejecutarse en un momento dado siguiendo un algoritmo de planificación. Según la técnicas de planificación podemos clasificar los algoritmos en:
Apropiativas Un proceso en ejecución puede ser interrumpidos por el SO para asigarle la CPU a otro proceso en función de los criterios 
No Apropiativas Un proceso en ejecución no abandona el procesador hasta que termina,
Los algoritmos de planificación són:
First Come Firt Served o FIFO (no apropiativo) La carga se procesa en orden de llegada.
Primero el más corto SJF: (apropiativo) En cada momento, se envía a la CPU el proceso más corto. 
Por prioridades o Event-Driven ED: (apropiativo) cada proceso se le asocia una prioridad, a partir de las cual se establece su orden  para la planificación. Para igual prioridad se sigue el FIFO
Round-robbin: Se establece un tiempo (quantum) para cada proceso, al final del cual debe ceder la CPU para ser asignada a otro proceso.
Colas Multinivel MLQ (apropiativo) 
Hilos
La mayoría de SO soportan lo que se conoce como hilos o threads. La diferencia respecto a los procesos es que todos los hilos de un mismo proceso comparten el mismo contexto, es decir, espacio de direcciones y variables, y asignación de recursos. 

Problemas de los sistemas multiproceso
El hecho de ejecutar varios procesos a la vez, compartiendo por tanto los recursos de la máquina, da lugar a diferentes problemas:
Exclusión mutua: Al acceder un proceso a un mismo recurso en un momento dado. Para conseguir la exclusión mutua en el acceso a un recurso, hay básicamente dos enfoques; utilizar mecanismos provistos por el SO como Semáforos, Monitores o paso de mensajes o bien utilizar algoritmos que organicen el acceso a los recursos de forma ordenada:
Algoritmo de Dekker: Usar un flag para indicar la intención de entrar en la sección crítica. A continuación, si el turno es de otro proceso, abandonar la intención hasta que el otro proceso haya acabado. En ese momento ya podemos entrar a la región crítica.
Algoritmo de Peterson: Versión simplificada del anterior. Consiste en establecer el flag de intención, y a continuación dar el turno al otro proceso hasta que lo suelte. EnLa inanición se da cuando un proceso ve negado perpetuamente el acceso a un recurso, por lo que nunca puede finalizar su ejecución. Esto se debe generalmente a la ejecución de otros procesos con mayor prioridad a los que siempre se les asignan los recursos. ese momento ya podemos entrar en la región crítica.
Algoritmo de la panadería: Consiste básicamente en asignar a los procesos un número que indicará el orden de acceso. A partir de ahí, los procesos esperarán hasta que sea su turno.

Interbloqueos o deadlock se da cuando dos procesos esperan mutuamente a que el otro libere un recurso para continuar.

Inanición: La existencia de procesos de diferentes prioridades puede dar lugar a que algunos procesos no reciban tiempo de CPU al estar permanentemente superados por otros de mayor prioridad.
Gestión de memoria

Generalmente, los programas se almacenan en forma de ficheros en algún medio de almacenamiento. A la hora de ejecutar un programa, es necesario leer este fichero y cargarlo en memoria principal para su ejecución siguiendo estos pasos:
Enlazado: Consiste en determinar y reunir todos los módulos que componen un programa, El enlazado puede ser estático, en el momento de la compilación, se determinan los módulos necesarios para el programa, y se integran en el fichero ejecutable final, o dinámico el ejecutable se genera en tiempo de ejecución.
Carga: En el fichero, las direcciones de las diferentes variables se almacenan en forma relativa. Antes de ejecutar el programa, es necesario transformar estas direcciones a las direcciones reales que usará el programa una vez en ejecución.

Estrategia de organización de memoria
En un sistema operativo multiprogramado, en el que a lo largo del tiempo van a ejecutarse diferentes programas, y donde por tanto entrarán y saldrán de memoria gran cantidad de procesos, es importante planificar la estrategia de organización de memoria. A continuación se muestran los principales esquemas.
Partición dinámica
Paginación
Segmentación
Segmentación paginada

Memoria virtual
El esquema de memoria virtual consiste en establecer, para cada proceso, un espacio de direcciones virtual, e independiente del espacio de memoria real. En tiempo de ejecución, el SO se encargaría de mapear este espacio virtual a la memoria real.
Una ventaja fundamental de este sistema es que permite tener cargada en memoria únicamente la parte de un programa que se está ejecutando, cargando las páginas a medida que se necesitan y descargándolas (por ejemplo a disco) cuando ya no se usan. De esta manera es posible ejecutar programas que requieren más memoria que la existente físicamente.
El conjunto de páginas de un proceso que están cargadas en memoria en un momento dado es lo que se conoce como el conjunto residente del proceso. 
Aunque generalmente la memoria virtual se utiliza en conjunción con la paginación, también es posible hacerlo en un esquema segmentado.
La memoria virtual ralentiza notablemente el funcionamiento del sistema, ya que para cada acceso a memoria se requieren dos operaciones: una para traducir la dirección virtual a una dirección real, y otra con el acceso en sí. Para aliviar este problema, los microprocesadores modernos disponen de mecanismos hardware que facilitan el proceso. 
Un de las facilidades que incluyen los microprocesadores es el TLB (Translation Lookaside Buffer), que no es más que una pequeña caché muy rápida (generalmente asociativa) que contiene parte de la tabla de páginas del proceso, a CPU traduce las direcciones virtuales a direcciones físicas mediante el TLB, sin necesidad de accesos a memoria adicionales a la tabla de páginas. 

Políticas de reemplazo de páginas
En muchas ocasiones, la carga de una página en memoria implica la descarga de otra que ya estuviera allí. Escoger una buena política de reemplazo es fundamental para obtener un buen rendimiento del sistema, ya que las cargas de páginas son costosas en tiempo de ejecución. La opción ideal sería descargar de memoria la página a la que se va a tardar más tiempo en acceder, pero como eso es un dato imposible de obtener, existen diferentes esquemas que intentan aproximarse al ideal:
FIFO: Se extrae siempre la página que lleva más tiempo en memoria. Poco preciso.
Menos Usada Recientemente (Least Recently Used) LRU: Se mantiene un registro de accesos a cada página, y se descarga aquella que menos se ha usado recientemente. Es más eficiente que FIFO, pero es costoso de implementar.
Política del reloj: Se basa en almacenar, para cada página, un bit que se activa al acceder a ella. A la hora de descargar páginas, se recorre de forma circular la lista de páginas hasta encontrar una página a 0. A medida que se recorre, se van poniendo los 1s a 0s, de modo que en el peor caso (todas las páginas están a 1) se volvería a la primera página. La eficiencia de este esquema es cercana a la de LRU, pero es mucho más sencillo de implementar.
En cualquiera de estas políticas, si se descarga una página y en poco tiempo se vuelve a acceder, el sistema se resiente innecesariamente. 
Una forma de aliviar este problema es, al descargar una página, no borrarla de memoria sino simplemente quitarla de la tabla de páginas y guardar su referencia en una FIFO. Cuando realmente sea necesario liberar memoria, ir descargando las páginas de la FIFO, pero si la política de reemplazo se ha equivocado y se vuelve a acceder a una página supuestamente descargada, restaurarla será casi instantáneo. 
Para poder implementar este sistema, hay que iniciar las acciones de reemplazo antes de agotar completamente la memoria, de modo que se disponga de algo de margen. En realidad, este esquema es similar a una caché.
Gestión del conjunto residente
Para maximizar el número de procesos que pueden estar en memoria en un momento dado y, por tanto, el grado de multiprogramación del sistema, se suele limitar el número de páginas que puede tener simultáneamente en memoria un proceso, o lo que es lo mismo, su conjunto residente. Es importante establecer con precisión este tamaño, ya que un conjunto residente demasiado grande reduce el grado de multiprogramación del sistema, mientras que uno demasiado pequeño aumenta innecesariamente el número de fallos de página en el sistema.
La gestión del conjunto residente también establece el alcance de la sustitución de páginas: puede ser local (se descargan páginas del proceso que ha provocado el fallo) o global (se consideran las páginas de todos los procesos).
La asignación de tamaño del conjunto residente puede ser de dos tipos:
Fija: Se asigna un número N fijo de páginas que puede tener en memoria un proceso, y este N se mantiene constante a lo largo de la ejecución del proceso. Implica alcance local.
Variables: El valor de N va cambiando durante la vida del proceso según diferentes parámetros.
En un esquema variable de asignación del conjunto residente, el valor de N fluctúa a lo largo de la ejecución del proceso. Idealmente, el valor de N debería ser aquel que produce un número de fallos de página mínimo. Las siguientes estrategias intentan acercarse a este ideal:
Estrategia del conjunto de trabajo: Se monitoriza periódicamente a qué páginas accede el proceso, y se establecen estas páginas como su conjunto residente. Es un esquema difícil de implementar.
Estrategia de frecuencia de fallos: Se establecen umbrales para la frecuencia de fallos provocados por el proceso en un intervalo concreto. Si se supera el umbral superior, se aumenta el tamaño del conjunto residente, mientras que si no se llega al umbral inferior, se reduce. Es fácil de implementar, pero tiene problemas en los transitorios (carga, reubicaciones del proceso, etc.).
Estrategia de muestreo: Se funciona como en la estrategia de frecuencia de fallos, pero no se hace el recuento continuamente sino que sólo se hace cada cierto tiempo. Esto hace que sea menos sensible a los períodos transitorios.
Hiperpaginación
Cuando el tiempo dedicado por el sistema a los fallos de página supera al tiempo utilizado en la ejecución de los procesos, se dice que el sistema ha entrado en hiperpaginación. La causa de la hiperpaginación suele ser una excesiva multiprogramación, que provoca que el conjunto residente de todos los procesos sea insuficiente, y se disparen los fallos de página.
Algunas soluciones a este fenómeno son:
Utilizar una estrategia de gestión del conjunto residente, ya que estas estrategias no permiten lanzar un proceso hasta que no haya disponibles como mínimo tantas páginas de memoria como el tamaño de su conjunto residente.
Ajustar el grado de multiprogramación del sistema según el tiempo entre fallos, aumentándolo o disminuyéndolo según evolucione.
Suspender procesos hasta que la situación se estabilice. A la hora de escoger qué procesos suspender, se pueden utilizar diferentes criterios: prioridad, tamaño en memoria, número de fallos que ha provocado, etc.
Gestión de ficheros
Gestión de entrada y salida

UNIX LINUX
Un núcleo Unix es un programa escrito casi en su totalidad en C con excepción de una parte del manejo de interrupciones, expresada en el lenguaje ensamblador del procesador. Las funciones del núcleo son permitir la existencia de un ambiente en el que sea posible atender a varios usuarios y múltiples tareas en forma concurrente, repartiendo al procesador entre todos ellos, e intentando mantener en grado óptimo la atención individual.
El núcleo opera como asignador de recursos para cualquier proceso que necesite hacer uso de las facilidades de cómputo.
Creación de procesos, asignación de tiempos de atención y sincronización. 
Asignación de la atención del procesador a los procesos que lo requieren. 
Administración de espacio en el sistema de archivos, que incluye: acceso, protección y administración de usuarios; comunicación entre usuarios y entre procesos, y manipulación de E/S y administración de periféricos. 
Supervisión de la transmisión de datos entre la memoria principal y los dispositivos periféricos. 
Reside siempre en la memoria principal y tiene el control sobre la computadora, por lo que ningún otro proceso puede interrumpirlo; sólo pueden llamarlo para que proporcione algún servicio de los ya mencionados. Un proceso llama al núcleo mediante módulos especiales conocidos como llamadas al sistema.
Consta de dos partes principales: la sección de control de procesos y la de control de dispositivos. La primera asigna recursos, programas, procesos y atiende sus requerimientos de servicio; la segunda, supervisa la transferencia de datos entre la memoria principal y los dispositivos del ordenador. En términos generales, cada vez que algún usuario oprime una tecla de una terminal, o que se debe leer o escribir información del disco magnético, se interrumpe al procesador central y el núcleo se encarga de efectuar la operación de transferencia.
Cuando se inicia la operación de la computadora, debe cargarse en la memoria una copia del núcleo, que reside en el disco magnético (operación denominada bootstrap). Para ello, se deben inicializar algunas interfaces básicas de hardware; entre ellas, el reloj que proporciona interrupciones periódicas. El núcleo también prepara algunas estructuras de datos que abarcan una sección de almacenamiento temporal para transferencia de información entre terminales y procesos, una sección para almacenamiento de descriptores de archivos y una variable que indica la cantidad de memoria principal.
A continuación, el núcleo inicializa un proceso especial, llamado proceso 0. En Unix, los procesos se crean mediante una llamada a una rutina del sistema (fork), que funciona por un mecanismo de duplicación de procesos. Sin embargo, esto no es suficiente para crear el primero de ellos, por lo que el núcleo asigna una estructura de datos y establece apuntadores a una sección especial de la memoria, llamada tabla de procesos, que contendrá los descriptores de cada uno de los procesos existentes en el sistema.
Después de haber creado el proceso 0, se hace una copia del mismo, con lo que se crea el proceso 1; éste muy pronto se encargará de "dar vida" al sistema completo, mediante la activación de otros procesos que también forman parte del núcleo. Es decir, se inicia una cadena de activaciones de procesos, entre los cuales destaca el conocido como despachador, o planificador, que es el responsable de decidir cuál proceso se ejecutará y cuáles van a entrar o salir de la memoria central. A partir de ese momento se conoce el número 1 como proceso de inicialización del sistema, init.
El proceso init es el responsable de establecer la estructura de procesos en Unix. Normalmente, es capaz de crear al menos dos estructuras distintas de procesos: el modo monousuario y el multiusuario. Comienza activando la shell en la terminal principal, o consola del sistema, proporcionándole privilegios de "superusuario". En la modalidad de un solo usuario la consola permite iniciar una primera sesión, con privilegios especiales, e impide que las otras líneas de comunicación acepten iniciar sesiones nuevas. Esta modalidad se usa con frecuencia para revisar y reparar sistemas de archivos, realizar pruebas de funciones básicas del sistema y para otras actividades que requieren uso exclusivo de la computadora.
Init crea otro proceso, que espera a que alguien entre en sesión en alguna línea de comunicación. Cuando esto sucede, realiza ajustes en el protocolo de la línea y ejecuta el programa login, que se encarga de atender inicialmente a los nuevos usuarios. Si el nombre de usuario y la contraseña proporcionadas son correctos, entonces entra en operación el programa Shell, que en lo sucesivo se encargará de la atención normal del usuario que se dio de alta en esa terminal.
A partir de ese momento el responsable de atender al usuario en esa terminal es el intérprete Shell. 

MICROSOFT WINDOWS
La familia de SO Windows es propiedad de Microsoft MS. Existen dos versiones distintas de SO Windows uno de uso doméstico y otros de uso empresarial.

MS-DOS MicroSoft Disk Operating System es un SO para computadoras basado en x86 lanzado en 1982 fue el principal SO para los PC compatibles con IBM hasta que fue sustituida por SO basados en el kernel NT.
En 1985 se presenta la primera version de MS Windows, compitiendo con el SO de Apple. 
MS Windows v 3.0, lanzado en 1990 con gran éxito comercial, presentaba mejoras en la interfaz de usuario y en la multitarea. 
En 1993 se lanza Windows NT Next Technology para el ambito profesional, basado en el kernel NT, primera versión en utilizar la Multitarea apropiativa.
El 1995 MS Windows 95 con mejoras en la interfaz gráfica, que pasa de una arquitectura multitarea cooperativa de 16 bits a usar una arquitectura multitarea apropiativa de 32 bits. Primera versión en soportar la función de Plug and Play 
2000 Windows Me Windows Millennium Edition (pro) se introduce Universal Plug and Play y en 2001 se lanza Windows XP (home/pro), una versión que se construyó en el kernel NT.
El 2007, Windows Vista. En 2009 se lanza Windows 7 con el objetivo soportar tecnologías móviles como multi-touch. Windows 8 en 2012 con la interfaz ribbon. 
La última versión es Windows 10 (2014) como novedades tiene el interfaz Continuum (multidispositivo), el navegador web Microsoft edge, Windows Hello soporte integrado de huella digital o reconocimiento facial…

Windows Server vNext (2016) SO para uso en servidores. 

Nuevo proceso de reparación de sistemas NTFS: proceso en segundo plano que repara los archivos dañados.
Creación de sesiones de usuario en paralelo: reduce tiempos de espera en los Terminal Services y en la creación de sesiones de usuario a gran escala.
· Cierre limpio de Servicios.
· Sistema de archivos SMB2: de 30 a 40 veces más rápido el acceso a los servidores multimedia.
· Address Space Load Randomization (ASLR): protección contra malware en la carga de controladores en memoria.
· Windows Hardware Error Architecture (WHEA): protocolo mejorado y estandarizado de informe de errores.
· Virtualización de Windows Server: mejoras en el rendimiento de la virtualización.
· PowerShell: inclusión de una consola mejorada con soporte GUI para administración.

Arquitectura de Windows NT
La arquitectura se basa en dos capas con distintos módulos dentro de estas capas.:
Modo usuario : Cuyos programas y subsistemas están limitados a los recursos del sistema a los que tienen acceso. 
Modo kernel: Tiene acceso total al hardware de la máquina, impidiendo a los servicios del modo usuario y a las aplicaciones acceder a al hardware. La arquitectura del kernel se compone de:
El micronúcleo : situado entre la capa de abstracción de hardware y el Executive, proporciona la gestión multiprocesador: gestión de procesos, hilos y tratamiento de interrupciones, y de excepciones.
Capa de abstracción de hardware (Hardware Abstraction Layer o HAL), se encarga de ocultar las diferencias de hardware y por tanto proporciona una plataforma única donde pueda ejecutarse el SO independientemente del HW.
Drivers : utilizados para interactuar con los dispositivos hardware.
Executive : sobre el cual son implementados todos los servicios de alto nivel. Se ocupa de la E/S, la gestión de memoria, Plug&Play, la seguridad y la gestión de procesos.
Bibliotecas de vínculos dinámicos (DLLs Dinamic Link Libraries).


Está formado por subsistemas que pueden pasar peticiones a través del gestor de E/S (localizado en el kernel) a los controladores apropiados.

El subsistema de entorno no puede acceder directamente al hardware, y deben solicitar el acceso a los recursos de memoria a través del Gestor de Memoria Virtual del kernel. Las aplicaciones se ejecutan a menor prioridad que los procesos del núcleo. El subsistema de entorno Win32 puede ejecutar aplicaciones Windows de 32-bits. Contiene la shell, da soporte para ventanas de texto, apagado y manejo de errores graves para todos los demás subsistemas de entorno. 
 
El subsistema integral se compone de un subsistema de seguridad, un servicio de terminal y un servicio de servidor. El subsistema de seguridad se ocupa de los recibos de seguridad, permite o deniega acceso a las cuentas de usuario basándose en los permisos de los recursos, gestiona las peticiones de comienzo de sesión e inicia la autenticación, y determina qué recursos de sistema necesitan ser auditados por Windows 2000. También se encarga del Directorio Activo  (Active Directory). El servicio de terminal es una API al redirector de red, que proporciona el acceso a la red a las computadora. El servicio de servidor es una API que permite a la computadora proporcionar servicios de red. 
Modo núcleo


Gestión de procesos
El proceso se crean como objetos, conjunto de datos, sólo accesibles a través de un conjunto de funciones que los ocultan del resto de aplicaciones. Estas funciones o servicios se activan
por medio de mensajes. El proceso tendrá al menos un hilo, que a su vez puede ejecutar otros hilos, pudiendo hacerlo en paralelo en un sistema multiprocesador.

Windows mantiene dos listas diferentes con la información de todos los procesos e hilos. Cada proceso tiene asociado un bloque o estructura de datos EPROCESS, que apunta al EPROCESS siguiente y al anterior (doble lista enlazada), y la otra estructura es ETHREAD para recoger la información de los hilos.

El algoritmo de planificación está basado en colas de retroalimentación de múltiples niveles con prioridades. Cada cola se gestiona con una política Round Robin.

La planificación se aplica sobre los hilos, no a los procesos (sin tener en cuenta a qué proceso pertenecen los distintos hilos que se ejecutan), y está basada en prioridades, es decir, siempre se ejecutará el hilo de mayor prioridad de la cola de hilos preparados.

Cuando se selecciona un hilo para su ejecución, se le concede un quantum, o intervalo de tiempo durante el cual se permite al hilo ejecutarse antes de que lo haga otro hilo del mismo nivel de prioridad. Los valores de quantum pueden variar.

Aunque se conceda un quantum a un hilo, éste podría no consumirlo completamente porque aparezca en el sistema un nuevo proceso de mayor prioridad, que obligaría al que se está ejecutando a abandonar el procesador.

El sistema trata igual a todos los hilos que tengan la misma prioridad, asignando a cada hilo de mayor prioridad un intervalo de tiempo de procesador con un Round Robin. Si ninguno de estos hilos estuviera preparado para ejecutarse, pasarían a ejecutarse, con la misma política, los
de la prioridad inmediatamente inferior.

En cada uno de estos casos, Windows debe determinar qué hilo debe ejecutarse a continuación, y esta decisión es lo que se conoce como dispatcher.

Cada proceso recibe una prioridad base para todos sus hilos. El sistema se basa en 32 prioridades, del 0 (menor prioridad) al 31 (mayor prioridad):
La prioridad 0 está reservada para el hilo de sistema responsable de poner a cero las páginas libres cuando no las necesiten ningún hilo.
Las prioridades 1 a 15 son las reservadas para los procesos de usuario (prioridades variables).
Las prioridades 16 a 31 están reservadas al SO (prioridades en tiempo real).

El planificador funciona accediendo a la tabla por el proceso de prioridad 31 y viendo si tiene hilos listos para ejecutar. Si los hay toma el primero de la lista y lo ejecuta durante un quantum. Mientras existan procesos preparados de una prioridad superior, el sistema les concederá todo el tiempo que precisen. Este comportamiento se repite para cada una de las entradas de la tabla de prioridades.

En ciertas condiciones un subproceso puede ver incrementada su prioridad base, pero nunca por encima de la prioridad 15 y nunca para subprocesos de prioridad mayor de 15. Si una operación de E/S libera un subproceso, éste ve incrementada su prioridad base de modo que pueda ejecutarse pronto.

También se produce aumento de prioridad si el subproceso estaba esperando por un semáforo, mutex u otro suceso. Estas elevaciones de prioridad van disminuyendo a medida que un subproceso beneficiado va consumiendo por completo suquantum, hasta volver a situarse en su prioridad base.

Gestión de memoria
La gestión de memoria en Windows es de memoria virtual con paginación.
Las aplicaciones de 32 bits tienen un espacio de dirección del proceso de 4GB de memoria. Los sistemas operativos de Microsoft Windows proporcionan a las aplicaciones acceso a 2 GB de espacio de dirección del proceso, específicamente conocido como espacio de dirección virtuales del modo de usuario. Todos los subprocesos pertenecientes a una aplicación
comparten el mismo espacio de direcciones virtuales del modo de usuario.

Los 2 GB restantes se reservan para el SO (también conocido como espacio de dirección del modo de kernel).

El espacio de direcciones virtual se pagina por demanda con tamaño fijo de páginas (mínimo 4KB para arquitecturas x86 y x64bits y 8KB para arquitecturas IA64 y máximo de 4MB para arquitectura x86, 2MB para x64 y 16MB para IA64).

Windows utiliza un algoritmo de paginación por demanda anticipada, es decir, cada vez que se produce un fallo de página, el sistema copiará en memoria la página correspondiente a la referencia a memoria que ha causado el fallo de página y además un conjunto de páginas próximas a ella, tanto anteriores como posteriores, al suponer que, debido a la localidad de las referencias, es casi seguro que en un futuro próximo también se hará referencia a estas páginas, que cuando se quieran utilizar ya estarán en memoria y, por lo tanto, no producirán fallos de páginas adicionales.

El mecanismo de paginación se apoya mucho en el concepto de Conjunto de Trabajo (Working Set) que asegura una cierta cantidad de memoria física para cada proceso.

Windows presta especial atención al momento de arranque de los procesos ya que, como no tienen ninguna página cargada en la memoria, hasta que carguen todas las páginas necesarias se producirán muchos fallos de página. Para optimizar la carga de los procesos, Windows cuenta con lo que se conoce como “Prefetcher” cuya misión es acelerar el proceso de carga.

Si se produce un fallo de página y es necesario sustituir algún marco de página que está en memoria, Windows emplea el algoritmo LRU (aunque algunas versiones utilizan también FIFO).

Permite compartir páginas, al poder proteger contra lectura o escritura las mismas. Igualmente admite que se pueda bloquear una página en memoria que sea crítica, impidiendo que pueda sustituirse ante una falta de página, facilitando así la implementación de aplicaciones en tiempo real.

Gestión de E/S
El sistema de E/S de Windows es el que permite utilizar los dispositivos facilitando el acceso a los mismos e independizando a los programas de los dispositivos, ofreciendo además la seguridad en su uso y la escalabilidad del sistema.

Las entradas y salidas en Windows pueden ser síncronas (el proceso esperará hasta que se haya completado la operación en el dispositivo hardware) o asíncronas (el proceso lanza la operación y sigue con su ejecución y cuando la operación E/S finaliza el SO lo avisa).

En Windows se cargan y descargan los drivers en cualquier momento, evitando que consuman recursos si no se van a utilizar. Esto se hace gracias al Plug and Play (PnP) que permite detectar cualquier dispositivo que se conecte al sistema y cargar el driver correspondiente.

El sistema de E/S se compone de los siguientes módulos:
· El gestor de E/S : define la infraestructura que soporta los drivers de dispositivos. Forma parte del SO.
· El driver de dispositivo : proporciona un interface de E/S para un determinado tipo de dispositivo. Los drivers reciben peticiones canalizadas a través del gestor de E/S y las dirigen al dispositivo concreto, e informan al gestor de que se ha completado la operación de E/S. Estos módulos los desarrollan los fabricantes.
· El gestor de PnP : detecta los dispositivos hardware al conectarse o desconectarse.
· El gestor de energía : facilita al sistema, así como a los drivers de dispositivo, los cambios de estado de consumo de energía eléctrica de acuerdo con la actividad del dispositivo.

Gestión de archivos
En Windows, la asignación del espacio la realiza el subsistema de ficheros en unidades “cluster”, cuyo tamaño depende de la capacidad del disco, normalmente oscila desde 512 bytes hasta 4 Kbytes. Utiliza 64 bits para direccionar los cluster y permite definir ficheros de 264TB (16.384 petabytes).

Windows gestiona los discos y la información que contienen en base a particiones y volúmenes:

Particiones. Cada disco se puede dividir en particiones primarias y extendidas. Las particiones primarias serán aquellas que puedan contener un SO y, por lo tanto, permitan el arranque del SO desde las mismas. De aquí podemos deducir, que el sistema requiere como mínimo una partición primaria en algún disco.

Una partición nunca podrá sobrepasar un disco. Sólo puede haber una partición extendida por disco, y como máximo sólo podrá contener 4 particiones en total.

Una vez creada la partición, es necesario darle formato para que pueda contener datos. Un volumen es sinónimo de partición formateada.

En Windows, las particiones las gestiona el gestor de particiones. Este gestor utiliza el gestor de E/S para identificar las particiones y crear los dispositivos que las representen, es decir, las unidades lógicas correspondientes.

Este gestor envía un comando al gestor de volúmenes (descrito más adelante) para saber si la partición tiene un volumen asociado, y si es así, a partir de ese momento cualquier acción sobre la partición se la notificará al gestor de volúmenes.

Volumen. Un volumen desde el punto de vista del usuario es una partición formateada. Las particiones primarias sólo podrán contener un volumen, mientras que las extendidas podrán albergar varios, teniendo en cuenta que un sistema sólo podrá tener como máximo 24
volúmenes, ya que se identifican por medio de las letras del abecedario, y en inglés sólo tiene 24 letras.

En Windows Server podemos trabajar con dos tipos de discos: 
· Discos básicos. Son los que se basan exclusivamente en tablas de particiones MBR (Master Boot Record) o tablas GPT (GUID Partition Table).
· Discos dinámicos. Se basan en volúmenes dinámicos, que permiten la creación de volúmenes de particiones múltiples tales como simples, distribuidos, espejos, stripes y RAID-5. Los discos dinámicos se particionan con el Administrador de discos lógicos (LDM – Logical Disk
Manager).

Windows trabaja con los siguientes tipos de volúmenes dinámicos:
· Volúmenes distribuidos (spanned). Es un único volumen lógico compuesto por un máximo de 32 particiones libres en uno o más discos. Es una forma de juntar el espacio no asignado en un sistema con varios discos en una única unidad lógica.
· Volúmenes Espejo. En este tipo de volumen, el contenido de la partición se duplica en una partición idéntica en otro disco, aunque se ven como un único volumen y no como dos. Los volúmenes espejo se conocen como RAID de nivel 1 (RAID1) y son tolerantes a fallos.
· Volúmenes divididos (Striped). Similar al volúmen distribuido, utiliza el espacio de varios discos y los convierte en una única unidad lógica.

Utiliza un tipo especial de formato para escribir en el disco y tiene más rendimiento que el volumen distribuido. Los fallos de escritura suelen ser mayores que en el caso del volumen distribuido. Se conocen como RAID de nivel 0 (volúmenes RAID-0).
· Volúmenes RAID-5. Como los volúmenes stripped, pero con tolerancia a fallos ya que distribuyen la información de paridad entre todos los discos miembros del volumen.

Sistemas de ficheros
Windows soporta los siguientes formatos de sistemas de ficheros:
CDFS (sistema de ficheros de CD-ROM): sólo permite la lectura, y soporta los formatos de disco ISO-9660 y Joliet.
UDF : es un subconjunto del formato ISO-13346 con extensiones para formatos como CD-R y DVD-R/RW. UDF está incluido en la especificación DVD y es más flexible que el CDFS.
FAT12, FAT16, y FAT32 : Windows es compatible con el sistema de ficheros FAT por compatibilidad con MS-DOS y otras versiones de Microsoft Windows. El formato FAT (File Allocation Table) incluye un mapa de bits que se utilizan para identificar clusters o bloques en el disco. 
FAT32 tiene una capacidad teórica para direccionar volúmenes de 8 terabytes (TB), no obstante limita los volúmenes a un máximo de 32 GB.
NTFS (New Technology File System): es el formato nativo de Windows Server para los sistemas de ficheros. NTFS utiliza direcciones de disco de 64 bits con lo que podría gestionar volúmenes de hasta 16 exabytes, sin embargo, Windows limita el tamaño de un volumen NTFS a lo que se pueda direccionar con 32 bits, que es un poco menos de 256 TB (con clústeres de 64 KB). NTFS admite ficheros de máximo 16 TB.

NTFS añade características de seguridad de ficheros y directorios, cuotas de disco, compresión de ficheros, enlaces simbólicos basados en directorios, y cifrado. Una de sus características más significativas es la recuperabilidad: registra los cambios que se realizan en los metadatos como si fueran transacciones con la finalidad de que se puedan recuperar en el caso de la pérdida de ficheros o de sus datos.

La estructura central de NTFS es la tabla maestra de archivos MFT (Master File Table), que es una sucesión lineal de registros de tamaño fijo (1 KB). Cada registro de MFT describe un archivo o un directorio, contiene los atributos del archivo, como su nombre y marcas de tiempo, y la lista de direcciones de disco donde están sus bloques. Si un archivo es demasiado grande puede ser necesario emplear más de un registro MFT para contener la lista de todos los bloques. En este caso al primer registro se le denomina registro base, y apunta a los demás registros MFT.


SO móviles
Capas 
Kernel 
El núcleo o kernel proporciona el acceso a los distintos elementos del hardware del dispositivo. Ofrece distintos servicios a las superiores como son los controladores o drivers para el hardware, la gestión de procesos, el sistema de archivos y el acceso y gestión de la memoria. 
Middleware 
El middleware es el conjunto de módulos que hacen posible la propia existencia de aplicaciones para móviles. Es totalmente transparente para el usuario y ofrece servicios claves como el motor de mensajería y comunicaciones, códecs multimedia, intérpretes de páginas web, gestión del dispositivo y seguridad. 
Entorno de ejecución de aplicaciones 
El entorno de ejecución de aplicaciones consiste en un gestor de aplicaciones y un conjunto de interfaces programables abiertas y programables por parte de los desarrolladores para facilitar la creación de software. 
Interfaz de usuario 
Las interfaces de usuario facilitan la interacción con el usuario y el diseño de la presentación visual de la aplicación. Los servicios que incluye son el de componentes gráficos (botones, pantallas, listas, etc.) y el del marco de interacción. Aparte de estas capas también existe una familia de aplicaciones nativas del teléfono que suelen incluir los menús, el marcador de números de teléfono etc... 
Android 
Android es un SO basado con un kernel Linux. Inicialmente fue desarrollado por Android Inc., empresa que Google respaldó económicamente y más tarde, en 2005, la compró. Android fue presentado en 2007 junto la fundación del Open Handset Alliance (un consorcio de compañías de hardware, software y telecomunicaciones) para avanzar en los estándares abiertos de los dispositivos móviles. Google liberó la mayoría del código bajo la licencia Apache 
La estructura del sistema operativo Android se compone de aplicaciones que se ejecutan en un framework Java sobre el núcleo de las bibliotecas de Java en una máquina virtual. Hasta la versión 5.0, Android utiliza Dalvik como máquina virtual con la compilación just-in-time (JIT) para ejecutar Dalvik "dex-code" (Dalvik ejecutable), que es una traducción de Java bytecode. 
Siguiendo el principio JIT, además de la interpretación de la mayoría del código de la aplicación, Dalvik realiza la compilación y ejecución nativa de segmentos de código seleccionados que se ejecutan con frecuencia ("huellas") cada vez que se inicia una aplicación. 
Android 4.4 introdujo el ART (Android Runtime) como un nuevo entorno de ejecución, que compila el Java bytecode durante la instalación de una aplicación. Se convirtió en la única opción en tiempo de ejecución en la versión 5.0.3Las bibliotecas escritas en lenguaje C incluyen un administrador de interfaz gráfica (surface manager), un framework OpenCore, una base de datos relacional SQLite, una Interfaz de programación de API gráfica OpenGL ES 2.0 3D, un motor de renderizado WebKit, un motor gráfico SGL, SSL y una biblioteca estándar de C Bionic. El sistema operativo está compuesto por 12 millones de líneas de código, incluyendo 3 millones de líneas de XML, 2,8 millones de líneas de lenguaje C, 2,1 millones de líneas de Java y 1,75 millones de líneas de C++. 
iOS 
(anteriormente denominado iPhone OS) es un SO móvil de Apple. Apple, Inc. no permite la instalación de iOS en hardware de terceros. La interfaz de usuario de iOS está basada en el concepto de manipulación directa, usando gestos multitáctiles. La pantalla principal (SpringBoard) es donde se ubican los iconos de las aplicaciones . Las capas de abstracción de iOs són: 
Cocoa Touch Es la capa superior, la que los usuarios utilizan para interactuar con las aplicaciones, es decir, la capa visible. Es la zona donde nos encontramos los componentes visuales. 
Media Se trata de una capa basada en la mezcla de lenguaje C y Objective C que contiene las tecnologías que dan acceso a ficheros multimedia relacionados con audio, gráficos, vídeos, etc. 
Core Services Se trata de la capa de servicios principales disponibles en el dispositivo y que pueden ser utilizados por todas las aplicaciones, como pueden ser: base de datos SQLite, acceso a la red, soporte para XML. 
Core OS. El núcleo del sistema. iOS se deriva de Mac OS X, que a su vez está basado en Darwin BSD, y por lo tanto es un SO Unix. . Elementos de seguridad, memoria, procesos o manejo de ficheros son los que podemos encontrar en esta capa.Windows Phone 
Anteriormente llamado Windows Mobile es un S.O. móvil compacto desarrollado por Microsoft, se basa en el núcleo del sistema operativo Windows CE y cuenta con un conjunto de aplicaciones básicas, actualmente va por la versión 10. Está diseñado para ser similar a las versiones de escritorio de Windows estéticamente y existe una gran oferta de software de terceros disponible para Windows Mobile, la cual se puede adquirir a través de la tienda en línea Windows Marketplace for Mobiles. 
BlackBerry 6 
BlackBerry es un sistema desarrollado por Research In Motion RIM. 
Symbian 
Fue producto de la alianza de varias empresas de telefonía móvil, entre las que se encuentran Nokia como la más importante 
El sistema operativo Symbian es una colección compacta de código ejecutable y varios archivos, la mayoría de ellos son bibliotecas vinculadas dinámicamente (DLL por sus siglas en inglés) y otros datos requeridos, incluyendo archivos de configuración, de imágenes y de tipografía, entre otros recursos residentes. Symbian se almacena, generalmente, en un circuito flash dentro del dispositivo móvil. Gracias a este tipo de tecnología, se puede conservar información aun si el sistema no posee carga eléctrica en la batería, además de que le es factible reprogramarse, sin necesidad de separarla de los demás circuitos. Las aplicaciones compatibles con Symbian se desarrollan a partir de lenguajes de programación orientados a objetos como C++, Java (con sus variantes como PJava, J2ME, etc.), Visual Basic para dispositivos móviles, entre otros, incluyendo algunos lenguajes disponibles en versión libre. 
Firefox O.S 
Basado en HTML5 con núcleo Linux, para smartphones y tabletas. Es desarrollado por Mozilla Corporation. Está diseñado para permitir a las aplicaciones HTML5 comunicarse directamente con el hardware del dispositivo usando JavaScript y Open Web APIs. 
Ubuntu Touch 
SO basado en Linux. Es desarrollado por Canonical Ltd

Preguntas
En un sistema de memoria paginada, la tabla donde se almacena la correspondencia entre direcciones lógicas y físicas, se denomina: 
a) TLB: Translation Lookaside Buffer. 		b) TTL: Translation Table Location. 
c) ATL: Address Translation Lookup. 		d) ATB: Address Table Buffer. 

26. El algoritmo de Peterson corresponde a: 
a) Un algoritmo de ordenación de listas. 
b) Un método de ordenación en un sistema distribuido. 
c) Una política de sustitución de páginas al producirse un fallo de página. 
d) Una solución al problema de la exclusión mutua.

17) ¿Cuál de estos conceptos se introduce con el SO Windows 2000? 
a) ACPI (Advanced Configuration and Power Interface) 	b) NTFS 
c) AD (Active Directory) 					d) Todos 
	 
18) Si hablamos de FAT sabemos que es la organización de disco propia del DOS. ¿Cuál de las siguientes es una organización de disco propia de Linux? 
a) Hba 	b) Pre3 	c) Lnx 		d) Ext2

43) ¿Cuál de las siguientes afirmaciones sobre el sistema de gestión de archivos NTFS es correcta? 
a) NTFS es propio y exclusivo de Unix. 	
b) NTFS es propio y exclusivo de Windows. 
c) NTFS es software de fuente abierta, licencia GNU. 
d) NTFS es el predecesor del sistema de gestión de archivos FAT.

¿Para qué se utiliza el servicio SMB de Windows? 
a) Para configurar un proxy-inverso en la salida a Internet. 
b) Para realizar backups remotos y cronificados. 
c) Para compartir archivos e impresoras. 
d) Para configurar redes wifi.

46) En el sistema operativo Windows, la diferencia básica entre una llamada al sistema y una llamada a una librería es que: 
a) Una llamada al sistema se ejecuta en el espacio de usuario, y la llamada a una librería en el kernel. 
b) Una llamada al sistema se ejecuta en el kernel, y la llamada a una librería en el espacio de usuario. 
c) La llamada al sistema está programada en lenguaje máquina, y la llamada a una librería en lenguaje de script. 
d) No existen diferencias, puesto que el sistema está constituido por librerías.

En LINUX, ¿cuál de los siguientes es  un sistema de archivos especial que se  genera en la memoria del sistema?. 
a) /stat 	b) /var 	c) /sys 	d) /proc  

En LINUX, ¿qué comando usaremos para ver los sistemas de archivos que soporta nuestro Kernel?. 
a) cat /proc/filesystems 		b) cat /proc/devices 
c) cat /sys/filesystems 		d) ls /proc/filesystems 

60 Si tenemos en un fichero crontab la información:  08  6  7,10  * * /bin/opos/comprimir.sh. El fichero comprimir.sh se ejecutará: 
a) el 6 de Julio. 		b) el 7 de Agosto. 
c) el 6 de Octubre. 		d) todos los días de Julio y Octubre. 

En LINUX, dentro del directorio /var/log, ¿qué archivo registra los accesos con éxito al sistema?. 
a) btmp 	b) boot 	c) dmesg 	d) wtmp 

64) En LINUX, ¿qué comando empleamos para editar la cuota de disco del usuario lolo?. 
a) repquota -u lolo 	b) edquota -p lolo 	c) repquota -p lolo 	d) edquota -u lolo 

En LINUX, dentro del archivo de configuración /etc/printcap, ¿qué especifica el campo rm? 
a) El directorio spool donde se encolan los trabajos. 
b) El archivo donde se registrarán los posibles errores. 
c) El filtro aplicado al archivo antes de enviarlo a la impresora. 
d) El nombre del sistema remoto de impresión. 

67 En UNIX/LINUX, la sentencia ps | grep $$ sirve para: 
a) Ver la Shell por defecto. 		b) Ver la Shell anterior. 
c) Ver la Shell actual. 		d) Ver las Shell aceptadas por el sistema. 

68) En  LINUX,  tenemos  la  definición  de  variable  LC_COLLATE=C.  Si  hacemos  en  línea  de  comando referencia al rango [A-C] que caracteres implica: 
a) AaBbCc 	b) aAbBcC 	c) ABC	d) AbBcC 

69 En LINUX, de las siguientes órdenes ¿cuál de ellas no crea procesos hijos al ejecutarse?. 
a) date	b) cat  		c) pwd 	d) mkdir

En UNIX, después de la ejecución de la llamada al sistema “fork”
El proceso padre finaliza su ejecución en ese instante y comienza la del hijo
El proceso padre sigue su ejecución en paralelo con su hijo
El proceso padre continúa su ejecución hasta finalizar y entonces comienza la del hijo
El proceso hijo se crea, pero no se ejecuta


Para cambiar los permisos de un fichero en UNIX y conseguir que tenga permiso de lectura, ejecución y escritura para el propietario, lectura y escritura para el grupo y lectura para el resto de usuarios, se debe usar: 
a) Chmod 764. 	b) Chmod 654. 	c) Chmod 731. 	d) Chmod 752.
 
45) La intercomunicación de procesos en UNIX se especifica con una dirección de máquina y un número de puerto local, para determinar el destino de los mensajes. Esta técnica de direccionamiento se conoce como: 
a) Pipe. 	b) Socket. 	c) Datagrama. 	d) Dirección IP.


Si ejecutamos en una consola de LINUX el comando uname -r y la salida es 2.4.27 podemos decir que la versión es: 
a) De pago. 	b) Estable	c) Original. 	d) De desarrollo. 
NOTA: 2.4.2.7 es la version del kernel:
2 indica la versión kernel 		4 subversión del kernel si es de desarrollo (impar) o de producción (par)
2 Indica ultima revisión del kernel 	7 Indica bug-fixes y parches de seguridad
