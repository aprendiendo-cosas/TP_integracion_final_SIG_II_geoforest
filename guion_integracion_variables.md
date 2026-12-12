# Técnicas de agregación de variables ambientales basadas en la teoría de la decisión

> + **_Tipo de material_**: <span style="display: inline-block; font-size: 12px; color: white; background-color: #029BF9; border-radius: 5px; padding: 5px; font-weight: bold;"> Teoría</span>  <span style="display: inline-block; font-size: 12px; color: white; background-color: #4caf50; border-radius: 5px; padding: 5px; font-weight: bold;"> Prácticas</span> 
> + **_Versión_**: 2026-2027
> + **_Asignatura_** : SIG II (Máster GEOFOREST). 
> + **_Autor_**: Curro Bonet-García (fjbonet@uco.es)
> + **_Duración_**: 1 hora de impartición aunque en el guión hay material para más tiempo.


![portada](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/portada.jpeg)

[TOC]

## 1. Objetivos

Esta actividad tiene los siguientes objetivos de aprendizaje:

+ Entender que hay otras técnicas diferentes a la estadística correlacional para entender (y modelar) la naturaleza. 
+ Aprender que estas otras técnicas (evaluación multicriterio, integración booleana de variables, etc.) tienen, como todo, ventajas e inconvenientes.
+ Aprender técnicas de integración de datos relacionados con la asistencia a la toma de decisiones. 



## 2. Introducción

### 2.1 Hilo argumental. 
Esta sesión se organiza en torno al siguiente hilo argumental:
+ Enumeración de los factores ecológicos y socioeconómicos que nos permiten responder a la pregunta inicialmente planteada en esta asignatura. Esta fase es clave porque en ella realizamos un proceso de abstracción o de modelización de la realidad: es necesario entender bien el problema de gestión o científico que queremos resolver para identificar adecuadamente las variables involucradas en el mismo. 
+ Identificación del tipo de problema que estamos tratando de resolver y evaluación de la disponibilidad de datos (y de herramientas analíticas) para su abordaje. Algunas preguntas o problemas pueden ser resueltos con técnicas correlacionales (establecer relaciones entre variables dependientes e independientes), mientras que otras requieren una aproximación más mecanicista (simular los procesos socioecológicos implicados). En otras ocasiones no disponemos de tiempo o de datos para hacer nada de lo anterior. En esos casos debemos de recurrir a técnicas en las que el conocimiento experto tiene más importancia. De forma algo más detallada, disponemos de los siguientes grandes grupos de técnicas analíticas:
  + Métodos estadísticos: se trata de encontrar una función matemática que explique correctamente cómo cambia la variable dependiente (regeneración de encina bajo el pinar) en función de las múltiples variables independientes. Esta aproximación es la tradicional.
  + Álgebra de mapas: Se trata de un conjunto de técnicas que permiten combinar mapas procedentes de formatos diversos para resolver un problema de ubicación en el espacio de una actividad dada (en nuestro caso ubicación de las zonas con más regeneración).
  + Métodos basados en procesos: Consisten en simular el funcionamiento íntimo de los procesos elementales implicados en la pregunta en cuestión. 



### 2.2 Una pregunta de gestión, no una hipótesis científica
El problema que guía el trabajo de la asignatura es la restauración de una zona quemada. La pregunta concreta es la siguiente: ¿cómo zonificamos el área afectada por un incendio para promover la regeneración de la vegetación? El objetivo último no es obtener un mapa concreto, sino aprender a elaborar un flujo de trabajo que responda a esa pregunta.

Conviene subrayar que no se trata de una pregunta científica en sentido estricto. No pretendemos crear conocimiento nuevo, sino desarrollar una herramienta que ayude a tomar decisiones sobre la gestión del territorio. Es decir, queremos un mapa que indique qué hacer en cada lugar. Esto es muy distinto a contrastar una hipótesis. Una hipótesis científica sería, por ejemplo, que los pinsapos que crecen sobre cierto tipo de suelo resisten mejor la sequía que los demás. Para comprobarla diseñaríamos un muestreo, tomaríamos datos y aplicaríamos un test estadístico que la confirmaría o la refutaría. En nuestro caso partimos de un problema (una zona quemada sobre la que hay que decidir) y agregamos en un producto, un mapa, toda la información disponible para apoyar esa decisión.

Lo que construimos, por tanto, es un **modelo**. Los modelos son, en el fondo, construcciones nuestras: historias que nos contamos sobre cómo funciona un sistema. Lo importante es que esa historia esté escrita y documentada. Para que una decisión no sea arbitraria hay que tener criterio, y ese criterio debe estar basado en el conocimiento y quedar por escrito. Por eso el resultado final del mapa importa menos que el proceso. Valorar si el mapa tiene sentido exigiría ir al territorio y contrastarlo, algo que aquí no haremos. Lo que sí interesa es la capacidad de formular qué se quiere hacer, identificar las variables importantes para responder a esa pregunta y justificar su uso.

Esa justificación se aplica también a las variables trabajadas en la asignatura: la diversidad, las derivadas de la teledetección y las presentadas en las primeras sesiones. Es legítimo no usar alguna de ellas, siempre que se explique por qué. La explicación no tiene que ser «correcta», pero sí plausible. No se trata de una opinión o de una preferencia personal, sino de un argumento. Por ejemplo, una variable puede descartarse porque hay pocos datos y no es interpolable. O, al contrario, puede incorporarse de otra forma porque se sabe, por conocimiento del territorio, cómo cambia en el espacio.

Un caso ilustrativo es el de la diversidad. Los datos de biodiversidad de GBIF se tomaron, con seguridad, antes del incendio. ¿Qué aporta entonces conocer la diversidad previa a la perturbación para decidir dónde restaurar? Esta es precisamente el tipo de pregunta que el flujo de trabajo debe plantearse y responder de forma explícita.

