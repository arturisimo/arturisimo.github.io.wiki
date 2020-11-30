#ORACLE Database - principios básicos

Oracle Database es un sistema de **gestión de base de datos objeto-relacional** (u ORDBMS por el acrónimo en inglés de Object-Relational Data Base Management System), desarrollado por Oracle Corporation.


##Arquitectura
Oracle tiene un arquitectura cliente servidor.  El servidor ejecuta el software de oracle y maneja las peticiones SQL y PL/SQL de los cliente.  Los programas cliente  para realizar estas operaciones pueden ser de interfaz gráfica  como SQL Developper o por línea de comando como  SQL*PLUS.

Oracle almacena la información en **tablespaces** (unidades lógicas de almacenamiento) y **tablefiles** (unidades físicas de almacenamiento). Los tablespaces se dividen en **segments** que su vez si subdividen en **extends**. Extents es una colección de blocks contigüos (unidad más pequeña de almacenamiento).

Una **instancia** de Oracle está conformada por varios procesos y espacios de memoria compartida que son necesarios para acceder a la información contenida en la base de datos. La instancia está conformada por procesos del usuario, procesos que se ejecutan en el background de Oracle y los espacios de memoria que comparten estos procesos.

![Arquitectura Oracle](static/img/instanciaOracle.png "Arquitectura Oracle") 

Cada base de datos oracle tiene un tablespace llamado **SYSTEM** que se crea por defecto; además al crear una instancia se crean usuarios admin (DBA) SYS y SYSTEM.

Un schema es un conjunto de estructuras lógicas de datos llamadas **objets**. Cada objeto pertenece a un único esquema con un único nombre y puede ser creado y modificados por el usuario con sentencias SQL. Lo objetos pueden ser: TABLE, VIEW,  SEQUENCE, INDEX, SYNONYM, PROCEDURE, FUNCTION, TRIGGER, CLUSTER, PACKAGE

Al ejecutar una sentencia SQL Oracle intenta reutilizar el código existente ejecutado previamente. La **shared pool** es el área de memoria compartida  donde se almacena todas las sentencias que se van ejecutando. Dentro de la shared pool, cada sentencia SQL es parseada y almacenada (junto con el plan de ejecución y una lista de objetos referenciados)  en lo que se conoce como cursor.

El optimizador de sentencias, que es parte del motor de base de datos Oracle, es quien determina la forma más eficiente para ejecutar una sentencia SQL; la optimización es muy importante para reducir el tiempo de ejecución. La forma en que Oracle resolverá la sentencia constituye el plan de ejecución.


####SQL Structured Query Language
Todas las operaciones se ejecutan llamando a sentencias SQL. De estas sentencias solemos clasificarlas según su funcionalidad:

####DML Data Manipulation Language
Permite ejecutar tareas de consulta o modificación de los datos:  SELECT, UPDATE, INSERT, DELETE, MERGE

####DDL Data Definition Language
Se utiliza para generar una tabla, eliminar o modificarla: CREATE, DROP, ALTER, TRUNCATE, RENAME, COMMENT….

####DCL Data Control Language
Administran los derechos y restricciones de los usuarios: GRANT y REVOKE.

####Sentencias para el control de transacciones. 
Llamamos **transacción** a un conjunto de operaciones que se realizan de forma atómica (o se ejecutan todas correctamente o ninguna). Son COMMIT, ROLLBACK, SAVEPOINT

####Tipos de datos

*	VARCHAR2(tam) Cadena de caracteres de longitud variable. Tamaño máximo es 4000 bytes y el mínimo uno. Es obligatorio especificar precisión.
*	NUMBER(n,d)    Numero de tamaño 'n' (hasta 38) conteniendo 'd' decimales (de –84 a 127)
*	LONG    Cadena de caracteres de longitud variable. Tamaño hasta 2 Giga bytes.
*	DATE    Fecha mostrada con la máscara 'DD-MES-AA”.Depende variables "NLS". Siete bytes numéricos.' Rangos válidos son desde 1 de Enero de 4712 Despues de Cristo a 31 de Diciembre de 4712 Antes de Cristo.
*	CHAR(tam)    Cadena alfanumérica de longitud fija. Tamaño máximo 2000 bytes. Si no se indica precisión el valor mínimo y valor por defecto es 1 byte.
*	BLOB    Un objeto grande binario. Tamaño máximo 4 Gigabytes.


####Tipos de restricciones
**C Not null** Indica si una columna puede ser o no nula en una tabla.
     [{NULL | NOT NULL} [CONSTRAINT <NN_nombre de la restricción>]]
     
**C CHECK** Indica que los valores de una columna o un grupo de columnas de una fila deben cumplir la condición antes de que se pueda insertar o actualizar esa fila.
     [CHECK (<condición>) [CONSTRAINT <CK_nombre de la restricción>]]
     
**U UNIQUE** Indica que todas las filas de una tabla deben tener un valor distinto para esa columna o columnas y no pueden ser PRIMARY KEY. Se permiten NULOS y se puede especificar más de una vez por tabla.
     [UNIQUE (<lista de columnas>)
     [CONSTRAINT <UQ_nombre de la restricción>]]

**P PRIMARY KEY** Indica que esa columna o columnas constituyen la clave primaria de la relación y como tales deben ser NOT NULL.
     [PRIMARY KEY (<PK_lista de columnas>)
     [CONSTRAINT <UQ_nombre de la restricción>]]

** R FOREIGN KEY/ REFERENCES** Indica que esa columna o columnas son una clave ajena de la la columa o columnas que son clave primaria de la tabla que se indica detrás de la claúsula REFERENCES
     [FOREIGN KEY (<lista de columnas>)
     REFERENCES [<usuario>.]<tabla> [(lista de columnas)]
     [CONSTRAINT <FK_nombre de la restricción>]]
     [ON DELETE CASCADE]

