###Modelados de datos

El modelo de datos representa **entidades** y su relación entre ellas. Una **base de datos** es la implementación de ese modelo.
 
En el diseño de una BBDD tiene tres fases de modelado de acuerdo al nivel de abstracción que presentan:

*	Diseño conceptual para la descripción de estructuras de datos y restricciones de integridad están orientados a representar los elementos que intervienen y sus relaciones. El ejemplo más típico es el **Modelo Entidad-Relación ER**.
*	Diseño lógico. Usualmente están implementados en algún **Gestor de Base de Datos SGBD**. El ejemplo más típico es el Modelo Relacional, que cuenta con la particularidad de contar también con buenas características conceptuales (**Normalización de bases de datos**).
*	Diseño físico. Son estructuras de datos a bajo nivel implementadas dentro de SGBD. 

###Conceptos del modelado de datos 
*	**Entidades** (objetos, tablas). Representa una “cosa” u "objeto" del mundo real
*	**Atributos** (propiedades). Los atributos son las características que definen o identifican a una entidad
*	**Claves** (principales PK y externas FK).  Identificador Son atributos identificativos ya que permiten diferenciar a una instancia de la entidad de otra distinta
*	**Relaciones**. Describe cierta dependencia entre entidades o permite la asociación de las mismas.
*	La **cardinalidad** es la proporción de relaciones entre entidades. 1:1 / 1:N / N:1 / N:N
*	**Integridad referencial**. La integridad referencial mantiene la validez de las FK cuando la PK de la tabla padre cambia. – Cada clave externa coincide con una principal o es nula. 

Existen reglas en cascada (restricción, eliminación o actualización) para mantener la integridad.

###Modelo Entidad/Relación E/R
Abstrae las tablas en forma de objetos y los enlaza para representar la relación que existe entre ellos

![modeloER](static/img/modeloER.png "JModelo Entidad/Relacion")

###Modelo Relacional
Concebido por Edgar Frank Codd en 1970 en base a la lógica de predicados y en la teoría de conjuntos. 
Este modelo considera la base de datos como una colección de **relaciones**. De manera simple, una relación representa una **tabla** que no es más que un conjunto de filas, cada **fila** o tupla o registro es un conjunto de **campos** o atributos y cada campo representa un valor que describe el mundo real. El número de atributos en una tupla se llama **aridad** o grado. Un **dominio** describe un conjunto de posibles valores para cierto atributo. (por ejemplo: enteros, cadenas de texto, fecha...)

Un **esquema** de una relación es la definición de una estructura. Todo esquema constará de: 

*	Nombre de la relación 
*	Nombre de los atributos de la relación y sus dominios. 

Una **base de datos relacional BDR** es un conjunto de una o más tablas estructuradas en registro y campos que se vinculan entre sí por campos en común. A su vez las BDR permiten establecer relaciones entre los datos mediante el uso de campos clave. 
En una BDR todos los datos se almacenan y se accede a ellos por medio de relaciones. Las relaciones que almacenan datos son llamadas relaciones base y su implementación es llamada tabla. A diferencia de las relaciones que no almacenan datos, que son llamadas relaciones derivadas y su implementación es llamada vista o consulta. 

Las **12 reglas de Codd** establecen la reglas que debe seguir las BBDD para seguir el modelo relacional. 

###Sistemas de gestión de bases de datos relacionales
El software usado para gestionar esa colección de datos es el **sistema gestor de base de datos relacional (SGBD)** o en inglés relational database management system (RDBMS).
La mayoría de los RDBMS comerciales modernos se basan en el **modelo ANSI-SPARC**.  American National Standards Institute – Standards Planning and Requirement Committee. 

Propone una arquitectura en tres niveles:

*	Nivel externo  describe una parte de la BD que es relevante para un usuario en particular. Excluye datos irrelevantes, así como los datos que el usuario no está autorizado a acceder. 
*	Nivel conceptual: El nivel conceptual es una forma de describir los datos que se almacenan dentro de la BD y cómo los datos están relacionados entre sí. 
*	Nivel interno El nivel interno implica la forma en que la base de datos se representa físicamente en el sistema informático. En él se describe cómo los datos se almacenan en la BD y en el hardware del equipo.

![ANSI-SPARC](static/img/ansiSpark.png "modelo ANSI-SPARC")

###Algebra Relacional

