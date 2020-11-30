El **World Wide Web Consortium (W3C)** desarrolla Estándares Web o Recomendaciones que tienen por finalidad conseguir que las tecnologías que conforman la Web sean interoperables, eficientes, confiables, accesibles y fáciles de usar, lo que a su vez repercutirá en el desarrollo de aplicaciones cada vez más robustas.

Estas recomendaciones son el fruto de un proceso neutro, transparente y consensuado en el que toman parte los miembros del W3C (más de 400 organizaciones en la actualidad), su equipo de trabajo, expertos y aquellos usuarios de la Web que deseen colaborar.

Algunos de los estándares Web más conocidos y ampliamente utilizados son el lenguaje de etiquetado para hacer páginas Web [HTML (HyperText Markup Language)](./html/intro.md), el lenguaje para crear estructuras de documentos XML (eXtensible Markup Language), y el lenguaje de hojas de estilos **CSS (Cascading Style Sheets)**, que permiten controlar la presentación de los documentos (X)HTML.


###SGML Standard Generalized Markup Language

Es un estándar ISO para la definición y el etiquetado de documentos. El objetivo es representar la información de una forma abstracta, legible por una máquina e independiente del sistema y/o el dispositivo de salida.
SGML no define un lenguaje concreto, sino que es un metalenguaje compuesto de una serie de reglas que permite definir lenguajes específicos para la representación de información.

SGML define dos niveles de información en un documento:

*	Contenido: Conjunto de datos que contiene la información del documento en sí.
*	Etiquetado: Nivel adicional de información que describe el contenido. Esta metainformación define aspectos del documento como niveles jerárquicos, formato, etc. El etiquetado se realiza mediante la inserción de marcas o tags mezcladas con el texto del documento. Estos tags tienen un formato específico que los distingue del contenido en sí.

Así, por ejemplo, un lenguaje como HTML (que está definido según SGML), tendría por una parte el texto de la página web correspondiente, marcado con una serie de tags que identificarían las distintas partes del documento, establecerían formatos de visualización, etc.
Las etiquetas SGML consisten en un nombre descriptivo de la etiqueta, rodeado de caracteres de delimitación. El estándar SGML define diferentes caracteres utilizables como delimitador, si bien es común utilizar los caracteres por defecto del estándar, que son <nombre> para etiquetar bloques de texto (p. ej. <p>texto</p> para definir un párrafo), y &nombre; para indicar entidades especiales (p. ej., &bullet; es un punto negro).

Estructura de un documento SGML

Un documento SGML tiene diferentes partes:
*	Prólogo: Define la estructura del documento.
*	Declaración: Indica que el documento es SGML, y define algunos parámetros generales, como el tipo de codificación de caracteres, qué carácter se usa como delimitador de tags, etc.
Puede omitirse si se están usando los parámetros por defecto definidos por SGML.
*	Definición de tipo de documento (Document Type Definition o DTD): Indica, mediante una serie de reglas con una sintaxis concreta, el lenguaje que usará el documento, es decir, qué etiquetas/entidades se usarán, y cómo se estructurarán. 
Es común que el DTD se incluya en un fichero externo, de modo que exista un DTD estándar, y los diferentes ficheros SGML simplemente hagan referencia a él en lugar de incluirlo íntegramente cada vez.
Instancia: Contenido del documento en sí, etiquetado según las reglas definidas en el DTD.

Un documento SGML tiene dos niveles de validez:
Bien formado: Cuando el documento está escrito según la sintaxis de SGML
Válido: Cuando, además de estar escrito conforme a SGML, se ha comprobado que el documento se ajusta a la descripción de su DTD.

Así, en el DTD se definen las siguientes entidades:
Elementos
Un elemento es la unidad textual básica, en el sentido de que cualquier parte del texto de un documento debe pertenecer, al menos, a un elemento. Cada elemento se identifica mediante un nombre.
Los elementos pueden estar anidados unos dentro de otros, lo que define la estructura del documento, y también pueden tener atributos, que permiten asociar información a elementos concretos.
Atributos
Información asociada a una instancia específica de un elemento. Se indica con la sintaxis:
Entidades
Una entidad es una referencia a parte del documento, a la que se le asigna un nombre. Se utilizan para representar textos que se repiten en el documento, o textos especiales que serían difíciles o engorrosos de escribir a mano.
Entornos de aplicación
Publicaciones en texto. Tex y Latex
El ámbito en el que el uso de SGML es más extensivo es en la edición profesional de textos. Así, los siguientes paquetes software usan SGML como base:
Tex: Tex es un lenguaje de maquetación definido en términos de SGML, y que permite la edición de documentos controlando todos los aspectos del maquetado.
Latex: Es un conjunto de macros de Tex orientadas a más alto nivel, de manera que, en lugar de plantear un etiquetado procedural orientado a la impresión, se utiliza un etiquetado descriptivo que permite maquetar documentos a alto nivel separando la presentación del contenido.
A día de hoy, Latex es el estándar en la literatura científica y de investigación, así como en general para la maquetación de textos extensos, debido, entre otras cosas, a su alta escalabilidad.

