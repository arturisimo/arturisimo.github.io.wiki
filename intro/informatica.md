### Informática básica.

1.0 Conceptos
Un ordenador es un dispositivo electrónico utilizado para procesar información y obtener resultados. Está compuesto por circuitos electrónicos digitales, los datos circulan por estos circuitos en forma de impulsos eléctricos. Por un circuito pasa o no pasa corriente y esto lo podemos representar con dos dígitos: 0 (apagado) y 1(encendido). A esto lo llamamos sistema binario. La información se codifican según este sistema para que puedan ser tratados por el ordenador. 
Cada uno de estos dos dígitos ( 0 y 1 ) llamados bits (BInary digiT). El byte B  está formado por 8 bits. Es la unidad básica de medida de la información y puede representar 256 caracteres (2^8). Un nibble serían 4bits o 0,5b.
Se suele utilizar como unidad de almacenamiento el 1KB (1024Bytes)
Megabyte MB 10^3KB	Gigabyte GB 10^6KB	Terabyte TB 10^9KB
Petabyte PB 10^12 KB	Exabyte EB 10^15KB	Zettabyte ZB 10^18KB
Yottabyte YB 10^21KB
Para que las palabras se ajusten a  de la computadora, se han creado códigos de caracteres que representan cada letra como una cadena única de bits. El código más común es el ASCII (American Standard Code for Information Interchange) en la que un byte representa un caracter (01000010 equivale a “B”). 
Un sistema de información es un conjunto de elementos orientados al tratamiento y administración de datos e información, organizados y listos para su uso posterior, generados para cubrir una necesidad o un objetivo. 
Un ordenador se compone principalmente del software, que se refiere al conjunto de programas, instrucciones y reglas informáticas, y el hardware que es el conjunto de los componentes físicos de los que está hecho el equipo.
El firmware es un software que establece la lógica de más bajo nivel que controla los circuitos electrónicos de un dispositivo (harware). Un ejemplo  sería la BIOS firmware cuyo propósito es activar una máquina desde su encendido y preparar el entorno para cargar un sistema operativo en la memoria RAM.
El lenguaje ensamblador es un lenguaje de programación de bajo nivel para los ordenadores; constituye la representación más directa del lenguaje máquina (binario) específico para cada arquitectura del ordenador
El kernel es un software que constituye una parte fundamental del sistema operativo es el encargado de gestionar recursos, a través de servicios de llamada al sistema.  También se encarga de decidir qué programa podrá hacer uso de un dispositivo de hardware y durante cuánto tiempo, lo que se conoce como multiplexado. 
Una red de ordenadores consta de un número de ordenadores conectadas entre sí directamente o a través de un ordenador central o servidor
1.1 Arquitectura de ordenadores
 Los componentes fundamentales de las computadoras definida por Von Newman son: 
CPU (Unidad Central de Procesamiento) o procesador
Memoria donde se almacenan datos e instrucciones
Dispositivos de entrada/salida I/O
Bus local del sistema para la conexión de componentes en la CPU. Es un bus muy rápido y conecta la CPU con las tarjetas de la placa base y los controladores de los dispositivos externos.
Los buses locales más conocidos son: VL-bus, PCI (Peripheral Component Interconected) de  Intel. Quick-ring de Apple. NuBus, (IEEE 1196) de 96 hilos está diseñado para arquitecturas de 32 bits y usa en los Apple Macintosh. ...
La unidad central de proceso CPU
La CPU interpreta y ejecuta las instrucciones de un programa informático mediante la realización de las operaciones básicas aritméticas, lógicas y de entrada/salida del sistema. 
Los componentes de una CPU son:
Unidad aritmético lógica (ALU), que realiza operaciones aritméticas y lógicas, 
Unidad de control (CU) que extrae instrucciones de la memoria, las decodifica y las ejecuta, llamando a la ALU cuando sea necesario. 
Memoria principal: donde se almacenan temporalmente tanto los datos como los programas que la CPU está procesando o va a procesar
Las instrucciones son las que determinan el funcionamiento de la CPU, deben estar expresadas en lenguaje máquina. El programador tiene un conjunto de instrucciones ISA (Instruction Set Architecture) como medio para controlar la CPU.
Existen principalmente tres tipos de ISA : CISC (Complex Instruction Set Computer), RISC (Reduced Instruction Set Computer) y SISC (Simple Instruction Set Computing).
Una palabra es el número de bits que se maneja como una unidad la CPU de un ordenador.
La velocidad del procesador  o frecuencia se mide en diferentes unidades según el tipo de computador 
Hz (Ciclos por segundo): Un oscilador de cristal controla la ejecución de instrucciones dentro de la CPU. La velocidad del procesador se mide por su frecuencia de oscilación o por el número de ciclos de reloj por segundo. El tiempo transcurrido para un ciclo de reloj o ciclo-maquina. Por ejemplo una CPU de 50MHz (o 50 millones de ciclos de reloj) necesita 20 nanosegundos para concluir un ciclo. Cuanto más breve es el ciclo de reloj, más veloz es el procesador. 
MIPS (Millones de instrucciones por segundo): Para estaciones de trabajo, minis y           macrocomputadoras. 
FLOPS (floating point operations per second, operaciones de punto flotante por segundo). Se utiliza en supercomputadoras. 

