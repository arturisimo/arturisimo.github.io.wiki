 
 Son Sistemas informáticos basados en la acumulación a gran escala de datos y de los procedimientos usados para identificar patrones recurrentes dentro de esos datos.
 Las dificultades más habituales vinculadas a la gestión de estas cantidades de datos se centran en la captura, el almacenamiento, búsqueda, compartición, análisis, y visualización. La tendencia a manipular ingentes cantidades de datos se debe a la necesidad en muchos casos de incluir los datos relacionados del análisis en un gran conjunto de datos.

## bases de datos NoSQL

Las bases de datos relacionales no pueden manejar el tamaño, ni la complejidad de los formatos, ni la velocidad de entrega de los datos que requieren algunas de las aplicaciones de hoy en día, por ejemplo, aplicaciones en línea con miles de usuarios concurrentes y millones de consultas al día.

Las dos grandes limitaciones de las BBDD relacionales:

* Por un lado, no pueden atender los requerimientos, como el de requerir un tiempo de respuesta muy bajo, que actualmente presentan algunas aplicaciones. En estos casos, hoy por hoy se están poniendo los datos en memoria (lo que se conoce por in-memory). Este tipo de aplicaciones se verán beneficiadas por las mejoras en almacenamiento que se prevén, comentadas en el apartado anterior.

* Por otro lado, aparece el problema de que determinadas aplicaciones requieren un volumen de datos que ya no pueden ser almacenados y procesados
usando bases de datos tradicionales.

Las BBDD NoSQL (**Not Only SQL**) permiten resolver los problemas de escalabilidad y rendimiento que el big data presenta. No cumplen con el esquema entidad-relación. 

Distinguimos cuatro grandes grupos de bases de datos NoSQL:

* Almacenamiento Clave-Valor (Key-Value): Los datos se almacenan de forma similar a los maps o diccionarios de datos, donde se accede al dato a partir de una clave única. **Cassandra**
* Almacenamiento Documental: en éste caso guardamos datos semiestructurados. Éstos datos pasan a llamarse documentos, y pueden estar formateados en XML, JSON, Binary JSON o el que acepte la misma base de datos. Todos los documentos tienen una clave única con la que puede ser accedido e identificado explícitamente. CouchDB o **MongoDB** son quizá las más conocidas.
   
## Hadoop

Para procesar grandes conjuntos de datos, Google creó **MapReduce**, motor que está actualmente detrás de los procesamientos de datos de Google. 

Pero ha sido el desarrollo **Apache Hadoop** lo que ha propiciado un ecosistema de herramientas open source de procesamiento de grandes volúmenes
La industria venia utilizando **Apache Hadoop** desde 2006 como framework para almacenamientos de datos distribuidos, su procesamiento y análisis de grandes volúmenes de datos. Hadoop se basa en el modelo de programación MapReduce y procesa los datos en disco.

El ecosistema de Hadoop incluye varios componentes:

 * Ingesta de datos: Flume, Sqoop, Kafka
 * Almacenamiento de datos: HDFS, Kudu
 * Procesamiento de datos: Spark, Hadoop MapReduce, Pig
 * Modelado de datos en tabla para SQL: Impala, Hive
 * Exploracion de datos: Hue, Solr

La innovación clave de MapReduce es la capacidad de hacer una consulta, dividiéndola y ejecutándola en paralelo a la vez, a través de muchos servidores sobre un conjunto de datos inmenso.

De este modo se resuelve el problema de los datos cuando son demasiado grandes para que quepan en una sola máquina. Este modelo tiene dos fases:

* Fase Map, en la que los datos de entrada son procesados, uno a uno, y transformados en un conjunto intermedio de datos.

* Fase Reduce, donde estos resultados intermedios se reducen a un conjunto de datos resumidos, que es el resultado final deseado. Hoy por hoy es un pro-
ceso tipo batch, que puede requerir de minutos u horas para completarlo.



## Consulta

**Hive** es un sistema datawarehouse basado en Hadoop que fue desarrollado por Facebook y ahora es un proyecto open source dentro
del ecosistema de Hadoop. El interés principal de Hive es que ofrece la posibi-
lidad de que los usuarios escriban consultas en SQL, que después se convierten
en MapReduce de manera transparente para el programador.

Por otro lado, **Pig Latin / Apache Pig** es un paquete
también en el ecosistema Hadoop desarrollado originalmente por Yahoo, que
ofrece un lenguaje de alto nivel para describir y ejecutar trabajos de MapRedu-
ce. Proporciona
dos interfaces, una interactiva y otra para poder usarla desde Java.


![Apache Stack Data](static/img/apacheData.png "Apache Stack Data")