Para plasmar el razonamiento anterior necesitamos un flujo de trabajo. Un **flujo de trabajo** es un esquema que identifica los pasos que damos para abordar un problema concreto. Puede tener distintos grados de detalle. El esquema de procesamiento en R visto en sesiones anteriores es un flujo de trabajo muy detallado, hasta el punto de ser ejecutable. Lo razonable es empezar por un flujo más general y llegar a ese nivel de detalle al final. De hecho, el flujo de trabajo tendrá varias versiones, y la primera será casi con seguridad incompleta.

La forma más sencilla de empezar es pensar en variables. Las observaciones que surgen al recorrer o analizar la zona quemada deben traducirse en variables. Por ejemplo, en una de las zonas analizadas en la asignatura quedó una isla de vegetación sin quemar, que no tiene sentido restaurar. Sin embargo, esa isla plantea una pregunta útil: ¿dónde funcionará mejor la restauración, lejos o cerca de ella? ¿A qué lugares llegarán más semillas? De ahí se deriva una variable interesante: la **distancia a mancha donadora de semillas**.

Esa variable admite dos lecturas. Puede tener más sentido intervenir en un lugar degradado lejos de una mancha donadora, porque allí no llegarán semillas por sí solas. O puede tenerlo intervenir cerca, porque allí la regeneración tendrá más apoyo. Esta ambigüedad anticipa una distinción que sistematizaremos más adelante, la que existe entre **variable** y **criterio**. La variable no es cuestionable: un lugar está lejos o cerca de la mancha. El criterio, es decir, si preferimos lejos o cerca, sí depende de nuestras decisiones.

Son muchas las variables que pueden surgir de este modo. Una, importante, es la severidad del incendio: ¿dónde tiene más sentido intervenir, donde la severidad fue alta o donde fue baja? ¿Y con qué tipo de intervención? Otra procede de los tratamientos de emergencia. Tras los incendios forestales es frecuente instalar fajinas, barreras que se colocan muy poco después del fuego para evitar que las lluvias posteriores arrastren el suelo. ¿Tiene más sentido plantar uno o dos años después en los lugares con fajinas o en los que no las tienen? La distancia a las fajinas sería, por tanto, otra variable. La distancia a carreteras sería otra más. Ninguna de ellas debe incluirse por obligación. La diversidad, por ejemplo, no es imprescindible: si se excluye con una justificación razonable, la decisión es válida.

El trabajo de la asignatura combina tres tareas. La primera es construir el flujo de trabajo. La segunda es elaborar un mapa de diversidad de Sierra Bermeja (o de la zona elegida). Este mapa no tiene por qué formar parte del flujo; su propósito es practicar la transferencia de lo aprendido a otro ámbito y hacer un análisis mínimo de la calidad de los datos de GBIF. La tercera es segmentar el territorio con todas las variables que se consideren adecuadas. A esta última tarea se dedica el resto del capítulo.

> **Pregunta del aula.** ¿Puede desarrollarse el trabajo completamente en R o hay que integrarlo con QGIS?
>
> **Respuesta.** Puede hacerse con la herramienta que se prefiera: R, Python, QGIS o una combinación de ellas. La asignatura es agnóstica respecto a la herramienta. Una opción habitual es procesar los datos con R y componer el mapa final con QGIS, pero hacerlo todo en R es igualmente válido.



### 2.3 Tres formas de obtener la función que predice la regeneración

Ante la pregunta de cómo zonificar el área quemada, cualquier persona con formación científica identifica de inmediato dos conjuntos de variables. Por un lado, una **variable respuesta**: la regeneración de la vegetación, que es lo que queremos favorecer. Por otro, una serie de **variables ambientales** que condicionan esa regeneración. La siguiente pregunta es cómo obtener la función F que las relaciona. Es decir, la función matemática que indica qué combinación de variables ambientales produce más o menos regeneración. Algunas relaciones son obvias: a más precipitación (siempre que no sea torrencial), más regeneración. Pero hay muchas más, y para abordarlas existen dos grandes familias de modelos, los empíricos y los basados en procesos. Dentro de los primeros cabe distinguir, además, el conocimiento experto.



![tipos](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/tipos_metodos.png)



#### 2.3.1 Modelos empíricos correlacionales

Los **modelos empíricos** se basan en buscar correlaciones entre variables. La mayor parte de la investigación ecológica aplicada se apoya en modelos empíricos de tipo correlacional. ¿Cómo sabemos que las plantas crecen más donde llueve más? Porque alguien lo ha medido, bien en el laboratorio, bien muestreando lugares con distinta precipitación. Hay, por tanto, un proceso de experimentación. El modelo resultante es correlacional y tiene soporte estadístico: podemos saber con qué solidez están unidas las variables estudiadas. Si la variable estudiada es la cantidad de agua en el suelo, su relación con la variable dependiente (el crecimiento) será robusta, porque ambas están muy relacionadas.

Estos modelos se vuelven difíciles de aplicar cuando las variables relevantes, a menudo socioecológicas e históricas, no se conocen o no se han medido. No es que las matemáticas fallen. Lo que ocurre es que, cuando intervienen los humanos, aparecen más casos particulares, más variables discretas y más dependencias entre variables. Un ejemplo sencillo lo ilustra. En el bosque mediterráneo llevamos unos 10.000 años arando, quemando y cortando madera. Esa historia pesa enormemente en lo que ocurre hoy. Pensemos en los pinares de repoblación, una herramienta muy usada en el Mediterráneo durante el siglo XX para restaurar el territorio y frenar la pérdida de suelo. Hoy cubren miles de hectáreas, y una opción de gestión es transformarlos en encinares mediante cortas. ¿Dónde cortar pinos? Un modelo correlacional diría que donde más llueve, porque allí es más probable que, al abrir el pinar, crezcan encinas. Sin embargo, se ha comprobado que es más probable que aparezcan encinas allí donde había encinar hace 70 años.