La memoria 
Almacena los datos y los programas que utiliza el procesador. La memoria se organiza de forma jerárquica. Existen diferentes tipos de memoria que se diferencian entre ellas en su capacidad y en la velocidad de acceso. Siendo las memorias más rápidas, las de menos capacidad.










Esto se consigue gracias al principio de localidad de referencias, según el cual, un programa al ejecutarse accede sólo a una pequeña parte de la memoria durante un periodo relativamente largo. Esta parte accedida, se guarda en la memoria más rápida. Se consigue que el sistema tenga una velocidad de acceso cercana al dispositivo más rápido a un precio por bit del dispositivo más barato. 

Registros
Es la memoria interna de la CPU, formada por un conjunto de registros. Es la memoria más rápida del ordenador y la de menor capacidad. Es utilizada para almacenar los datos con los que está operando la CPU y su información de control y estado.
Existen 2 tipos de registros dentro de la CPU:
Registros de propósito general GPR
Son utilizados por los programas para almacenar temporalmente información, ya sean datos o direcciones de memoria. Utilizando estos registros se mejora la velocidad de ejecución del programa, pues se evita acceder a la memoria principal, que más lenta que la CPU.
Muchas arquitecturas de CPU incluyen dos tipos de registros de propósito general, registros para números enteros y registros de más capacidad para números en punto flotante.
Registros de propósito específico 
Son utilizados por la UC para controlar el funcionamiento de la CPU. Son accesibles sólo a los programas en modo privilegiado. Los registros más comunes de este tipo son:
El contador del programa PC. Es el registro interno que almacena la dirección de la  próxima instrucción a leer o de la última instrucción leída, según el diseño de la CPU. De esta manera la UC puede saber cuál es la siguiente instrucción que debe ejecutar. En la mayoría de CPUs, el PC va incrementándose en una unidad de forma automática, salvo que una instrucción de salto cambie el flujo del programa. En este caso, el PC se actualiza con esta nueva dirección. El incremento del PC puede ser de una, 2, o más posiciones, según el tamaño de las instrucciones usadas.
El Registro de Instrucción IR Almacena la instrucción que está ejecutando en ese momento la CPU. 
El Registro de dirección de memoria MAR Contiene la dirección de la posición de memoria a la que quiere acceder la CPU. Su contenido se transmite por el bus de direcciones al efectuar la operación de lectura o escritura.
El Registro intermedio de memoria -MBR-. Es registro que almacena el dato transferido hacia o desde la memoria principal. Funciona de buffer y permite independizar el funcionamiento de la CPU de la memoria principal.
El Registro de estado del procesador -PSW-. Es un conjunto de bits donde cada uno de ellos sirve de 'flag' para indicar el estado de la última operación realizada. Cada arquitectura de procesador tiene sus flags, los habituales son: la Z indica si la última operación ha sido cero, N si ha sido negativa... Estos valores son los evaluados en los saltos condicionales.
El Registro acumulador de la ALU, destino del resultado de última operación de la ALU. En CPU sencillas, como microcontroladores, el acumulador puede utilizarse como operando en las operaciones. En las CPU avanzadas, sólo almacena el resultado de forma temporal, hasta que es trasladado a otro registro.

La memoria cache
Esta memoria se sitúa entre el procesador y la memoria principal. Se utiliza para almacenar una copia parcial del contenido de la memoria principal más utilizado. Cuando la CPU accede a una palabra de memoria, el sistema la busca en la caché. Si no la encuentra trae el bloque, que contiene la palabra, de la memoria principal a la memoria caché. 

