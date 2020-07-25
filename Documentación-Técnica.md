A continuación se explicará a detalle cada uno de los bloques de código utilizados para realiza el Análisis Exploratorio de Datos (Serán presentados en el mismo orden que en el código)
## Esquema de definición de datos 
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