Este legado complica mucho el modelo. Si no se tiene en cuenta, se pierde una parte importante de la varianza explicada de la variable respuesta: vemos que las plantas crecen más o menos, pero no incluimos la variable que explica ese crecimiento. De nuevo, la estadística no falla. El modelo correlacional funciona bien cuando controla las variables explicativas; si no sabemos cuáles son, trabajamos a ciegas. Por eso se dice que los modelos estadísticos son robustos cuando explican una parte importante de la varianza, es decir, cuando los cambios en la variable dependiente se explican por los cambios en las independientes. Un modelo que explica solo el 10 % de la varianza tiene poca capacidad predictiva, porque la mayor parte de la variación se debe a factores no incluidos en el modelo. El problema es que este tipo de modelos es el que mejor sabemos manejar en el ámbito académico, y por eso tendemos a usar solo ellos.

#### 2.3.2 Conocimiento experto

Existe una derivada de los modelos empíricos: el **conocimiento experto**. Un experto aplica en su cabeza un modelo empírico sin hacer las matemáticas. Una persona que lleva cincuenta años viendo cómo se regenera un bosque tras un incendio sabe dónde crecerá la vegetación, aunque no sepa explicar por qué. Tiene, por así decirlo, un sistema experto en la cabeza. Algo parecido ocurre con el conocimiento de agricultores y ganaderos, que saben cuándo lloverá o nevará por la dirección de las nubes o el color del cielo, o con la persona que anticipa la lluvia porque le duele la cadera. Todos son conocimientos empíricos adquiridos durante décadas de observación, y a menudo transmitidos de generación en generación, sin conocer la mecánica interna del proceso.

El mecanismo subyacente es el mismo que el del modelo estadístico: correlacionar variables. En un caso disponemos de unas matemáticas muy robustas; en el otro, del conocimiento acumulado por una persona. En ninguno de los dos sabemos nada del proceso. Esto no resta importancia a estos modelos: buena parte de lo que sabemos sobre el funcionamiento del mundo se debe a ellos. Pero, como se ha dicho, fallan o son difícilmente generalizables cuando intervienen los humanos. Y en la restauración de zonas quemadas en el Mediterráneo, los factores humanos tienen un peso determinante. Para empezar, los incendios los provocan personas, por razones muy diversas: desde un excursionista perdido que enciende un fuego para ser localizado hasta una colilla arrojada o una venganza.

#### 2.3.3 Modelos basados en procesos

Para abordar ese nivel de complejidad existe otro tipo de modelos, los **modelos basados en procesos**. En ellos tratamos de modelar el proceso íntimo que ocurre en el sistema, es decir, las razones físicas por las que se comporta como lo hace. El sistema se describe de forma mecanicista. No nos preocupan las relaciones entre variables, sino el mecanismo real. Por ejemplo, podemos estimar cuánto llueve en cada lugar no porque las nubes tengan cierto color, sino porque una ecuación matemática simula el proceso físico por el que, a partir de cierta humedad atmosférica, el vapor de agua precipita.

Estos modelos funcionan muy bien en cuestiones abióticas cuya física es sencilla. Los procesos hidrológicos se conocen bien desde el punto de vista físico: básicamente, agua que se evapora o que precipita. Su complejidad está en la resolución numérica de las ecuaciones y en su parametrización y aplicación a territorios muy amplios, lo que exige mucha capacidad de cálculo. Lo mismo ocurre en la ingeniería hidráulica: el flujo de agua por una tubería es un problema importantísimo, pero simple. También existen modelos de bosque con esta estructura, que simulan la fotosíntesis como si fuera un proceso mecánico. Sin embargo, su desarrollo es exigente y todavía tienen dificultades para reproducir la dinámica de bosques muy gestionados. Y cuando intervienen los humanos, este enfoque deja de ser planteable.

#### 2.3.4 Nuestra opción: técnicas de superposición y de agrupación

El panorama queda así. Los modelos empíricos tienen una robustez estadística muy alta, pero fallan cuando intervienen los humanos. Los modelos basados en procesos son muy buenos para sistemas abióticos y mecanicistas, pero no son planteables cuando hay humanos. Y el conocimiento experto reside en quien conoce el territorio porque lleva mucho tiempo en él. ¿Qué hacer cuando no disponemos de ese conocimiento experto ni de los datos necesarios? Podemos recurrir a un conjunto de modelos empíricos que, por su simplicidad, combinan bien ventajas e inconvenientes: maximizan la capacidad de generar un producto razonablemente válido y reducen sus limitaciones.

Distinguiremos dos tipos. Las **técnicas de superposición** combinan las variables mediante operaciones sencillas que proyectan el conocimiento experto. Las **técnicas de agrupación de variables** clasifican el territorio en grupos de lugares con características similares. El resto del capítulo se centra en las primeras.



## 3. Técnicas de superposición y combinación de variables

El siguiente esquema muestra de manera resumida las distintas fases que hemos de cumplir para aplicar estas técnicas que permiten la superposición de variables y que están muy relacionadas con la teoría de la decisión.

![pasos](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/esquema_metodo.png)



Aunque los tres primeros pasos de esta metodología ya han sido trabajados parcialmente en sesiones anteriores, dedicaremos un rato a generar de manera colaborativa un modelo conceptual relacionado con nuestro problema inicial. A continuación, describimos en la siguiente sección la transformación de las variables en criterios.