La memoria principal o RAM
La RAM (Random Acces Memory, memoria de acceso aleatorio) Contiene los datos y el código de los programas que está utilizando a corto plazo la CPU. Almacena temporalmente instrucciones de programa y datos Es una memoria volatil, ya que la información que contiene no se conserva de manera permanente. Si se interrumpe la energía, dicha información se pierde.  Existe la SRAM Static RAM, DRAM Dinamic RAM

La memoria secundaria o periférica o ROM
ROM (Read Only Memory, memoria sólo de lectura): Es una memoria no volátil, porque el computador puede leer información de ella pero nunca escribir información nueva. Todas las computadoras cuentan con dispositivos de ROM que contienen las instrucciones de arranque y otra información crítica. La información en la ROM se graba permanentemente cuando nace el computador, pero no hay manera de reemplazarla a menos que se reemplace el chip de ROM. 

Memoria PROM (Programmable read only memory, memoria de sólo lectura programable): Es una variación de la ROM, es la ROM en la que usuario puede cargas programas y datos de solo lectura que una vez cargados rara vez o nunca se cambian. La memoria flash es un tipo de PROM que el usuario puede alterar con facilidad. Existen tambien EPROM Erasable PROM y EEPROM Erasable Electrically PROM
RAID
Un RAID Redundant Array of Independent Disks es un sistema de almacenamiento de datos formado por la unión de múltiples unidades de disco entre los que se distribuyen o copian los datos. Dependiendo del modelo que escojamos los beneficios serán mayor capacidad, mayor rendimiento, mayor tolerancia frente a fallos..etc.
Un RAID 0 (también llamado conjunto dividido, volumen dividido, volumen seccionado) distribuye los datos equitativamente entre dos o más discos (usualmente se ocupa el mismo espacio en dos o más discos) sin información de paridad que proporcione redundancia. 
Un RAID 1 crea una copia exacta (o espejo) de un conjunto de datos en dos o más discos. 
Un RAID 2 usa división a nivel de bits con un disco de paridad dedicado y usa un código de Hamming para la corrección de errores

1.2 Generación de procesadores
1981  PC original Microprocesador Intel 8088. 4,77MHz
1993  Pentium II 
2000  Pentium IV


1.3 Componentes de la placa base
La placa base o placa madre forma, junto con sus componentes, el corazón o núcleo del 
ordenador. El tipò más común es la ATX que desplazó a la Baby AT desde la aparición de los pentium, ya que tienen mejor ventilación menos cables, el teclado y el ratón son de clavija mini‐DIN y lleva más conectores (USB y FireWire)
 
Los elementos básicos de la placa base son: 

bios
Es  el  software  almacenado  en  un  chip  de  memoria  EPROM  cuyo contenido  permanece inalterado  al  apagar  el  ordenador.  Es un firmware cuyo propósito es activar una máquina desde su encendido y preparar el entorno para cargar un sistema operativo en la memoria RAM
Cuenta con el apoyo de otro chip llamado CMOS. Éste puede actualizarse mediante software. 
 
Pila
Se  encarga  de  mantener  la alimentación  eléctrica del reloj, los parámetros de los discos 
duros,  así  como  el  resto  de  parámetros  almacenados  en CMOS  y BIOS 
 
BUS interno de la placa base (Front Side BUS) 
Es el “camino” general de comunicaciones, conocido como bus del sistema.   
Algunos tipos de buses son Bus PC, Bus AT o ISA, Bus EISA, Bus PCI, Bus PCMCIA, Bus SCSI. 
 
Chipset
Las CPU modernas (de 4ª generación) son microprocesadores, lo que significa que están empaquetadas en un solo circuito integrado (chip) de silicio (lo cual permite construir máquinas más pequeñas).
La placa base está compuesta por numerosos componentes electrónicos y se ramifica hacia todos los periféricos externos a través de puertos. Esto es, el bus del sistema puede transmitir 32 bits (4 bytes) o 64 (8 bytes) a la vez entre el procesador, la RAM y los periféricos. 
Algunos chips pueden contener varias CPU en un solo chip; estos son denominados procesadores multinúcleo. Un circuito integrado que contiene una CPU también puede contener los dispositivos periféricos, y otros componentes de un sistema informático; a esto se llama un sistema en un chip (SoC). 
Preguntas
Cuatro nibble, como unidad de información en un ordenador, equivalen a:
1) 4 bits 	2) 12 bits	3) 2 bytes	4) 16 bytes
Indica con que capacidad de almacenamiento total disponemos en un ordenador si éste cuenta con dos discos duros, uno con capacidad de 1 GB y otro con capacidad de 1.024Kb
1) 10.241.024.102 bits	2) 1.025 MB		3) 0,5 TB	4) 2.048 MB
33) El “bit de paridad” tiene como principal propósito: 
a) Señalar el final de un número. 		b) Detectar errores.
c) Enviar datos a Internet. 			d) Verificar correos electrónicos entrantes. 