###XML eXtensible Markup Language

Es un lenguaje de etiquetado extensible para la creación y edición de documentos procesables de forma automática. Sus objetivos son similares a los de SGML, si bien SGML se presenta como una solución generalista, mientras que XML se orienta específicamente a la representación de información de forma simple y compacta, de forma que permita un procesamiento eficiente por parte de un ordenador. XML es una aplicación concreta de SGML. El nacimiento de XML surgió de la necesidad de simplificar algunos aspectos de SGML .

La estructura de un documento XML es la misma que en SGML, con la salvedad de que, al usar los parámetros por defecto de SGML y no permitir modificarlos, la declaración inicial del documento se simplifica y se limita únicamente a la línea:

	<?xml version="1.0" encoding="iso-8859-15">

Estas restricciones respecto a SGML permiten simplificar considerablemente la verificación y el procesamiento de documentos XML.

Tecnologías asociadas
XML-Namespaces
Los espacios de nombres, que definen nomenclaturas como espacios separados. Así, en un elemento se puede indicar qué espacio de nombres usarán sus subelementos con el atributo especial xmlns. 
El identificador del namespace es una URI (Uniform Resource Locator) que, aunque tenga apariencia de URL, es simplemente un identificador unívoco del namespace, si bien se acostumbra a aprovechar su similitud con una URL para que apunte a una URL donde se describe el namespace.
XML-Schema (XSD)
XML Schema es una alternativa a los DTDs para la especificación de la estructura de un documento XML. A diferencia de los DTDs, XML Schema está basado en XML, y debido a esta integración y a su mayor potencia, es a día de hoy la tecnología estándar para la definición de documentos XML.
XML DOM

XML se establece como una tecnología que se rodea de un conjunto de tecnologías paralelas que la complementan, entre las cuales caben destacar las siguientes:

*	XSL: Familia de lenguajes basados en el estándar XML (XSLT, XSL-FO y XPath) que permite definir una presentación o formato para un documento XML.
	*	XSLT: lenguaje empleado para transformar la información en el formato final más apropiado para el usuario.
	*	XSL-FO: lenguaje que permite describir la forma en que se presentan los componentes de un documento XML.
	*	XPath: Lenguaje que permite identificar de forma inequívoca cualquier elemento o atributo de un documento XML.

*	XLink: lenguaje creado para poder definir de forma estándar hipervínculos en archivos XML.
*	XPointer y XFragments: lenguajes para apuntar a partes de un archivo XML.


###Transformaciones XSL
XSL (EXtensible Markup Language) es una familia de lenguajes de transformación que permiten definir cómo se formateará/convertirá un documento XML. Así, XSL define los siguientes lenguajes:
XSLT: XSL Transformations, define transformaciones sobre un documento XML, para convertirlo en otro documento XML diferente.
XSL-FO (XSL Formating Objects) o simplemente XSL: Define la transformación de un documento XML en otro documento, que puede ser textual, binario, etc.
Xpath: Sublenguaje transversal, que facilita la navegación y referenciación de los elementos de un árbol XML. Se utiliza extensivamente tanto en XSLT como en XSL-FO.

Por tanto, la transformación de un documento XML en otro documento tiene dos fases:
1. Transformar el árbol XML original en otro árbol, usando XSLT
2. Transformar este nuevo árbol en el formato textual/binario deseado, con XSL

###Comunicación entre aplicaciones web: SOAP

SOAP es un protocolo basado en XML que permite el intercambio de información entre aplicaciones web usando HTTP. El uso de SOAP frente a otros tipos de comunicación tiene diferentes ventajas:
Es independiente de las plataformas y lenguajes usados en las diferentes aplicaciones

Define tanto el protocolo en sí como la estructura de los mensajes

Permite la comunicación directa entre aplicaciones sin necesidad de clientes intermediarios

Un mensaje SOAP se compone de los siguientes elementos:
*	Envelope: Contenedor del mensaje
*	Header: Cabecera
*	Body: Contenido del mensaje
*	Fault: Información de estado y error.


http://www.w3schools.com/xml/default.ASP