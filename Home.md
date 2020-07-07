
# Universidad Técnica Particular de Loja
![](https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/logoUTPL.png?raw=true)
### INGENIERÍA EN CIENCIAS DE LA COMPUTACIÓN
### Programación Avanzada
### Integrantes:
- **Leonardo Aguilar**

- **Shomira Rosales**
### Docente:
- **Ing. Jorge Lopez**
### Ciclo:
* **4**
### Abril / Agosto 2020

***

# BIG DATA
    
  Desde un inicio se sobreentiende que el hombre vio la necesidad de guardar la información que ellos mismos generaban en cualquier ámbito tanto de interacción con otros, como ideas, pensamientos o simple y sencillamente información que consideraban relevante.


  Saltándonos un poco más, obviando acontecimientos redundantes nos damos cuenta que  actualmente vivimos en la época de Big Data son formas de tratamiento de grandes volúmenes de datos, que se encuentra  englobado por una serie de técnicas(principalmente matemáticas basadas en estadísticas ) para el tratado de los mismos, con esto se puede fundamentar que no son datos comunes, por tanto no se puede considerar su gestión mediante herramientas tradicionales como una base de datos.

  Existen herramientas que  tienen la capacidad de indexar los datos(ordenar los datos partiendo de un criterio común y especifico y de esa forma sea más fácil consultarlos, analizarlos, generarlos mediante la sumersión en el mundo del internet  se recopilan posiblemente con una finalidad pero con el tiempo se pueden usar o servir para una infinidad de propósitos. 
Teniendo una sola finalidad en común, extraer información de valor de los datos que se recogen. Para expresar de mejor manera la extracción de los datos partimos desde las denominadas V, que con el tiempo va incrementándolas, a continuación se realiza una breve descripción de estas.
- **Volumen**

Hace referencia a los macrodatos demasiados grandes para una computadora personal
Demasiados formatos
Basado en la Ley de MOORE, datos masivos son muy grandes para un sistema, posiblemente en otro sea la norma 

- **Velocidad**
Datos que al entrar son muy rápidos un claro ejemplo se puede observar en [Contador Web en Tiempo Real](https://www.internetlivestats.com/)
- **Variedad**
Falta de orden, texto no estructurado
Tienen una alta influencia en cuanto a el análisis para la recopilación de datos

***

# Apache Spark

**Es un motor de análisis unificado para el procesamiento de datos a gran escala**, introducido a por la empresa Apache Software Foundation. Esta basado en Hadoop MapReduce tomando en cuenta que se considera la velocidad como clave en el Big Data con Apache Spark permite dividir un trabajo para poder paralelizar los procesos del mismo, es por eso que cuando  se procesa una gran cantidad de datos se lo divide  y una maquina trabaje  cada una de las partes  luego se podrá unir.

Spark está programado  para ofrecer API amigables en Scala, Java, Python y SQL, de esta forma se puede decir que Spark tiene la capacidad de hacer una integración  entre los distintos modelos de procesamiento de datos  y de esta manera crear aplicaciones mucho mas eficientes en todos los ámbitos.

 Cuenta con una filosofía de diseño basado en cuatro características:

* **Velocidad:** De acuerdo a los costos en tecnología que permite el almacenamiento, a Spark no le es difícil ya que es esencial contar con un servidor eficiente. Para complementar esta característica Spark construye sus cálculos de consulta como un Grafico Acíclico Dirigido (DAG) que actúa como planificador y junto con Catalyst construyen un gráfico que puede ejecutarse por lo general descomprime las tareas y las ejecuta de forma paralela
* **Fácil uso:** Permite la abstracción de datos estructurados considerados de nivel superior como por ejemplo DataFrames y Dataset.Fácil uso.- permite la abstracción de datos estructurados considerados de nivel superior como por ejemplo DataFrames y Dataset.
* **Modularidad:** Divide un programa en módulos pequeños que puedan ejecutarse  por separado pero que se combinan entre sí.
* **Extensibilidad:** Es muy flexible al leer archivos de datos.

## Componentes
El framework de Apache Spark cuenta con 5 principales componentes
### Spark Core 
Es la base o conjunto de librerías donde se apoya el resto de módulos. Es el núcleo del framework.
### Spark SQL
Es el módulo para el procesamiento de datos estructurados y semi-estructurados. Con este módulo vamos a poder transformar y realizar operaciones sobre los RDD o los dataframes. Está pensado exclusivamente para el tratamiento de los datos.
### Spark Streaming
Es el que permite la ingesta de datos en tiempo real. Si tenemos una fuente, por ejemplo Kafka o Twitter, con este módulo podemos ingestar los datos de esa fuente y volcarlos a un destino. Entre la ingesta de datos y su volcado posterior, podemos tener una serie de transformaciones.
### Spark MLLib
Es una librería muy completa que contiene numerosos algoritmos de Machine Learning, tanto de clusterización, clasificación, regresión, etc. Nos permite, de una forma amigable, poder utilizar algoritmos de Machine Learning.
### Spark Graph
Permite el procesamiento de grafos (DAG). No permite pintar grafos, sino que permite crear operaciones con grafos, con sus nodos y aristas, e ir realizando operaciones.

***

# Análisis Exploratorio de Datos

Conocido por sus siglas en inglés EDA (Exploratory Data Analisys) es un procedimiento cuyo objetivo es proporcionar una visión mas detallada y precisa de una colección de datos organizados. Desde un punto de vista más técnico, el EDA se caracteriza por el empleo de procedimientos analíticos y descriptivos de carácter gráfico o semi gráfico para mostrar todas las particularidades y caracteres de las variables, exponiendo el comportamiento típico o atípico de estos.

No es fácil ver un conjunto de datos, ya sea hojas de cálculo o simplemente en una columna de números o conjuntos de palabras, que desde una observación un poco más técnica, en algunos casos, cuentan o están formados por patrones. De ahí nace la necesidad de hacer un poco menos pesado este trabajo,  que mediante un análisis de datos que pueden constar de una o más variables (bivariado, Multivariado)en la cual las variables se asocian, se comparan, miden (media, mediana moda, promedio) y relacionan entre las ellas, se obtendrá una perspectiva muy clara del conjunto de datos.

"El EDA proporciona métodos sistemáticos sencillos para organizar y preparar los datos, detectar fallos en el diseño y recogida de los mismos, tratamiento y evaluación de datos ausentes (missing), identificación de casos atípicos (outliers) y comprobación de los supuestos subyacentes en la mayor parte de las técnicas multivariantes (normalidad, linealidad, homocedasticidad)" https://ciberconta.unizar.es/leccion/aed/ead.pdf

Para realizar un correcto EDA tomamos en cuenta 2 etapas:
### Medición y Descripción

Esta se la realiza mediante la estadística descriptiva, obteniendo de nuestros datos valores como media, mediana, máximos, mínimos, frecuencia, desviación estándar, entre otros. Los cuales proveerán nociones que describen el comportamiento de cada variable.

Al ser estadística descriptiva, en esta etapa se limita a sacar las características de los datos existentes, sin realizar ninguna conclusión sobre la población total de la cual fueron tomados.

### Comparación

Esta se la realiza mediante la estadística inferencial, la cual comprende las pruebas de estimación, puntual o por intervalos de confianza, y las pruebas de hipótesis, paramétricas  y las no paramétricas; logrando hacer deducciones, es decir, inferir propiedades, conclusiones y tendencias, a partir de nuestros datos. 

Estas conclusiones obtenidas son validas para la totalidad de la población de interés de la cual fueron extraídos los datos