En relación a UTF-8 señale la afirmación correcta
a) Siempre utiliza un solo byte para cada carácter UNICODE
b) Solo puede representar los caracteres del idioma inglés
c) Una cadena de texto en UTF-8 siempre ocupa más que en ASCII
d) Un carácter puede estar represemtado por entre uno y cuatro bytes

Según la arquitectura de Von Neuwman, señale cuál es la unidad del ordenador que se encarga de leer las instrucciones de máquina almacenadas en la memoria principal
1) Unidad artimetico-lógica		2) Unidad de control
3) Unidad de entrada y salida	4) Unidad de arranque
19) Suponga el siguiente caso: un ordenador debe procesar una tarea de 100 millones de instrucciones, dispone de un procesador de 75 Mhz y suponiendo que cada instrucción requiere de un tiempo de instrucción igual al tiempo de ciclo. Siendo así ¿cuánto tiempo tardará en liberarse de la tarea? 
a) 1 y medio segundos.  b) 2 segundos. 	c) 4 segundos. 	d) 3 segundos. 
	 
 20) Cada operación de la UCP se identifica mediante un código que es el nombre o símbolo de dicha instrucción pero, dónde se almacenan dichos códigos 
a) Registro de Instrucción.  		b) Registro de dirección. 
c) Registro acumulador. 		d) Registro de Datos. 

 21) Las instrucciones que forman parte de un programa están almacenadas en la MP para ser ejecutadas ¿qué usa la UC para saber a qué direcciones de memoria debe acceder? 
a) El registro acumulador . 		b) El registro de direcciones . 
c) El registro de instrucción . 	d) El contador de programa.  

22) Diremos que el tiempo que tarda la lectura , decodificación y ejecución de una instrucción simple se llama 
a) Ciclómetro . 		b) Frecuencia interna . 	
c) Ciclo-máquina.  		d) Nanosegundo. 

 23) Un ciclo en un segundo, en relación con el hardware, es un .. 
a) Hercio.  	b) Megahercio. 	c) Kilohercio. 	d) La inversa de un milisegundo. 
	 
 24) El registro que actúa como comunicación entre la ALU y el resto del sistema se llama 
a) Acumulador.  			b) Registro de direcciones. 	
c) Registro de Instrucción. 		d) Banco de registros. 

 25) Las instrucciones que forman el programa están almacenadas en la memoria central del ordenador, para acceder a cada una de ellas el ordenador usa 
a) Registro Acumulador . 		b) Registro de direcciones.  
c) Registro de Instrucción. 		d) Ninguno de los anteriores. 
	 
 26) Dónde radica la instrucción AND en la CPU 
a) En la Unidad de control . 		b) En el elemento de procesamiento.  
c) En la Memoria central. 		d) En los semi-sumadores.

 27) La característica principal de la RAM es que es 
a) Dinámica . 		b) Sincronizada . 		c) De semiconductores . 	d) Volátil.  
	 
 28) La memoria central está construida en base a los tipos de memoria .. 
a) RAM y DDR . 	b) SRAM y EEPROM . 		c) SDRAM y EPROM . 		d) SDRAM-DDR.  

29) Una memoria SRAM 
a) Sólo puede escribirse . 					   b) Sólo puede leerse . 
c) Puede leerse y escribirse con operaciones de refresco   d) Ninguna es cierta.  

30) Una memoria sólo de lectura que sólo puede escribirse una vez y leerse muchas es: 
a) ROM .	b) EPROM . 	c) PROM.  	d) TRON 

34) ¿Dónde residen los programas y sus datos cuando el ordenador los ejecuta? 
a) En los periféricos. 			b) En la memoria secundaria. 
c) En la memoria principal. 	d) En el mapa de memoria. 

35) ¿Dónde localiza la unidad de control la posición de memoria en la que está almacenada la instrucción que corresponde ejecutar? 
a) En el registro de estado. 		b) En el contador de períodos. 
c) En el contador de programa. 	d) En el banco de registros. 

