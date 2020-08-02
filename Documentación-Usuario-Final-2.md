<h1 align="center"> ANALISIS DE UNA DATA CON OUTLIERS</h1>
<h3>OUTLIERS INGRESO LABORAL </h3>
<p align="justify">
Se ha buscado los outliers de la data que se ha estado  usando para el análisis(un DataFrame que contiene datos de las 4 etnias con que más población que ha participado en la encuesta; <b>Mestizo, Indígena, Montubio, Blanco</b>) y se ha creado uno nuevo solo con los outliers.
<br/>
Es importante tener en cuenta el análisis previo que se ha realizado, se lo puede encontrar en <a href=" https://github.com/Shomira/Proyecto-PAvanzada/wiki/Documentaci%C3%B3n-para-usuario-final">Documentación Usuario Final 1</a>
<br/>
</p>
<h2>INGRESOS LABORALES MÍNIMOS DE LOS OUTLIERS DE CADA ETNIA</h2>
<p>
La gráfica se muestra  el ingreso laboral mínimo de la data con outliers, 
Se puede observar que el ingreso laboral mas bajo es de <b>1000</b> en le etnia <b>Indígena</b> y la etnia que tiene el ingreso laboral mínimo más alto es la etnia <b>Blanco</b> con <b>5000</b>.
<p align = "center">
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/23_OutliersIngreoLaboralMinimo.PNG" align="center">  
</p>
</p>
<br clear="center"> 
<h2>DISTRIBUCIÓN SEGÚN EL GRUPO OCUPACIÓN DE CADA ETNIA (OUTLIERS INGRESO LABORAL)</h2>
<p>
Dentro de este DataFrame, se puede ver que el grupo de ocupación <b>Profesionales científicos e intelectuales</b> prima en las etnias <b>Mestizo, indígena, Montubio</b> seguido está  el grupo de ocupación  <b>Personal directivo/administrativo publico y empresas</b>, seguido está  el grupo de ocupación de <b>Trabajadores de los servicios y comerciantes</b>, sin embargo en la etnia <b>Blanco</b> el grupo de ocupación que sobresale es  <b>Personal directivo/administrativo público y empresas</b>.
<br/>
Al ver el grupo de ocupación de <b>Trabajadores de los servicios y comerciantes</b>, es mas elevado con respecto a <b>Trabajadores calificados agropecuarios y pesqueros</b> deduciendo que hay más  trabajadores que pertenecen al grupo de ocupación <b>Comerciantes</b> y que ganan bien respecto a los que producen <b>(Trabajadores calificados agropecuarios y pesqueros)</b>.
<p align = "center">
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/25_GrupoOcupacionOutliersIngresoLaboral.PNG" align="center">  
</p>
</p>
<p align = "center">
<h2>DISTRIBUCIÓN SEGÚN EL NIVEL DE INSTRUCCIÓN DE CADA ETNIA (OUTLIERS INGRESO LABORAL)</h2>
<p>
En el <b>DataFrame</b> usado inicialmente, el nivel de instrucción que prima es el de <b>Secundaria y Primaria</b>. Ya en este segundo análisis,  la data con outliers dentro del campo de nivel de instrucción no  fue necesario que tuvieran un nivel superior de <b>post -grado</b> para ganar el mayor sueldo ya  que el nivel de instrucción que  sobresale es el <b>Superior Universitario</b>, en relación a esta población, la mitad tiene el nivel  <b>Post-grado</b>.
<br/>
Es por eso que se afirma que: dado que post – Grado es el nivel de instrucción mas alto en la encuesta, se sobreentiende que no fue necesario que tengan un nivel de instrucción alto para ganar un mayor sueldo.
<p align = "center">
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/NivelInstruccionOutliers.PNG" align="center">  
</p>
</p>

