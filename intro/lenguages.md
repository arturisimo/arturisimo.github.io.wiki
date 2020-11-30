### Lenguajes de programación

Un lenguaje de programación es un conjunto de comandos y construcciones sintácticas que permiten representar un algoritmo en un ordenador. La idea es que sirvan como interfaz entre el lenguaje humano y el lenguaje máquina.

La forma más primitiva (años 40-50) se basaban en introducir directamente en el ordenador los valores binarios correspondientes a los códigos de instrucción, datos, etc., generalmente mediante interruptores y palancas. Después se desarrollo el lenguaje ensamblador que es una representación textual del código máquina, cada instrucción se le asigna un nombre identificativo, y los datos pudieran ser introducidos en decimal/hexadecimal en vez de directamente en binario. 

Un lenguaje de programación de bajo nivel para los computadores, microprocesadores, microcontroladores y otros circuitos integrados programables. Implementa una representación simbólica de los códigos de máquina binarios y otras constantes necesarias para programar una arquitectura dada de CPU y constituye la representación más directa del código máquina específico para cada arquitectura legible por un programador. Esta representación es usualmente definida por el fabricante de hardware, y está basada en los mnemónicos que simbolizan los pasos de procesamiento (las instrucciones), los registros del procesador, las posiciones de memoria y otras características del lenguaje. Un lenguaje ensamblador es por lo tanto específico de cierta arquitectura de computador física (o virtual). Esto está en contraste con la mayoría de los lenguajes de programación de alto nivel, que idealmente son portátiles.

El lenguaje ensamblador refleja directamente la arquitectura y las instrucciones en lenguaje de máquina de la CPU, y pueden ser muy diferentes de una arquitectura de CPU a otra. Cada arquitectura de microprocesador tiene su propio lenguaje de máquina, y en consecuencia su propio lenguaje ensamblador ya que este se encuentra muy ligado a la estructura del hardware para el cual se programa. Los microprocesadores difieren en el tipo y número de operaciones que soportan; también pueden tener diferente cantidad de registros, y distinta representación de los tipos de datos en memoria. Aunque la mayoría de los microprocesadores son capaces de cumplir esencialmente las mismas funciones, la forma en que lo hacen difiere y los respectivos lenguajes ensamblador reflejan tal diferencia.

La mayoría de las CPU tienen más o menos los mismos grupos de instrucciones, aunque no necesariamente tienen todas las instrucciones de cada grupo. Las operaciones que se pueden realizar varían de una CPU a otra. Una CPU particular puede tener instrucciones que no tenga otro y viceversa. Los primeros microprocesadores de 8 bits no tenían operaciones para multiplicar o dividir números, por ejemplo, y había que hacer subrutinas para realizar esas operaciones. Otras CPU puede que no tengan operaciones de punto flotante y habría que hacer o conseguir bibliotecas que realicen esas operaciones.

Las instrucciones de la CPU pueden agruparse, de acuerdo a su funcionalidad, en:

Operaciones con enteros: (de 8, 16, 32 y 64 bits dependiendo de la arquitectura de la CPU, en los sistemas muy viejos también de 12, 18, 24, 36 y 48 bits)

Estas son operaciones realizadas por la Unidad aritmético lógica de la CPU

* Operaciones aritméticas. Como suma, resta, multiplicación, división, módulo, cambio de signo
* Operaciones booleanas. Operaciones lógicas bit a bit como AND, OR, XOR, NOT
* Operaciones de bits. Como desplazamiento o shift lógico y rotaciones u Operadores a nivel de bits (hacia la derecha o hacia la izquierda, a través del bit del acarreo o sin él)
* Comparaciones


Existen principalmente tres tipos: 

* **CISC (Complex Instruction Set Computer)** 
* **RISC (Reduced Instruction Set Computer)**
* **SISC (Simple Instruction Set Computing)**


A finales de los años 50 se desarrollan los primeros lenguajes de alto nivel, con estructuras sintácticas complejas, que permiten  implementar funcionalidades como bucles o condicionales. 

Estos lenguajes hace necesario un procesado posterior para que traduzca este lenguaje al código máquina inteligible por el ordenador. Hay básicamente dos formas de llevar a cabo este proceso:

* Compilación: El programa se transforma en su equivalente en código máquina, y se almacena así para el momento de la ejecución.
* Interpretación: El programa se almacena como código fuente, y en el momento de la ejecución se va traduciendo a código máquina conforme es necesario.