38) ¿Cuántos discos son necesarios como mínimo para construir un sistema RAID 1? 
a) RAID 1 se puede construir sin discos físicos. 		b) 4 discos. 
c) 2 discos. 							d) 1 disco. 
2. Periféricos
Los dispositivos de entrada y salida IO permiten la comunicación entre el usuario y la computadora. Son dispositivos de entrada el teclado, ratón, escaner, micrófonos.... Son dispositivos de salida el monitor, la impresora, los altavoces.
Dispositivos de almacenamiento
Los periféricos de almacenamiento, o de memoria auxiliar, son unos dispositivos en los que se almacenan, temporal o permanente, los datos que va a manejar la CPU durante el proceso en curso, y que no es posible mantener en la memoria principal. 
Se pueden clasificar, según el modo de acceso a los datos, en:
Acceso aleatorio se accede al datos sin necesidad de haber interactuado con otros datos. Los dispotivos más modernos son de este tipo.
Acceso secuencial Tiene que recorrer toda la información hasta que llega al dato requerido. Lo utilizan las cintas mágneticas
Disco duro Hard Disk Drive HDD
Permite almacenar gran cantidad de datos de forma permanentemente .  La  velocidad  de  lectura  y  escritura  es relativamente  elevada. Hoy en día existen discos de cientos y miles de Gigabytes. 
Un  disco  duro  se  compone  internamente de  uno  o  más  platos  de  aluminio recubiertos  de  una  capa  de  material  con propiedades  magnéticas  en  ambas  caras. Estos  platos  están  montados  alrededor  de un  eje  que  gira  siempre  en  el  mismo sentido.  Normalmente,  cada  plato  dispone de  dos  cabezas  de  lectura  y  escritura,  una para cada cara. 
Los  datos  se  graban  en  forma  de  círculos alrededor del anillo central del disco. Cada uno  de  estos  círculos  se  denomina  pista.  Cada  pista  está  dividida  en  un  número  igual  de segmentos llamados sectores de 512 bytes. 
Cuanto  mayor  sea  la densidad  de  grabación  mayor será  la  cantidad  de  datos  que  se  podrán almacenar por unidad de superficie. 
Las características de los discos duros dependen de una serie de factores que son: 
Velocidad de rotación: cuanto mayor sea mayor será la velocidad de transferencia. 
Número de sectores por pista. 
Tiempo  de  búsqueda:  el  más rápido es el llamado  tiempo de acceso pista a  pista.  El tiempo medio de acceso es el tiempo que se utiliza en situar las cabezas del disco en pistas aleatorias. 
Latencia  rotacional:  una  vez  que  la  cabeza  se  posiciona  sobre  la  pista  deseada  debe esperar al sector correcto para llevar a cabo la operación de lectura o escritura. 
Tasa de transferencia interna: la velocidad de rotación de un disco duro a la que puede leer información del plato y transferirla. 
Tiempo medio entre errores: tiempo que tiene que transcurrir para que se produzcan dos errores aleatorios. 
El  puerto  de  comunicaciones  o  controlador  de  disco  es  el  conector  con  el  que  se  une  el periférico con el bus de sistema. 
Los estándares principales de esta interfaz son IDE y SCSI.
Disco sólido Solid-State Drive SSD
Desempeña la misma función que una unidad HDD pero utiliza  chips  de  memoria, lo cual lo hace más confiable y ofrecen mejor rendimiento y rapidez.
Memoria Flash
Es una evolución de EEPROM, memoria no volátil y modificable. Almacena información binaria en forma de celdas. Bajo consumo, durable, rápida, resistente y barata. No necesita alimentación eléctrica
Dispositivo magneto/óptico
Para almacenar datos calientan un punto del material con el láser (haz  de  luz  colimado,  monocromático  y  coherente)  mientras se encuentra bajo la influencia de un campo magnético. 
Dentro del punto del material calentado los dominios magnéticos se orientan y quedan en ese estado cuando el punto se enfría. Durante la lectura la polarización del rayo láser se modula mediante el estado de orientación de estos dominios. 
Una  vez  instalada  la  unidad,  se  maneja  como  si  fuera  un  disco duro más. Existen discos y lectores‐grabadores de 128, 230, 540, 640 MB y 1,3GB.
Cinta mágnetica 
Permite grabar datos en pistas sobre una  banda  de  material  magnético  (como  óxido  de  hierro  o  algún  cromato).  Puede  grabarse cualquier  tipo  de  información  de  forma  digital  o  analógica.  Los  antiguos  sistemas  utilizaban cintas tipo riel abierto (reel‐to‐reel), en cambio los nuevos suelen usar cartuchos tipo casetes. 
Las cintas magnéticas son dispositivos de acceso secuencial, pues si se quiere tener acceso al enésimo (n) bloque de la cinta, se tiene que leer antes los n‐1 bloques precedentes. 
Las  cintas  magnéticas  son  muy  utilizadas  para  realizar  backups  de  datos,  especialmente  en empresas. Algunos formatos de cintas son: DLT, DDS, SLR, AIT, Travan, VXA, etc. 
La  densidad  en  las  cintas  magnéticas  es medida en BPI (bits por pulgada), que pueden ir  desde  los  800  bpi  hasta  los  6250  bpi.  A mayor  densidad  en  la  cinta,  más  datos  se guardan por pulgada. 
Las  cintas  magnéticas  se  dividen  en  bloques lógicos;  un  archivo  debe  abarcar,  como mínimo,  un  bloque  completo  (si  los  datos  del archivo no lleguen a cubrir el bloque completo, el resto del espacio queda desperdiciado). 
CD‐ROM Y DVD 
Un dispositivo CD‐ROM utiliza un disco cubierto de plástico el cuál se lee de forma óptica. La información se graba sobre la superficie del disco en pequeños "surcos" alineados a lo largo de una espiral desde el centro hacia el borde. El dispositivo dirige un rayo láser sobre la espiral para  leer  el  disco.  Cuando  el  láser  choca  contra  un  surco,  se  refleja  de  una  determinada manera; cuando choca contra la superficie lisa lo hace de otra. Esto hace posible codificar bits, y por lo tanto información. 
Disquete Floppy  disk
Un  disquete  o  disco  flexible está formado  por  una  pieza  circular  de  material magnético,  fina  y  flexible encerrada  en  una  cubierta  de  plástico  cuadrada  o rectangular. Esta unidad está quedando obsoleta. 
Conectividad
Los periféricos se conectan al ordenador mediante puertos, que están terminados en conectores o clavijas, permiten la entrada y salida de datos de la computadora.

