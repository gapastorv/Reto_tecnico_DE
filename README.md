# Prueba técnica de Data Engineering

Este repositorio contiene la resolución de una prueba práctica de conocimientos de **Data Engineer** desarrollada en el notebook [Prueba_Técnica_DE_Data_Engineer_Gabriel_Pastor.ipynb](./Prueba_Técnica_DE_Data_Engineer_Gabriel_Pastor.ipynb).

La prueba está dividida en dos secciones:

1. **SQL con SQLite**: simulación de partidos, clasificación de equipos y selección de equipos élite.
2. **PySpark**: tratamiento de rankings deportivos y análisis geográfico de centros educativos.

## Contenido

- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Preparación del entorno](#preparación-del-entorno)
- [Sección 1: SQL](#sección-1-sql)
- [Sección 2: PySpark](#sección-2-pyspark)
- [Archivos generados](#archivos-generados)
- [Ejecutar el notebook](#ejecutar-el-notebook)

## Tecnologías utilizadas

- Python
- SQLite
- Apache Spark / PySpark
- Spark SQL
- Java 8
- Jupyter / Google Colab

## Preparación del entorno

El notebook incluye una sección inicial para configurar:

- PySpark y sus dependencias.
- Java con `JAVA_HOME`.
- Una versión actualizada de SQLite.
- El reinicio del entorno de ejecución requerido después de instalar SQLite.

Después de reiniciar, se verifica la versión de SQLite utilizada por el notebook. El entorno original fue preparado para ejecutarse en Google Colab.

## Sección 1: SQL

Esta sección utiliza SQLite para analizar los resultados de la primera ronda del mundial de Qatar 2022. Las fuentes principales son las tablas `Partidos`, `Resultados_Qatar` y `Clasificados`.

### 1. Cálculo de puntos y diferencia de goles

La tabla `Partidos` contiene el partido, la fecha, el grupo y el marcador.

El ejercicio:

- Separa cada partido en los equipos local y visitante.
- Convierte los marcadores en goles a favor y goles en contra.
- Otorga tres puntos por victoria, uno por empate y cero por derrota.
- Calcula la diferencia de goles de cada equipo.
- Agrupa los resultados por equipo y grupo.
- Ordena los equipos de cada grupo por puntaje.

Conceptos empleados: `WITH`, `UNION ALL`, conversiones numéricas, agregaciones y `GROUP BY`.

### 2. Clasificación a la siguiente ronda

La consulta determina cuáles son los dos equipos que pasan a la siguiente ronda en cada grupo.

Se considera:

- Mayor cantidad de puntos.
- Diferencia de goles como criterio de desempate.
- Uso de una función de ventana para crear el ranking dentro de cada grupo.
- Asociación del equipo clasificado con su partido, sede, fecha y hora en la tabla `Clasificados`.

Conceptos empleados: CTE recursiva, `ROW_NUMBER`, funciones de ventana y `JOIN`.

### 3. Equipos élite

El ejercicio identifica los equipos que se encuentran en el quintil más alto según el total de puntos acumulados.

Los datos se agrupan por equipo, se suman sus puntos y se utilizan cinco particiones con `NTILE(5)`. El resultado corresponde a los equipos ubicados en el quintil `1`, es decir, el grupo superior.

Conceptos empleados: agregaciones, `SUM`, CTE y `NTILE`.

## Sección 2: PySpark

Esta sección aborda el procesamiento distribuido con PySpark y se divide en tres ejercicios.

### Ejercicio 4: Ranking de jugadores

Se crean dos DataFrames a partir de listas contenidas en el notebook:

- `jugador`: ranking, nombre, código de país, goles y partidos jugados.
- `pais`: código y nombre del país.

Las operaciones realizadas son:

1. Conversión de las columnas al esquema y tipo de dato correspondientes.
2. Unión de jugadores y países mediante `codigo_pais`.
3. Identificación del mejor jugador dentro de cada país mediante una ventana ordenada por ranking.
4. Cálculo de un indicador de eficiencia:

   `goles por partido = numero_goles / numero_partidos_jugados`

5. Generación de un nuevo ranking global a partir de esa eficiencia.
6. Agrupación de los jugadores dentro de su país y creación de una estructura JSON anidada.
7. Exportación del resultado a Parquet, JSON y CSV.

El indicador permite comparar jugadores considerando tanto la cantidad de goles como el número de partidos necesarios para obtenerlos.

### Ejercicio 5: Centro educativo más céntrico

El notebook intenta leer el archivo `/content/CENTROS_EDUCATIVOS_MADRID.json`. En las instrucciones del ejercicio el nombre mencionado es `CENTROS_EDUCACION_MADRID.json`; antes de ejecutar esta sección debe verificarse que el archivo disponible tenga el nombre esperado o ajustar la ruta del notebook.

El análisis usa las coordenadas `direccion_coor_x` y `direccion_coor_y` para encontrar el centro educativo más cercano al punto promedio de cada `centro_titularidad`.

Procedimiento:

1. Lectura del JSON con la opción `multiLine`.
2. Eliminación de registros sin coordenadas.
3. Cálculo del promedio de `direccion_coor_x` y `direccion_coor_y` por titularidad.
4. Creación de una UDF para calcular la distancia euclidiana.
5. Ordenamiento de los centros por distancia dentro de cada grupo.
6. Uso de `row_number()` para identificar el centro con menor distancia.
7. Separación de los centros seleccionados en `centros_finales`.

Conceptos empleados: lectura multilinea de JSON, ventana por partición, UDF, agregaciones y ranking.

### Ejercicio 6: Exportación y formato de almacenamiento

Los DataFrames completos y los centros seleccionados se exportan en:

- Parquet.
- JSON.
- CSV separado por `|`, conservando las cabeceras.

Los archivos se escriben en `/tmp`:

- `centros_completos.{parquet,json,csv}`
- `centros_finales.{parquet,json,csv}`

La prueba concluye que **Parquet** es el formato más adecuado para grandes volúmenes de datos en Databricks porque:

- Tiene estructura columnar.
- Permite lectura comprimida y eficiente.
- Evita cargar columnas innecesarias en consultas selectivas.
- Se integra bien con motores de análisis y procesamiento distribuido.

CSV es sencillo y legible, pero requiere leer registros completos y no conserva el esquema de forma eficiente. JSON es útil para intercambios y APIs, pero su representación anidada y su lectura suelen ser menos eficientes a gran escala.

## Archivos generados

Los ejercicios pueden generar resultados en las siguientes rutas locales o temporales:

```text
/tmp/Nuevo_Ranking.parquet
/tmp/Nuevo_Ranking.json
/tmp/Nuevo_Ranking.csv
/tmp/centros_completos.parquet
/tmp/centros_completos.json
/tmp/centros_completos.csv
/tmp/centros_finales.parquet
/tmp/centros_finales.json
/tmp/centros_finales.csv
```

## Ejecutar el notebook

1. Abrir el notebook en Google Colab, Jupyter o VS Code.
2. Ejecutar primero las celdas de preparación del entorno.
3. Reiniciar la sesión cuando el notebook lo indique.
4. Verificar SQLite y ejecutar las consultas de la sección 1.
5. Para la sección 2, subir el archivo JSON de centros educativos a `/content` y confirmar su nombre.
6. Ejecutar las celdas de PySpark en orden.