Para manipular la información utilizamos un lenguaje relacional, actualmente se cuenta con dos lenguajes formales el Álgebra relacional y el Cálculo relacional. 

El álgebra relacional se inspira en la teoría de conjuntos para especificar consultas en una base de datos relacional. Las operaciones entre las relaciones son:

*	union: todas las tuplas que están en alguna de las relaciones de partida
*	interseccion: las tuplas que pertenecen a las dos relaciones de partida 
*	diferencia: tuplas que están en la primera relación y no están en la segunda
*	producto cartesiano: tuplas que resultan de concatenar tuplas de la primera relación con tuplas de la segunda.
*	Selección: tuplas de la relación de partida que cumplen una condición de selección especificada
*	Proyección: a partir de una relación, se obtiene una nueva relación formada por todas las (sub)tuplas de la relación de partida que resultan de eliminar unos atributos especificados.
*	Combinación: todas las tuplas que resultan de con cadena tuplas de la primera relación con tuplas de la segunda, y que cumplen una condición de combinación especificada

###NORMALIZACIÓN DE BASES DE DATOS
Consiste en designar y aplicar una serie de reglas a las relaciones obtenidas tras el paso del modelo entidad-relación al modelo relacional.

**Primera Norma Formal 1NF**
Una tabla está en Primera Forma Normal 1si:
Todos los atributos son atómicos. Un atributo es atómico si los elementos del dominio son simples e indivisibles.
La tabla contiene una clave primaria única.
La clave primaria no contiene atributos nulos.
No debe existir variación en el número de columnas.
Los Campos no clave deben identificarse por la clave (Dependencia Funcional)
Debe Existir una independencia del orden tanto de las filas como de las columnas, es decir, si los datos cambian de orden no deben cambiar sus significados
Esta forma normal elimina los valores repetidos dentro de una Base de Datos.

**Segunda norma Formal 1NF**
Una relación está en 2FN si está en 1FN y si los atributos que no forman parte de ninguna clave dependen únicamente de la clave principal. Si no es así se debe mover el campo a otra tabla.

**Tercera norma formal 3NF**
La tabla se encuentra en 3FN si es 2FN y si no existe ninguna dependencia funcional transitiva entre los atributos que no son clave.


###Diagrama de flujo de datos DFD
Representación gráfica del flujo de datos a través de un sistema de información. Un diagrama de flujo de datos también se puede utilizar para la visualización de procesamiento de datos (diseño estructurado). 
Entidad externa. Un ente ajeno al sistema que proporciona o recibe información del mismo. Algo a tener en cuenta como fuente / destino pero que no se quiere modelar. Puede aparecer varias veces en el mismo diagrama.
Proceso. Una funcionalidad que tiene que llevar a cabo el sistema para transformar o manipular datos. El proceso: 
nunca es el origen ni el final de los datos, 
puede transformar un flujo de datos de entrada en varios de salida
siempre es necesario como intermediario entre una entidad externa y un almacén de datos. 

Almacén de datos. Representa la información en reposo utilizada por el sistema independientemente del sistema de gestión de datos
NO puede crear, transformar o destruir datos.
NO puede estar comunicado con otro almacén o entidad externa. 
Aparecerá por primera vez en aquél nivel en el que dos o más procesos accedan a él

Flujo de datos. Representa el movimiento de los datos y establece la comunicación entre los procesos y los almacenes de datos o las entidades externas. Como norma general están los que comunican procesos con almacenes de datos, que pueden ser: 
De consulta. Utilización de valores de uno o más campos. 
De actualización. Alteración por por creación, eliminación o modificación. 
De diálogo. Representa una consulta y una actualización..

![Flujo de datos](static/img/flujoDFD.png "Flujo de datos")

Los niveles de un DFD son: 