Los periféricos se conectan también a la CPU a través de grupos de hilos que se conoce como bus del sistema. También suele conectar algunas ampliaciones de memoria. A diferencia del puerto, el bus es capaz de realizar la comunicación entre varios elementos utilizando el mismo conjunto de pistas o cables. 
Los buses y los puertos se pueden clasificar en  série o en paralelo según su habilidad para transferir la información bit a bit o en grupos de bits.
Los procesadores suelen tener unas ranuras de expansión (6 normalmente) sobre la placa base que están conectadas al bus del sistema y que permiten conectar una serie de dispositivos a este bus a través de tarjetas de circuito integrado y que permiten conectar varios dispositivos a la CPU, como por ejemplo tarjetas digitalizadoras de imágenes, aceleradores gráficos con FPGAs, etc. 
Todos los buses poseen una especificaciones normalizadas, como son: 
Protocolos de transmisión de datos, 
 Velocidades y temporización de las transferencias, 
-Anchuras de los sub-buses, 
Sistema físico de conexión (conectores estandarizados).


Los Buses normalizados más conocidos son: 
S-100 Bus (IEEE 696). Puede considerarse como el primer bus normalizado para microcomputadores. Introducido por Atari disponia de unos 100 hilos. 
CAMAC (IEEE 583). Computer Automated Measurement and Control Se introdujo para interconectar instrumentos de medida nucleares en 1969. 
GPIB (IEEE 488) General Purpose Interface Bus de Hewlett Packard (1965 a 1975) usa 24 hilos, 8 de los cuales son para datos y el resto para señales de control. 
Multibus (IEEE 796). Bus de 16 bit de datos de Intel, y Multibus-II (IEEE 1296) para transferir datos de 32 bits. 
ISA Bus (Bus de la Industrial Standard Architecture), es el bus introducido con el IBM-PC. Tiene 64 hilos de los cuales 8 son para datos. 
ISA AT Bus. Fue introducido con los IBM-AT (80286). Ideado para arquitecturas de 16 bits, posee subdirecciones de 24 bits (direcciona hasta 16 Mbytes) 
MCA (Micro-Channel Architecture) fue introducido por IBM en 1987 en sus equipos PS/2. Es un bus para arquitecturas de 32 bits y es 10 veces más rápido que el ISA AT, llegando a transferir hasta 20 Mbits/seg. 
EISA (Extendet Industry Standard Architecture). Es un bus ideado por 9 fabricantes de ordenadores, para arquitecturas de 32 bits. Posee velocidad de transferencia de 33Mbits/seg. Este bus puede solo ser controlado por microprocesadores 80386, 80486 o superiores,
SCSI (Small computer System Interface) es un estándar universal para conexiones paralelas a periféricos. Suele utilizarse para unidades de discos magnéticos y ópticos. Admite hasta 7 dispositivos y fue ideado para entornos UNIX y Macintosh. Permite velocidades de transferencia de 5 Mbits/seg hasta 400 Mbits/seg. En la actualidad se está desarrollando el SCII-3, de 32 bits, que podrá admitir hasta 32 periféricos conectados a gran distancia por fibra óptica (comunicación serie). 
Futurebus+ (IEEE 896.1 e IEEE 896.2). Es una normalización proyectada para equipos de muy altas prestaciones, que puede considerarse como una evolución de las normas Multibus II y 
VME. Diseñado para arquitectura de 64 bits. Permite la construcción de sistemas multiprocesador (de hasta 32 procesadores) compartiendo memoria. 
USB Universal Serial Bus, es un estándar de 1995 que incluye la transmisión de energía eléctrica al dispositivo conectado. El USB puede conectar los periféricos, permite plug & play y conexión en caliente
USB 1.0 Soporta una velocidad de transmisión de 1,5 Mbps (188KB/s).
USB 1.1 velocidad de 12 Mbps (1,5MB/s)
USB 2.0 posee una tasa de transferencia de hasta 480Mbps (60MB/s) cuatro líneas, un par para datos, y otro par de alimentación.
USB 3.0 4,8Gbps (600MB/s)
USB 3.1 10Gbps
Los puertos DIN utilizan un tipo de conector estandarizado por el DIN. existen varios estándares (por ejemplo, conector DIN 41524). Se emplean para las señales analógicas de audio. Algunos de estos conectores fueron usados posteriormente en la transmisión analógica de vídeo y en interfaces digitales, por ejemplo el puerto PS/2 de las computadoras IBM Personal System/2 se empleada para conectar teclados y ratones.