### 3.1. Construcción de un modelo conceptual
El primer paso consiste en dividir el problema en variables importantes para nuestro territorio. No hace falta ser experto para hacerlo: basta con ser capaz de simplificar la realidad. El término técnico para esta operación es **reducir la dimensionalidad** de la realidad. La realidad es multidimensional, pero podemos abstraernos de ella y definir variables. En una zona quemada, por ejemplo, son variables claras la severidad del incendio, la presencia de manchas donadoras de semillas o la precipitación. En este paso todavía no decimos cómo se combinan ni qué importancia relativa tiene cada una para la regeneración. Solo afirmamos que son importantes.

Cada una de esas variables puede representarse cartográficamente. Buena parte de la asignatura se ha dedicado precisamente a eso, a generar mapas a partir de variables. Podemos tener un mapa de precipitación (que en este caso puede obtenerse por interpolación), un mapa de diversidad, un mapa de manchas donadoras de semillas o un mapa de severidad del incendio como el elaborado en sesiones anteriores. Todos ellos describen cómo se proyectan en el territorio las variables ambientales.

Al identificar las variables, además, establecemos relaciones entre ellas, o al menos las agrupamos. Por ejemplo, el mapa de precipitación y el de temperatura se parecen más entre sí que cualquiera de ellos y el de distancia a manchas de semillas. Esas relaciones responden, en el fondo, a cómo se relacionan las variables en la realidad, y anticipan que afectarán de manera diferente a la decisión final. Así vamos construyendo un **modelo conceptual**: un esquema que define las variables y muestra cómo se relacionan. Este modelo se amplía en los pasos siguientes, con la transformación de las variables en criterios y la integración de esos criterios.




### 3.2 Transformación de variable a criterio

A lo largo de la asignatura hemos trabajado en la generación de mapas que muestran la distribución espacial de algunas variables biofísicas relevantes para nuestro caso de estudio: severidad del incendio, diversidad (índice de Shannon), producción primaria, etc. Estas capas expresan la variable en cuestión usando unidades propias de la variable considerada (ej. árboles/hectárea). Además se pueden usar para multitud de situaciones diferentes. Es decir, un mapa de profundidad del suelo, por ejemplo, se puede usar para nuestro caso de estudio y para cualquier otro en el que el suelo sea relevante.

Pero cuando aplicamos a la variable un cierto criterio decisional debemos de transformar el mapa que representa la distribución espacial de dicha variable. Es decir, si queremos tener un mapa que muestre la distribución espacial de un criterio concreto, es necesario transformar la variable de la que partimos. Por ejemplo, imaginemos que queremos ubicar en el territorio un área recreativa. Y resulta que la densidad del bosque es determinante para esto: las zonas más densas no son adecuadas porque en ellas no caben las mesas del área recreativa. Así, en este caso, **al aumentar la densidad del bosque, se reduce la idoneidad para albergar áreas recreativas**. Sin embargo, en el ejemplo que nos ocupa ocurre lo contrario: **al aumentar la densidad aumenta la idoneidad** porque debemos de reducir la competencia intraespecífica en aquellos lugares en los que ésta es más intensa (más densidad). En el proceso de transformación de la *variable* a *criterio*, aplicamos una función de transformación. Esta función cumple dos objetivos:

+ Estandariza los valores de todos los mapas para usar un rango de 0 a 1 (o a veces de 0 a 255)
+ Transforma los valores de la variable (producción primaria, profundidad del suelo, etc.) a valores de idoneidad cualitativos.

La función de transformación puede tener formas diferentes. En la siguiente figura se muestran algunos ejemplos:

![tipos_funciones](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/estandarizacion.jpg)



En nuestro caso asumiremos que la relación entre cada variable y su criterio es lineal. Así que tendremos dos situaciones representadas por los dos dibujos que hay a continuación: Función de preferencia (de transferencia o transformación) directa e inversa. 



![pertenencia](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/funcion_pertenencia_lineal.png)

En los dibujos anteriores también puedes ver cómo calcular los parámetros de las funciones. Dado que una recta está definida por dos puntos, es fácil despejar los parámetros de la ecuación de la recta (pendiente y ordenada en el origen) a partir de los valores extremos (que toman valores 0 y 1 en el mapa de idoneidad).

Para aplicar la función resultante en cada variable a la capa correspondiente, usamos la calculadora raster. Para ello necesitamos saber los valores máximos y mínimos de cada una de las capas. En la pestaña de propiedades de cada capa de QGIS podemos ver fácilmente los valores máximos y mínimos. Luego, pondremos en la calculadora ráster la ecuación correspondiente. A continuación va un ejemplo:

+ Mínimo: 0.008539155125618
+ Máximo: 6.4734792709351
+ Por tanto, la ecuación sería así:

```python  
  (1/(6.4734792709351-0.008539155125618))*"shannon@1" - (0.008539155125618/(6.4734792709351-0.008539155125618))
```



> **Pregunta del aula.** ¿Tiene esta función algún soporte estadístico?Respuesta.** Ninguno, y no tiene por qué tenerlo. Lo que proyecta es un criterio decisional, no una relación medida. Lo único que importa de verdad es el sentido de la curva: no es lo mismo que a más precipitación haya más aptitud que lo contrario.



### 3.3 Métodos de integración de variables.

#### 3.3.1 Evaluación multicriterio

El análisis multicriterio es una técnica muy sencilla que permite conciliar en un mismo mapa criterios diferentes. Es una forma de espacializar criterios decisionales basados en conocimiento experto. Es decir, gracias a esta técnica podemos obtener mapas que recojan los criterios de un centro decisor concreto con relación a un aspecto determinado.  En nuestro ejemplo tenemos varios criterios y se trata de unificarlos en un único mapa que asigne un valor de aptitud global a cada punto afectado por el incendio. Por ejemplo:
+ Criterio de intensidad del incendio: a más intensidad más aptitud.
+ Criterio de profundidad del suelo: a más profundidad más aptitud.
+ Criterio de distancia a manchas donadoras de semillas: A más distancia menos aptitud.