*	Nivel 0: Diagrama de contexto . Las interacciones que realiza un sistema con su entorno (entidades externas), estas pueden ser otros sistemas, sectores internos a la organización, o factores externos a la misma. Se dibuja un sólo proceso que representa al sistema en cuestión y se escribe su nombre en dicha burbuja como un sustantivo común más adjetivos. De él solamente parten los flujos de datos que denotan las interrelaciones entre el sistema y sus agentes externos, no admitiéndose otros procesos ni almacenamientos en el dibujo.
*	Nivel 1: Diagrama de nivel superior . En el diagrama de nivel superior se plasman todos los procesos que describen al proceso principal. En este nivel los procesos no suelen interrelacionarse directamente, sino que entre ellos debe existir algún almacenamiento o entidad externa que los una. Esta regla de construcción sirve como ayuda al analista para contemplar que en un nivel tan elevado de abstracción (DFD Nivel 1) es altamente probable que la información que se maneja requiera ser almacenada en el sistema aunque no esté especificado por un Requisito funcional, siendo en realidad un requisito no-funcional.
*	Nivel 2: Diagrama de detalle o expansión En un diagrama de nivel 3 o mayor, comienzan a explotarse las excepciones a los caminos principales de la información dado que aumenta progresivamente el nivel de detalle. De aquí en adelante se permiten los flujos entre procesos.
El DFD nivel 2 puede considerarse el máximo para ser validado en forma conjunta con el usuario dado que en los niveles posteriores el alto grado de complejidad del diagrama puede resultar de muy difícil lectura para personas ajenas al equipo de sistemas. También se recomienda el diagrama de nivel superior.


 esto es 

###Problemas de la concurrencia de acceso

Una **transacción** es un conjunto de operaciones sobre una BBDD que se efectúan como una única operación, para ello debe seguir el concepto ACID (ISO/IEC 10026-1:1992) Atomicidad Consistencia aIslamiento y Durabilidad. Esto es Llamamos las operaciones se realizan de forma atómica (o se ejecutan todas correctamente o ninguna).

Dos transacciones T1 y T2 son **concurrentes** cuando se ejecutan simultáneamente en una sola CPU, que solo puede ejecutar una por una. Los tipos  de problemas que se pueden generar son:

1.  Actualización perdida. Se pierde el valor que actualizó una de las transacciones concurrentes.
2.  Actualización temporal o Lectura Sucia. Se puede presentar ante un rollback. Si una transacción permite acceso a los valores que ha escrito, a otra transacción, antes de ser confirmada -no aislamiento- entonces los valores que tomó la otra transacción no han sido válidos ya que la transacción original “se arrepintió”
3.  Lectura no repetible. Que no está garantizado que dos lecturas consecutivas de un mismo datos dentro de una transacción devuelvan el mismo resultado si no han sido modificadas dentro de la propia transacción, claro está.
4.  Lectura fantasma. Una lectura de una fila que no existía cuando se inició la transacción. De nuevo provocado por la falta de aislamiento.


Un sistema está en estado de **interbloqueo** cuando una transacción está esperando por algún recurso que tiene bloqueado otra. Suceden más frecuentemente cuanto más elevado es el nivel de aislamiento. Hay dos estrategias:

* Prevención. Usando un protocolo conservador, por el que una transacción no comienza hasta que no obtiene todos los bloqueos que necesita. O bien usando un protocolo de árbol que fija un orden parcial preestablecido de ejecución.
* Recuperación. Dos estrategias para decidir quien tiene que esperar o retroceder si Ti solicita un elemento que tiene bloqueado Tj:
	* Esperar-morir
	* Herir-esperar

Los sistemas de **control de concurrencia** se basan en protocolos o conjuntos de reglas.

* Protocolos basados en bloqueos
Asegurar la secuenciabilidad o el acceso mutuamente excluyente a los datos. Se hace poniendo bloqueos al elemento de datos accedido. Hay dos modos de bloqueo: compartido BC o de lectura y exclusivo BX o de escritura. Cada transacción debe solicitarlos y esperar a que se les conceda. Se permiten varios BC y solo un BX.

	* Protocolo de bloqueo en dos fases básico. Hay una fase de adquisición de bloqueos y no de liberación, y una fase de liberación de bloqueos en la que no se pueden adquirir nuevos.
	* Bloqueo estricto. El más usado, todas las T de un plan mantienen todos los BX hasta confirmar o abortar.
	* Bloqueo riguroso. También los BC.
	* Bloqueo conservador o estático. No empiezan a saco con solo obtener algunos de los bloqueos necesarios, sino que esperan a tenerlos todos para empezar. De esta manera se evita el interbloqueo.

* Protocolos basados en marcas temporales

Basados en predeterminar el orden de ejecución de las transacciones. Una marca temporal es un identificador único que el SGBD asigna a cada T al entrar en el sistema, bien con la hora o con un contador.



###Bibliogafia


http://ocw.uoc.edu/computer-science-technology-and-multimedia/bases-de-datos/bases-de-datos/P06_M2109_02150.pdf