<h2>DISTRIBUCIÓN CADA ETNIA  SEGÚN LA PROVINCIA DE (OUTLIERS INGRESO LABORAL)</h2>
<p align = "justify">
Se procedió hacer el análisis de las personas que tienen los sueldos más elevados, ¿En qué provincia del país se encuentran ?.  
Se encuentran en la provincia de <b>PICHINCHA</b> que es es la que resalta en relación con las otras provincias, seguido esta <b>TUNGURAHUA, GUAYAS Y AZUAY</b> .
<br/>
La gráfica destaca la mayor densidad de personas con relación a indígenas y blancos, en las provincias de Guayas, Los Ríos, Manabí y Pichincha.
</p>
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/ProvinciasOutliers.PNG" align="left">  

<br clear="left">
<p align = "justify">
La provincia del Guayas se ubica en tercer lugar, a pesar que  es la provincia que tiene el puerto marítimo mas importante del país ya que se realizan las exportaciones e importaciones de productos a diversas partes del mundo. <a href=" https://bit.ly/2Xih48W
">Provincia del Guayas (Ecuador)</a>
</p>
<br clear="left"> 
<b><li type = square align = "center" >ETNIAS MONTUBIO - BLANCO</li></b>
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/ProvinciasOutliersMestizosIndigenas.PNG" align="left">  
<br clear="left"> 

<b><li type = square align = "center" >ETNIAS MESTIZO - INDÍGENA</li></b>
<p align = "justify">
En esta gráfica se puede observar de mejor manera la densidad de la población <b>Montubia</b> en las provincias mencionadas anteriormente.
<p>
</p>
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/ProvinciasOutliersMontubiosBlancos.PNG" align="left">  
</p>
<br clear="left"> 

<h2>OUTLIERS EDAD </h2>
<p align="justify">
Para realizar este análisis se creó un DataFrame con las personas que su edad es mayor a los datos de edad considerados como outliers. Todo está basado en las 4 etnias escogidas para el análisis.
</p>
<br clear="left"> 
<h3>EDAD MINIMA  DE LOS OUTLIERS DE CADA ETNIA</h3>
<p align="justify">
Por cada etnia se ha realizado el análisis de la edad mínima  de las etnias, observando que la <b>edad menor</b> es <b>87</b> en la etnia <b>Mestizo</b> y la <b>edad mas alta</b> es <b>96</b> en la etnia <b>Montubio</b>. Cabe destacar que son consideradas mínimas en el contexto de análisis de outliers en los datos.
<br clear="center"> 
<p align = "center">
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/OutlierEdadMinima.png" align="center"> 
</p>
</p>
<br clear="left"> 




<h2>INGRESOS LABORALES PROMEDIO DE LOS OUTLIERS DE CADA ETNIA</h2>
<p align = "justify">  
Tomando en cuenta que estamos hablando de un conjunto de personas que la edad mínima de la mínima es 87, la siguiente grafica muestra el promedio del ingreso laboral  de estas personas.
<br/>
Y en la etnia <b>Indígena</b> tenemos que el promedio es de <b>45 $</b>, y el ingreso mas alto que esta en la etnia <b>Montubio</b> es, <b>381 $</b>.
<br/>
Se afirma que las personas que trabajan y que su edad esta entre los <b>87</b> y <b>96</b> años han llegado a ganar un sueldo menor que el salario básico, o peor aun ni la cuarta parte del mismo.
</p>
<br clear="left"> 
<p align = "center">
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/28_OutliersEdadIngresoPromedio.PNG" align="center">  
</p>
<br clear="left"> 




<br clear="left"> 
<h2>DISTRIBUCIÓN SEGÚN EL NIVEL DE INSTRUCCIÓN DE CADA ETNIA (OUTLIERS EDAD)</h2>
<p align = "justify"> 
Analizando el nivel de instrucción de esta población por cada etnia, se evidencia que, la etnia <b>Mestizo</b> e <b>Indígena</b> radican en los niveles de <b>Primaria, Ninguno</b>.
<br/>
Para las etnias <b>Montubios</b> y <b>Blancos</b> existe una leve población en <b>Primaria</b>, no constan en ningún otro nivel de instrucción
<br/>
<p align = "center"> 
<img src="https://github.com/Shomira/Proyecto-PAvanzada/blob/master/img/DocumentacionUsuarioFinal/29_OutliersEdadNivelInstruccion.PNG" align="center">  
</p>
</p>