Para agregar los criterios empezaremos asignando un peso a cada uno de ellos. La suma de los pesos ha de ser 1. El criterio que tenga más peso contribuirá en mayor medida al mapa final. Procedemos en dos pasos:

El proceso de integración se hace fácilmente con la calculadora de mapas de QGIS u operando con las capas raster en el caso de que trabajemos con R o con Python. El resultado final es la suma del producto de cada criterio (capa _apt_) por su peso. Introducimos la siguiente ecuación en la calculadora raster:

```python  
  ("apt_densidad@1"*0.6)+("apt_cti@1"*0.1)+("apt_distancia@1"*0.3)
 
```
La siguiente imagen muestra el método con otro ejemplo diferente:

![pesos](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/pesos_ponderados.png)

Uno de los problemas del análisis multicriterio es que ocurre una compensación de criterios. Si una variable tiene un valor muy alto en un lugar determinado, puede que el resultado final en ese punto sea alto aunque el valor de un criterio importante en ese punto sea bajo. Esto puede hacer que lugares no adecuados sean etiquetados como sí adecuados. Un ejemplo que ilustra esta situación: imaginemos que queremos montar un equipo de baloncesto. Un buen jugador de baloncesto ha de tener las siguientes características:
+ Altura.
+ Fortaleza en los brazos.
+ Tobillos resistentes.

Si le damos distintos pesos a esas variables y con eso "puntuamos" la idoneidad de una lista de personas para entrar en nuestro equipo, puede darse la situación de que una persona tenga alta puntuación final aún teniendo los tobillos débiles. Eso implica tomar una decisión equivocada puesto que estaríamos incluyendo en el equipo a una persona que no rendiría bien. Esta situación denota que hay criterios que no solo tienen más peso que otros, sino que además deben satisfacerse **necesariamente** para tomar una decisión acertada. Y esto nos lleva a la segunda técnica de análisis de la decisión:

#### 3.3.2 Operadores lógicos

En esta segunda técnica no se asignan pesos a los criterios que combinamos sino que se establecen condiciones que deben cumplir los lugares de nuestra zona de estudio para ser idoneos según el objetivo del proceso decisiona en cuestión. Volviendo al ejemplo del jugador de baloncesto ideal, diríamos algo así: debe de tener los tobillos fuertes **y** **o bien** ser fuerte **o bien** ser alto. De alguna forma estamos diciendo que hay una condición **necesaria** para ser buen jugador, pero no suficiente. Necesita tener los tobillos resistentes y luego una de las otras dos condiciones. Esta forma de combinar criterios decisionales recibe el nombre de integración mediante operadores booleanos porque implican el uso de las conjunciones **o** e **y**. 

En el ejemplo que nos ocupa, usaremos operadores lógicos para integrar las tres capas. Consideraremos que un lugar es adecuado para satisfaer nuestros objetivos si cumple un criterio específico y una combinación de los otros dos. Es decir, pondremos como criterio fundamental que los lugares adecuados tengan una **alta severidad**. Si no se cumple este criterio, nunca se podrá obtener un valor alto al final del proceso de integración de las variables. Los otros dos criterios serán optativos entre sí. Es decir, seleccionaremos como lugares adecuados aquellos que **o bien están cerca de una mancha de vegetación natural, o bien tienen suelos potencialmente húmedos**. Es decir, en conjunto aplicaremos los siguientes criterios concatenados: Un lugar es considerado como adecuado si:

+ Tiene una alta densidad de pinos **Y**:
+ Está cerca de una mancha de vegetación natural **O** tiene suelos potencialmente húmedos. 

Para implementar esta operación en un SIG, usamos dos operadores matemáticos muy sencillos:

+ Valor **máximo** entre dos capas: es el equivalente al operador **O**. Si en un píxel hay valores altos de aptitud en una capa y bajos en otra, el resultado será alto, puesto que estamos eligiendo el máximo de ambos. Si la aptitud es alta en los dos casos, también seleccionaremos un valor alto. Es decir, se trata de un operador poco restrictivo.
+ Valor **mínimo** entre dos capas: es el equivalente al operador **Y**. Si en un píxel hay valores altos de aptitud en una capa y bajos en otra, el resultado será bajo, puesto que estamos eligiendo el mínimo de ambos. Solo si la aptitud es alta en los dos casos, seleccionaremos un valor alto. Es decir, se trata de un operador poco restrictivo.

La siguiente figura muestra el funcionamiento de estos operadores:

![booleanos](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/operadores_booleanos.png)

Para aplicar estos operadores a nuestras capas, puedes la calculadora de mapas de QGIS (funciones MIN y MAX). 

Los operadores anteriores son un poco "rígidos" dado que solo seleccionan los valores extremos (mínimo o máximo). Para suavizar el resultado se pueden usar otros operadores como los mostrados en la siguiente figura:

![difusos](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/operadores_difusos.png)



> **Pregunta del aula.** ¿Se podría saber cuál de las dos variables unidas por O es más importante?
>
> **Respuesta.** Sí, pero no con los medios de que disponemos aquí. Precisamente por no poder cuantificar su efecto relativo las tratamos como intercambiables.



#### 3.3.3 Una red de criterios

Los métodos anteriores pueden combinarse en un mismo modelo. Al final, lo que tejemos es una red de conexiones entre variables. Podemos decir, por ejemplo, que nos interesan los lugares donde O llueve mucho O hace poco calor en verano. El resultado de esa combinación es una nueva capa, que podemos llamar aptitud desde el punto de vista del clima. Por otro lado, tenemos la distancia a manchas de semillas. Ambas capas pueden combinarse con pesos, por ejemplo, considerando que la distancia a manchas de semillas pesa tres veces más que la aptitud climática. Así se va tejiendo una red que desemboca en un único mapa con la aptitud total del territorio respecto a todas las variables consideradas.