### Paradigmas de programación

**Imperativa**

Expresan un programa como un conjunto secuencial de acciones que actúan sobre los datos y el estado de la máquina. Los primeros lenguajes de alto nivel seguian este paradigma como Fortran o Cobol.
A partir de este paradigma se desarrollan paradigmas más refinados como estructurados y POO.
Estructurados
El paradigma estructurado es un refinamiento del imperativo. Un programa estructurado se compone de los siguientes elementos:
Bloques de sentencias que se ejecutan secuencialmente (procedimientos o funciones).
Estructuras de selección del bloque a ejecutar a partir de una condición (condicionales).
Estructuras de repetición de bloques de código según una condición (bucles).
El paradigma estructurado tiene una serie de ventajas:
Mayor legibilidad del código, lo que facilita la programación y el mantenimiento.
Encapsulamiento de la funcionalidad, lo que facilita las modificaciones futuras y el testeo.

Ejemplos de lenguajes estructurados serían el C o el Pascal.

Orientados a objetos POO

Este paradigma propone plantear los problemas en términos de unas ciertas entidades, llamadas objetos, y sus interacciones. La orientación a objetos se basa en 4 principios:

Abstracción consiste en aislar un objeto de su contexto, 

Encapsulamiento Agrupar todos los elementos pertenecientes a una misma entidad, al mismo nivel de abstracción. Esto permite aumentar la cohesión de los componentes del sistema. 

Modularidad La funcionalidad de una aplicación se divide en módulos. Entendemos por acoplamiento el nivel de dependencia entre los módulos por lo que es deseable un bajo acoplamiento. 

Polimorfismo Herencia Las clases no están aisladas, sino que se relacionan entre sí, formando una jerarquía. Los objetos heredan las propiedades y el comportamiento de todas las clases a las que pertenecen. Cuando un objeto hereda de más de una clase se dice que hay herencia múltiple. 

Lenguajes orientados a objetos como Smalltalk, C++ o Java, Python, Ruby.


**Declarativos**

Los lenguajes declarativos no indican una serie de pasos a seguir, sino que indican el resultado que se desea obtener. Un ejemplos típico de lenguaje declarativo serían las consultas de SQL, en las que se indica el resultado a obtener, dejando al SGBD los detalles sobre cómo recorrer las tablas, qué índices utilizar, etc
Lógica

La programación lógica gira en torno al concepto de predicado, o relación entre elementos. Un ejemplo es Prolog basada en programación lógica con restricciones que posibilita la resolución de ecuaciones lineales además de la demostración de hipótesis.

Funcional

La programación funcional concibe la ejecución de un programa como la evaluación de diferentes funciones matemáticas. Algunas características de estos lenguajes son:
Todo son funciones, que devuelven datos y/o otras funciones

Muy paralelizables si las funciones son puras (reentrantes)

La gestión de memoria está implícita

Recursividad en vez de iteratividad

Fácil probar matemáticamente corrección

Algunos lenguajes funcionales son Lisp y sus dialectos (si bien dispone de muchas extensiones que hacen que no sea puramente funcional), o Haskell. Muchos lenguajes imperativos modernos como Python o Ruby están también claramente influenciados por los lenguajes funcionales, y adoptan algunas de sus construcciones, por lo que se pueden usar de forma más o menos funcional.


### Lenguajes

* [Javascript](https://github.com/arturisimo/opos/blob/master/temario/desarrollo/lenguajes/js.md)
* [Java](https://github.com/arturisimo/opos/blob/master/temario/desarrollo/lenguajes/java.md)
* [C#](https://github.com/arturisimo/opos/blob/master/temario/desarrollo/lenguajes/ms.net.md)
* [C++](https://github.com/arturisimo/opos/blob/master/temario/desarrollo/lenguajes/c.md))
 


### Preguntas

Señale cuál de las siguientes parejas de lenguaje y paradigma de programación en que está basado es la correcta

* a) Haskell – Lógico
* b) Prolog – Funcional
* c) Java – Imperativo
* d) JavaScript – Prototipado

En el diseño orientado a objetos, la ocultación del estado o de los datos miembro de un objeto, de forma que sólo es posible modificar los mismos mediante los métodos definidos para dicho objeto, se conoce como: 

* a) Abstracción. 
* b) Polimorfismo. 
* c) Herencia. 
* d) Encapsulamiento.







