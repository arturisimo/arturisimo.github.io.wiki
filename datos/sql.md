#SQL Structured Query Language

###Antecedentes históricos

La historia empieza en 1974 con la definición del **lenguaje SEQUEL**. En 1986 ANSI adoptó SQL como estándar para los lenguajes relacionales y en 1987 se transformó en estándar ISO. Esta versión del estándar tenía el nombre de **SQL/86**. En 1989, ANSI definió el SQL89, basado en el anterior pero con una serie de mejoras (definición de claves primarias, integridad de los datos, etc.).

Ya en SQL-89 se tienen tres partes:

####DML Data Manipulation Language
Permite ejecutar tareas de consulta o modificación de los datos:  SELECT, UPDATE, INSERT, DELETE, MERGE

####DDL Data Definition Language
Se utiliza para generar una tabla, eliminar o modificarla: CREATE, DROP, ALTER, TRUNCATE, RENAME, COMMENT….

####DCL Data Control Language
Administran los derechos y restricciones de los usuarios: GRANT y REVOKE.

####Sentencias para el control de transacciones. 
Llamamos **transacción** a un conjunto de operaciones que se realizan de forma atómica (o se ejecutan todas correctamente o ninguna). Son COMMIT, ROLLBACK, SAVEPOINT

###Bibliogafia

*	[Lenguaje SQL](http://www.w3schools.com/sql/sql_intro.asp)