![ejemplo](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/modelo_conceptual_ejemplo.png)

Ese mapa es cuestionable y carece de soporte estadístico. Sin embargo, plasma muy bien el conocimiento experto de quien lo ha elaborado. Y, sobre todo, es discutible en un sentido constructivo. La discusión ya no gira en torno a si el mapa está equivocado, sino a si tal variable debería entrar en tal punto del modelo o si un peso debería cambiar a la luz de cierto estudio. El modelo es modificable y ajustable según el conocimiento experto y la discusión. Genera, en definitiva, un marco de debate que va más allá de la decisión impuesta por un político o por un experto concreto. A juicio del autor, la toma de decisiones públicas mejoraría notablemente si se apoyara en herramientas de este tipo.

#### 3.3.4 Reclasificación de los resultados obtenidos

Tras aplicar cualquiera de las técnicas anteriores obtendremos un mapa con valores de aptitud que van de 0 a 1. Este mapa puede ser muy útil para comprender mejor el proceso socioecológico en el que estamos trabajando. Pero normalmente cuando se toman decisiones es necesario seleccionar una serie de zonas concretas en las que se va a realizar una actuación determinada. Por eso es útil simplificar el mapa resultante para elegir solo los lugares (=píxeles) que resulten más idoneos para nuestro objetivo. El resto los descartaremos porque no reunen los requisitos que hemos impuesto. Para hacer esta selección aplicaremos una operación muy común en análisis raster: [reclasificación](https://docs.qgis.org/3.4/en/docs/user_manual/processing_algs/qgis/rasteranalysis.html#qgisreclassifybytable). Consiste en reducir la diversidad de valores de un raster asigando nuevos en función de un rango. Por ejemplo, asignaremos el valor de 1 a todos los píxeles que tengan una aptitud igual o mayor de 0.8. Para hacer esto, construimos una tabla de reclasificación.

Para reclasificar una capa rastser en QGIS, buscamos el algoritmo "reclassify by table" en el buscador de procesos de QGIS. Añadimos los siguientes parámetros:
- _raster layer_: _apt\_final.tif_
- _reclassification table_: Abrimos la tabla y añadimos las siguientes filas:


| Desde (Mínimo) | hasta (Máximo)| Valor nuevo|
|----------------:|------------:|---------:|
|0|0.9| 0|
| 0.9 | 1|1|
 - _reclassified raster_ (capa de salida): _apt\_final\_re.tif_



## 4. Ejemplo sencillo

Partimos de una pregunta que no se puede resolver fácilmente con técnicas más "duras" (correlacional o modelización)

> ¿Qué variables podemos utilizar para declarar una zona como espacio protegido?

Responder a esta pregunta desde la lógica correlacional a la que estamos acostumbrados (variable dependiente y variables independientes que se relacionan) es imposible por varios motivos:

+ Hay demasiadas variables en la susceptiblidad de un territorio para ser útil desde el punto de vista de la protección de la naturaleza. No podemos contemplarlas todas.
+ Aunque consiguiéramos fijar algunas variables, no disponemos de la capacidad experimental necesaria para establecer relaciones entre las variables. Tendríamos que plantear un experimento en el que las distintas variables potencialmente explicativas (diversidad, distancia a núcleos urbanos, etc.) se manifestaran de manera similar en dos territorios: uno protegido y otro sin proteger. Esto es imposible.

Así que para decidir qué lugares son más adecuados para albergar un espacio protegido debemos de buscar otros métodos de generar conocimiento. Estas aproximaciones, más difusas y flexibles que las que conocemos, nos permiten abordar problemas como el que nos ocupa. Podemos englobar estas técnicas bajo la denominación de "álgebra de mapas". Estos métodos consisten en "unir" las distintas variables implicadas en un proceso o problema concreto usando justificaciones o razonamientos relacionados con el conocimiento experto. Se trata, por tanto, de "proyectar" en un procedimiento matemático el conocimiento que una o varias personas tienen sobre un problema o proceso concreto. Estas técnicas son muy fáciles de implementar, ya que implican operaciones matemáticas sencillas. Su principal desventaja es que son muy dependientes del conocimiento experto. De modo que si este está sesgado o es incorrecto, también lo serán los resultados obtenidos. Para reducir esta fuente de error se suelen aplicar usando colectivos de personas con distintas "versiones" del conocimiento experto. 

En la sesión anterior se identificaron una serie de variables potencialmente útiles para responder a la pregunta que nos ocupa. Estas variables se identificaron basándose en el criterio experto de los estudiantes y de la profesora Cristina:

+ Diversidad. La diversidad biológica es importante para considerar una zona como potencialmente protegible. Se supone que es esa diversidad la que queremos proteger. [Aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/shannon.tif) puedes descargar el mapa de diversidad de Andalucía. 
+ Distancia a zonas urbanas. La distancia entre la zona protegida y los núcleos urbanos también es importante porque esto puede condicionar los posibles impactos al espacio protegido o el uso que se hace de este. [Aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/dist_zona_urbana.tif) puedes descargar el mapa de distancias de cada punto de Andalucía a la zona urbana más cercana. 
+ Distancia a vías de comunicación. Igualmente, lo bien o mal comunicado que esté un espacio protegido condiciona tanto los impactos potenciales de la actividad humana como su posible uso por parte de la sociedad. [Aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/dist_red_viaria.tif) puedes descargar el mapa de distancias de cada punto de Andalucía a la carretera más cercana. 
+ Efecto del cambio climático. Sabemos que el clima está cambiando. Quizás es importante tener en cuenta esta variable para diseñar nuestra red de espacios protegidos. Usaremos una capa que muestra la estimación de la desviación de temperatura media anual (en décimas de grado) para la década de 2090 a 2100. Esta capa se ha obtenido a partir de la [REDIAM](https://www.juntadeandalucia.es/medioambiente/portal/acceso-rediam) y puedes descargla [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/temp_futuro.tif). 

Ahora debemos de transformar las variables en criterios:

#### 4.1 Mapa de diversidad -> Aptitud con relación a la biodiversidad.
Asumiremos una relación directa entre variable y aptitud. Es decir, a más diversidad mejor para nuestros objetivos (identificar sitios potencialmente protegibles). Sabemos que los valores máximos y mínimos del mapa de diversidad son (podemos verlos fácilmente en las propiedades de la capa, en QGIS)

+ Mínimo: 0.008539155125618
+ Máximo: 6.4734792709351
+ Por tanto, la ecuación sería así:

```python  
  (1/(6.4734792709351-0.072917148470879))*"shannon@1" - (0.072917148470879/(6.4734792709351-0.072917148470879))
```
Para aplicar esta función lineal basta con poner el código anterior en la calculadora raster de QGIS. El resultado debe de llamarse *apt_shannon.tif*. Si no consigues hacerlo, [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_shannon.tif) puedes descargarlo. 

#### 4.2 Distancia a zonas urbanas -> Aptitud con relación a la distancia a zonas urbanas.
Asumiremos una relación directa entre variable y aptitud. Es decir, a más distancia mejor para nuestros objetivos (identificar sitios potencialmente protegibles). Justificamos esta afirmación diciendo que las zonas urbanas generan impactos importantes en los espacios protegidos y por tanto es mejor que estén lejos de ellas. Sabemos que los valores máximos y mínimos del mapa de distancias a zonas urbanas son (podemos verlos fácilmente en las propiedades de la capa, en QGIS)

+ Mínimo: 0
+ Máximo: 22983.689453125
+ Por tanto, la ecuación sería así:

```python  
  (1/(22983.689453125-0))*"dist_zona_urbana@1" - (0/(22983.689453125-0))
```
Para aplicar esta función lineal basta con poner el código anterior en la calculadora raster de QGIS. El resultado debe de llamarse *apt_dist_zona_urbana.tif*. Si no consigues hacerlo, [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_dist_zona_urbana.tif) puedes descargarlo. 

#### 4.3 Distancia a la red viaria -> Aptitud con relación a la distancia a la red viaria.
Asumiremos una relación inversa entre variable y aptitud. Es decir, a más distancia peor para nuestros objetivos (identificar sitios potencialmente protegibles). Justificamos esta afirmación diciendo que los espacios protegidos necesitan gestión y que para ello es importante que estén cerca de carreteras y caminos. Esto es muy cuestionable en realidad, pero lo hacemos así por fines docentes. Sabemos que los valores máximos y mínimos del mapa de distancias a carreteras son (podemos verlos fácilmente en las propiedades de la capa, en QGIS)

+ Mínimo: 0
+ Máximo: 17755.28125
+ Por tanto, la ecuación sería así:

```python  
 (1/(0-17755.28125))*"dist_red_viaria@1" - (17755.28125/(0-17755.28125))
```
Para aplicar esta función lineal basta con poner el código anterior en la calculadora raster de QGIS. El resultado debe de llamarse *apt_dist_red_viaria.tif*. Si no consigues hacerlo, [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_dist_red_viaria.tif) puedes descargarlo. 



#### 4.4 Aumento previsto de temperatura -> Aptitud con relación al impacto del cambio climático

Asumiremos una relación inversa entre variable y aptitud. Es decir, a más aumento de temperatura respecto a la media de la serie histórica, menos aptitud para nuestro objetivo. Justificamos esta decisión porque nos interesa que los espacios protegidos estén en lugares poco afectados por el cambio climático.  Sabemos que los valores máximos y mínimos del mapa de distancias a carreteras son (podemos verlos fácilmente en las propiedades de la capa, en QGIS)

+ Mínimo: 1.6337893009186
+ Máximo: 17755.28125
+ Por tanto, la ecuación sería así:

```python  
 (1/(1.7122367620468-4.7942304611206))*"temp_futuro@1" - (4.7942304611206/(1.7122367620468-4.7942304611206))
```

Para aplicar esta función lineal basta con poner el código anterior en la calculadora raster de QGIS. El resultado debe de llamarse *apt_temp_futuro.tif*. Si no consigues hacerlo, [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_temp_futuro.tif) puedes descargarlo. 

Una vez que tenemos todos los criterios espacializados, podemos aplicar dos métodos para integrar las variables: evaluación multicriterio y operadores booleanos:

#### 4.5 Evaluación multicriterio
El proceso de integración se hace fácilmente con la calculadora de mapas de QGIS u operando con las capas raster en el caso de que trabajemos con R o con Python. El resultado final es la suma del producto de cada criterio (capa _apt_) por su peso. El valor relativo de cada peso nos da una idea del escenario decisional en el que nos encontramos. Por ejemplo, la siguiente combinación de pesos da mucha importancia a la diversidad y al escenario de cambio climático. Llamaremos al resultado de esta operación [*escenario_1.tif*](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/escenario_1.tif)

```python  
("apt_shannon@1" * 0.4)+("apt_temp_futuro@1"*0.4)+ ( "apt_dist_red_viaria@1"*0.1)+("apt_dist_zona_urbana@1"*0.1)
 
```
También podemos crear otro escenario quitando importancia al efecto del cambio climático. Llamaremos [*escenario_2.tif*](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/escenario_2.tif) a este resultado:

```python  
("apt_shannon@1" * 0.5)+("apt_temp_futuro@1"*0.1)+ ( "apt_dist_red_viaria@1"*0.2)+("apt_dist_zona_urbana@1"*0.2)
 
```

Uno de los problemas del análisis multicriterio es que ocurre una compensación de criterios. Si una variable tiene un valor muy alto en un lugar determinado, puede que el resultado final en ese punto sea alto aunque el valor de un criterio importante en ese punto sea bajo. Esto puede hacer que lugares no adecuados sean etiquetados como sí adecuados. Un ejemplo que ilustra esta situación: imaginemos que queremos montar un equipo de baloncesto. Un buen jugador de baloncesto ha de tener las siguientes características:
+ Altura.
+ Fortaleza en los brazos.
+ Tobillos resistentes.

Si le damos distintos pesos a esas variables y con eso "puntuamos" la idoneidad de una lista de personas para entrar en nuestro equipo, puede darse la situación de que una persona tenga alta puntuación final aún teniendo los tobillos débiles. Eso implica tomar una decisión equivocada puesto que estaríamos incluyendo en el equipo a una persona que no rendiría bien. Esta situación denota que hay criterios que no solo tienen más peso que otros, sino que además deben satisfacerse **necesariamente** para tomar una decisión acertada. Y esto nos lleva a la segunda técnica de análisis de la decisión:

#### 4.6 Operadores lógicos (o booleanos)
Para aplicar estos operadores a nuestras capas, usamos la calculadora de mapas de QGIS en tres pasos anidados:

Primero combinamos con el operador **o** la aptitud con relación a la diversidad y la vulnerabilidad al cambio climático:

```py
MAX ( "apt_shannon@1","apt_temp_futuro@1")
```

Al resultado le llamamos [*apt_shannon_o_apt_temp_futuro.tif*](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_shannon_o_apt_temp_futuro.tif)

Luego combinamos con el operador **o** la aptitud con relación a la distancia a núcleos urbanos y a vías de comunicación:

```py
MAX ("apt_dist_red_viaria@1","apt_dist_zona_urbana@1")
```

Al resultado le llamamos [*apt_dist_vias_o_apt_dist_nucleos.tif*](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/apt_dist_vias_o_apt_dist_nucleos.tif)

Por último, combinamos los dos resultados parciales obtenidos anteriormente con el operador **y**:

```py
MIN("apt_dist_vias_o_apt_dist_nucleos@1","apt_shannon_o_apt_temp_futuro@1")
```

Al resultado le llamamos *[escenario_3.tif](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/geoinfo/escenario_3.tif)*



La siguiente figura resume el modelo conceptual de los escenarios descritos. Se muestran los criterios y las formas propuestas para combinarlos. Es posible usar en el mismo modelo pesos y operadores booleanos.



![ejemplo](https://raw.githubusercontent.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/2026_2027/imagenes/modelo_conceptual_ejemplo.png)



## 5. Lecturas complementarias

Además de lo visto anteriormente, os paso la siguiente información que puede resultar de utilidad:

+ [Artículo](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/modelos_ecologicos.pdf) que describe distintos tipos de modelos ecológicos. Incide en alguno de los conceptos descritos en la sesión final de nuestra asignatura. 
+ [Resumen](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/herramientas_apoyo_decisiones.pdf) de mi tesis (año 2003, no os riais de los esquemas, por favor. En esa época no existía R ni siquiera QGIS). En el texto se describen los conceptos generales sobre integración de información ambiental usando técnicas de operadores booleanos. He recortado solo la parte interesante. Eso hace que el texto no sea muy fluido porque faltan secciones.
+ Varios textos sobre análisis multicriterio:
  + [Artículo](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/multicriterio_seleccion_zonas_plantas_electricas.pdf) sobre el uso del análisis multicriterio para localizar plantas de producción fotovoltaica. 
  + [Interesante](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/MCE_review.pdf) revisión del uso de las técnicas multicriterio en cuestiones de conservación de la naturaleza. Muy recomendable este trabajo.
  + [Artículo](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/ecological_corridors_multicriteria.pdf) que describe cómo la conectividad ecológica del paisaje usando evaluación multicriterio.
  + [Informe](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/raw/2026_2027/biblio/Memoria_Apicola_2004.pdf) de la REDIAM que describe cómo se hizo el mapa de aprovechamientos apícolas de Andalucía usando la técnica de la evaluación multicriterio. 
+ [Manual](https://geodacenter.github.io/workbook/9a_spatial1/lab9a.html) interesante sobre el uso de la clasificación espacialmente explícita.







****

[Aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/archive/refs/tags/2026_2027.zip) puedes descargar un archivo .zip que contiene este guión en formato html y todo el material que incluye.

****
Haz click [aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/releases) para ver cómo ha cambiado este guión en los distintos cursos académicos.

---

[Aquí](https://github.com/aprendiendo-cosas/TP_integracion_final_SIG_II_geoforest/blob/2026_2027/notas_imparticion_TP_integracion_final_SIG_II_geoforest.md) puedes ver las notas que tomó el profesor una vez que se impartió la clase.


****
 <p xmlns:cc="http://creativecommons.org/ns#" >El contenido de este repositorio se puede utilizar bajo la siguiente licencia:  <a  href="https://creativecommons.org/licenses/by-nc-sa/4.0/?ref=chooser-v1"  target="_blank" rel="license noopener noreferrer"  style="display:inline-block;">CC BY-NC-SA 4.0<img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/nc.svg?ref=chooser-v1"  alt=""><img  style="height:22px!important;margin-left:3px;vertical-align:text-bottom;"   src="https://mirrors.creativecommons.org/presskit/icons/sa.svg?ref=chooser-v1"  alt=""></a></p> 

<p>Esta licencia no aplica a enlaces a artículos, libros o imágenes no originales. Estos productos tienen su licencia correspondiente.</p>