Firewire (IEEE 1394) es un tipo de conexión de datos en serie a gran velocidad, existen  versiones de 4, 6, 9 y 12 pines. Alcanza una velocidad de 400 Mbps, garantiza una distribución de los datos en perfecta sincronía, plug & play y permite conexión en caliente.
HDMI (High-Definition Multimedia Interface) que transmite audio y vídeo. Sustituye al estándar  SCSI (Standard Computer Small Inteface)  conector de periféricos al ordenador mediante la tareta SCSI (generalmente mediante un conector PCI).  
Thunderbolt Antes conocido por Light Peak, desarrollado por Intel. Conector de tecnología óptica, permite  hasta 10 Gbps, Permite la conexión simultánea a múltiples dispositivos , transferencia bidireccional , Sustitución en caliente 

Unidades de Entrada
- Teclado, Ratón,  Dispositivos de captura directa de datos: 
o Lectora de banda magnética. 
o Detectores ópticos: de marcas, barras impresas, escáneres, caracteres impresos, cámaras digitales, ... 
o Detectores de caracteres impresos (OCR). 
- Unidades de reconocimiento de voz. 
- Lápiz óptico. 
- Pantallas con tecnología touch. 
- Palanca manual de control (“joy-stick”). 
- Digitalizador o tableta gráfica. 
Los escáneres ópticos utilizan un haz luminoso para detectar los patrones de luz y oscuridad (o los colores) de la superficie del papel, transformando las imágenes a formato digital.  El scanner nace en 1984 cuando Microtek crea el MS-200, el primer scanner blanco y negro con una resolución de 200dpi. Luego en 1989 aparece el primer scanner a color. 
La tecnología OCR Optical Character Recognition permite digitalizar textos
El elemento principal de un scaner es el cabezal de reconocimiento óptico, que realiza un muestreo del objeto en sí, reconociendo un determinado número de puntos por pulgada y a cada uno de estos puntos le asigna un valor en función del número de bits del proceso: 1 bit sería 1 color (negro o blanco), 2 bits serían 4 colores, 8 bits serían 256 colores y así sucesivamente hasta llegar a los 32 bits (color verdadero). 
Los elementos CCD están colocados en una sola fila de forma que a cada elemento le corresponde un píxel de cada una de las filas de puntos que forman la imagen
El documento se ilumina línea a línea por una fuente de luz fluorescente o incandescente. La luz reflejada incide a través de una lente sobre un fotosensor denominado CCD (charge coupled device). 
La resolución, que viene dada por el CCD, es el número de puntos que puede leer un scaner para cada pulgada lineal del documento, se mide en puntos por pulgada (ppp o dpi) Así 300x600 ppp en cada línea horizontal de una pulgada de largo (2,54 cm) puede captar 300 puntos individuales, mientras que en vertical llega hasta los 600 puntos.
Unidades de salida. 

