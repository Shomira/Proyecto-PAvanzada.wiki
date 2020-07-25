A continuación se explicará a detalle cada uno de los bloques de código utilizados para realiza el Análisis Exploratorio de Datos realizado en "DataBriks", y como pre-requisito se necesita haber subido el archivo CSV con los datos (Serán presentados en el mismo orden que en el código)
### Esquema de definición de datos 
Para la construcción de nuestro Data Frame, es necesario crear su estructura, para asegurar la consistencia de los datos que cargaremos con el tipo de dato que esperamos para trabajar, y de esta forma detectar inconsistencias desde el inicio.

Para esto definiremos un valor llamado "myDataSchem", en el cual almacenaremos nuestro esquema; a  este lo definiremos mediante una clase llamada "StructType", que nos permite construir una estructura deseada; a esta le asignaremos como parámetro un objeto de tipo "Array" que contendrá campos "StructField" con el nombre que le asignaremos a cada columna de nuestros dataset (permitiendonos luego acceder a este dato mediante su nombre) y el tipo de dato que éste deberá contener. Para una mejor comprensión, se lo puede comparar con el objeto "Case Class" de Scala

```scala
val myDataSchem = StructType(
  Array(
    StructField("id", DecimalType(26, 0), true),
    StructField("anio", IntegerType, true),
    StructField("mes", IntegerType, true),
    StructField("provincia", IntegerType, true),
    StructField("canton", IntegerType, true),
    StructField("area", StringType, true),
    StructField("genero", StringType, true),
    StructField("edad", IntegerType, true),
    StructField("estado_civil", StringType, true),
    StructField("nivel_de_instruccion", StringType, true),
    StructField("etnia", StringType, true),
    StructField("ingreso_laboral", IntegerType, true),
    StructField("condicion_actividad", StringType, true),
    StructField("sectorizacion", StringType, true),
    StructField("grupo_ocupacion", StringType, true),
    StructField("rama_actividad", StringType, true),
    StructField("factor_expansion", DoubleType, true)
  )
);
```
### Carga de datos 
Empezaremos definiendo un valor ("data") en el que se almacenara el Data Frame con todos los datos. Para esto haremos uso de algunos métodos propios de Spark. Primero usamos el comando "spark.read" que nos permitirá leer el archivo que deseamos cargar; luego estableceremos las configuraciones de lectura mediante el método "option()", en el cual pondremos como parámetro dichas configuraciones, como el delimitador que posee nuestro archivo y la restricción de que posee encabezado (esto para que no cargue la primera fila como elemento de nuestro Frame); por ultimo, usamos el método "csv()", pues es el tipo de archivo que utilizamos, y le mandamos como parámetro la dirección en DataBriks en la que se encuentra.
```scala
val data = spark
    .read
    .schema(myDataSchem)
    .option("delimiter", "\t")
    .option("header","true")
    .csv("/FileStore/tables/Datos_ENEMDU_PEA_v2.csv")
```