Para consultar las restricciones definidas por el usuario se utiliza las tablas del diccionario de datos:
*	USER_CONSTRAINTS
*	USER_CONS_COLUMNS


####Índices
Un índice es una estructura de memoria secundaria que permite el acceso directo a las filas de una tabla mejorando su rendimiento y optimizando su resultado. Las restricciones UNIQUE y PRIMARY KEY llevan implícita la creación del índice. Oracle asigna un nombre automático, pero también se puede definir por el usuario
     CREATE [UNIQUE]
     INDEX  [esquema.]nombre_indice
     ON [esquema.]nombre_tabla “(“columna {,columna});


####Join
Son combinaciones de tablas mediante el producto cartesiano del cual se logran un resultado producto de la combinacion de varias tablas, pero en vez de obtener todas las combinaciones posibles, con el Join se filtra aquellas tuplas que contengan el mismo valor en todas las tablas combinadas. Hay 3 tipos de combinaciones:

*INNER JOIN*: Combinaciones internas
	SELECT ta.c1,ta.c2,t2.ca,...
	FROM ta INNER JOIN tb ON condicion_de_combinacion
	WHERE [CONDICION]

En caso de que los campos que establecen la relación se llamen igual podremos utilizar

	SELECT ta.c1,ta.c2,ta.c1,...
	FROM ta INNER JOIN tb USING (campo)
	WHERE [CONDICION]


*OUTER JOIN*: Combinaciones externas
El resultado de esta operación siempre contiene todos los registros de la tabla de la izquierda (la primera tabla que se menciona en la consulta), aun cuando no exista un registro correspondiente en la tabla de la derecha para uno de la izquierda.

LEFT OUTER JOIN retorna la pareja de todos los valores de la tabla izquierda con los valores de la tabla de la derecha correspondientes, o retorna un valor nulo NULL en caso de no correspondencia.
	SELECT ta.c1,ta.c2,tb.c1,...
	FROM ta LEFT OUTER JOIN tb ON ta.col = tb.col
	WHERE [CONDICION]
o
	SELECT ta.c1,ta.c2,tb.c1,...
	FROM ta, tb
	WHERE ta.col = tb.col(+)


*NATURAL JOIN* Combinaciones naturales
Se comparan todas las columnas que tengan el mismo nombre en ambas tablas. La tabla resultante contiene sólo una columna por cada par de columnas con el mismo nombre


####Tablas particionadas
Una tabla particionada nos ayuda en las consultas con mucho volumen de registros. De esta manera podemos buscar directamente por partición o por índices de las particiones accediendo mucho más rápido que si la tabla no estuviera particionada.

Los tipos de particionado más comunes son:

![Tablas Particionadas](static/img/tablasParticionadas.png "Tablas Particionadas") 


*Lista PARTITION BY LIST*: La clave de particionado es una lista de valores, que determina cada una de las particiones.

	CREATE TABLE sales_list (salesman_id NUMBER(5), salesman_name VARCHAR2(30),
	sales_state VARCHAR2(20), sales_amount NUMBER(10), sales_date DATE)
	PARTITION BY LIST(sales_state)
	(
    	 PARTITION sales_west VALUES('California', 'Hawaii'),
     	PARTITION sales_east VALUES ('New York', 'Virginia', 'Florida'),
     	PARTITION sales_central VALUES('Texas', 'Illinois')
     	PARTITION sales_other VALUES(DEFAULT)
	);

 
*Rango PARTITION BY RANGE*: la clave de particionado viene determinada por un rango de valores, que determina la partición donde se almacenara un valor, por ejemplo una fecha. 

	CREATE TABLE sales
	( prod_id       NUMBER(6)
	, cust_id       NUMBER
	, time_id       DATE
	, channel_id   CHAR(1)
	, promo_id     NUMBER(6)
	, quantity_sold NUMBER(3)
	, amount_sold   NUMBER(10,2)
	)
	PARTITION BY RANGE (time_id)
	( PARTITION sales_q1_2006 VALUES LESS THAN (TO_DATE('01-APR-2006','dd-MON-yyyy'))   TABLESPACE tsa
	, PARTITION sales_q2_2006 VALUES LESS THAN (TO_DATE('01-JUL-2006','dd-MON-yyyy'))   TABLESPACE tsb
	, PARTITION sales_q3_2006 VALUES LESS THAN (TO_DATE('01-OCT-2006','dd-MON-yyyy'))   TABLESPACE tsc
	, PARTITION sales_q4_2006 VALUES LESS THAN (TO_DATE('01-JAN-2007','dd-MON-yyyy'))   TABLESPACE tsd
	);

*Hash PARTITION BY HASH*: la clave de particionado es una función hash, aplicada sobre una columna, que tiene como objetivo realizar una distribución equitativa de los registros sobre las diferentes particiones. Es útil para particionar tablas donde no hay unos criterios de particionado claros, pero en la que se quiere mejor el rendimiento

	CREATE TABLE dept (deptno NUMBER, deptname VARCHAR(32))
     PARTITION BY HASH(deptno) PARTITIONS 16;



####Querys interesantes

*	Todos los objetos:select * from all_objects
*	PL/SQL: select * from user_source
*	Jobs: select * from user_scheduler_jobs
*	Permisos: select * from ALL_CONSTRAINTS / USER_CONS_COLUMNS
*	Modificacion de un registro: select 1,i.* from table as of timestamp to_timestamp ('17/03/2008 18:00:38','dd/mm/yyyy hh24:mi:ss') i

	