- Monitores de visualización: tubo de e - y TFT. 
- Impresoras. 
- Sintetizador de voz. 
- Visualizadores (“displays”). 
- Registrador gráfico (“plotter”).
Preguntas
36) ¿Qué componente de un escáner determina la resolución óptica? 
a) CCD (Charged-Couple Device). 		b) DAC (Digital-Analog Converter). 
c) OCR (Optical Character Recognition). 	d) CAC (Charged-Analog Converter). 

37) Indique cuál de las siguientes es la afirmación correcta: 
a) USB 1.1 transfiere señales y energía a los periféricos utilizando un cable de 4 hilos, apantallado para transmisiones a 12 Mbps y no apantallado para transmisiones a 1.5 Mbps. 
b) USB 1.1 transfiere señales y energía a los periféricos utilizando un cable de 5 hilos, apantallado para transmisiones a 12 Mbps y no apantallado para transmisiones a 1.5 Mbps. 
c) USB 1.1 transfiere señales y energía a los periféricos utilizando un cable de 4 hilos, apantallado para transmisiones a 1.2 Mbps y no apantallado para transmisiones a 15 Mbps. 
d) USB 1.1 transfiere señales y energía a los periféricos utilizando un cabe de 5 hilos, apantallado para transmisiones a 1.2 Mbps y no apantallado para transmisiones a 15 Mbps. 

En los discos magnéticos, señale cómo se denomina al tiempo que pasa desde que la cabeza de lectura/escritura se posiciona sobre la pista correcta hasta que pasa el bloque deseado debajo: 
a) Tiempo de búsqueda. 		 b) Tiempo de latencia. 
c) Tiempo de transferencia. 	 	d) Tiempo de posicionamiento.
En el ámbito de los conectores y cables USB, la extensión de USB 2.0 que posibilita a un dispositivo móvil a actuar como un host para otros dispositivos, se conoce coo;
a) USB ONT(On-New-Transmission)		b) USB OTG(On-The-Go)
b) USB OTG(Out-The-Ground)		c) USB Bluetooh

25. ¿Qué protocolo se utiliza para conectar teclados, ratones y otros dispositivos inalámbricos a un PC? 
a) 802.3. 	b) Wi-Max. 		c) 802.11. 		d) Bluetooth.

29. En la estructura física de un disco duro, señale qué se entiende por sector: 
a) Conjunto de varias pistas. 	b) Cada una de las divisiones de una pista. 
c) Cada uno de los círculos concéntricos del disco. 	d) Cada una de las caras del disco.

Señale la distribución de teclados que se utiliza principalmente en países germanohablantes
a) AZERTY	b) QWERTZ	a) HCESAR	a) QWERPY
Señale cuál es la técnica de Entrada / Salida que requiere una mayor intervención de la Unidad Central de Proceso: 
a) Interrupciones. 				b) Acceso Directo a Memoria por robo de ciclos. 
c) Acceso Directo a Memoria por ráfagas. 	d) Programada.

Los dispositivos de almacenamiento SSD  Solid-State Drive
a) Tienen mejor rendimiento (mayor ancho de banda y menor latencia) que los HDD
b) Son más caros que los HDD
c) Está basado en memorias no volátiles
d) Todas las anteriores son correctas

En la guerra de formatos sucesores del DVD se ha impuesto el Blue-Ray ¿Cuál es su capacidad de almacenamiento?
a) 40Gb para discos de una capa y 85Gb para discos de dos capas
b) 20Gb para discos de una capa y 100Gb para discos de dos capas
c) 25Gb para discos de una capa y 50Gb para discos de dos capas
d) 30Gb para discos de una capa y 60Gb para discos de dos capas