📊 Proyecto 3 — Análisis de Datos de Airbnb en una Ciudad
1. Visión general del proyecto

Los datos utilizados en este proyecto provienen de la fuente oficial:
https://insideairbnb.com/get-the-data

y contienen información sobre los alojamientos, como precio, tipo de alojamiento, barrio, disponibilidad y número de reseñas.

2. Metodología utilizada

El proyecto se desarrolló siguiendo una metodología estructurada en fases, tal como se indica en las instrucciones del enunciado:

Fase 1: Análisis Exploratorio de Datos (EDA)

Fase 2: Transformación y limpieza de los datos

Fase 3: Análisis y visualización de resultados

Fase 4: Diseño de base de datos e inserción de datos (Bonus)

Cada fase cumple un objetivo específico y prepara el conjunto de datos para la siguiente etapa del análisis.

3. Fase 1 — Análisis Exploratorio de Datos (EDA)
3.1 Objetivo de la fase

Antes de realizar cualquier transformación, se llevó a cabo un análisis exploratorio con el objetivo de comprender la estructura general del conjunto de datos y detectar posibles problemas de calidad.

3.2 Resultados del análisis exploratorio

Durante esta fase se realizaron las siguientes tareas:

Identificación del número total de registros y del número de alojamientos únicos.

Análisis de los tipos de alojamiento disponibles y detección del tipo más común.

Estudio de la distribución de los alojamientos por barrio o zona, identificando posibles concentraciones geográficas.

Análisis de valores nulos para detectar qué variables presentan datos faltantes y en qué proporción.

Identificación de columnas que no aportan valor al análisis, como aquellas completamente vacías o con un único valor.

Exploración de la variable precio para detectar valores atípicos (outliers) y analizar su impacto sobre la media.

El análisis exploratorio permitió obtener una visión general del dataset y sentó las bases para tomar decisiones informadas durante la fase de transformación.

4. Fase 2 — Transformación y limpieza de los datos
4.1 Objetivo de la fase

Una vez comprendido el conjunto de datos, se procedió a su limpieza y transformación con el objetivo de garantizar la coherencia y calidad de la información.

4.2 Transformaciones realizadas

Las principales transformaciones aplicadas fueron:

Eliminación de filas duplicadas para evitar sesgos en los análisis.

Conversión de la columna price, originalmente almacenada como texto con símbolos de moneda, a formato numérico (price_num).

Eliminación de registros sin información de precio, ya que no permiten realizar análisis económicos.

Tratamiento de valores atípicos mediante la creación de la variable price_capped, recortando los valores extremos (percentiles 1% y 99%) para reducir su impacto en la media.

Conversión de columnas numéricas almacenadas como texto, como reviews_per_month y availability_365, a formato numérico.

Tratamiento de valores nulos en variables categóricas, sustituyéndolos por la categoría "Unknown".

Eliminación de columnas irrelevantes para el análisis, como aquellas con el 100% de valores nulos o sin variabilidad.

Como resultado de esta fase, se obtuvo un conjunto de datos limpio, coherente y preparado para realizar análisis más avanzados y visualizaciones.

5. Resultados clave de las Fases 1 y 2

A partir del análisis exploratorio y la transformación de los datos, se obtuvieron los siguientes resultados principales:

El dataset contiene un número elevado de alojamientos únicos, lo que permite realizar un análisis representativo del mercado de Airbnb en la ciudad analizada.

El tipo de alojamiento más común corresponde a viviendas completas o apartamentos, seguido por habitaciones privadas.

Los alojamientos no se distribuyen de manera uniforme, existiendo una alta concentración en determinados barrios o zonas de la ciudad.

Se detectaron columnas con un alto porcentaje de valores nulos o sin variabilidad, las cuales fueron eliminadas para simplificar el análisis.

La variable precio presenta valores atípicos muy elevados que influyen significativamente en la media, lo que justificó la creación de una versión ajustada del precio (price_capped).

Tras la limpieza, el conjunto de datos resultante es más consistente y adecuado para el análisis de precios, valoraciones y disponibilidad.

6. Fase 3 — Análisis y visualización de resultados
6.1 Objetivo de la fase

El objetivo de la Fase 3 es analizar en profundidad el comportamiento de los alojamientos de Airbnb a partir del conjunto de datos limpio obtenido en las fases anteriores, mediante análisis descriptivos y visualizaciones.

6.2 Análisis de precios

El análisis de precios mostró que el precio medio de los alojamientos es superior al precio mediano, lo que confirma la presencia de valores atípicos elevados. La mayoría de los alojamientos se concentra en un rango de precios moderado, mientras que un número reducido de alojamientos presenta precios muy altos.

Se observaron diferencias claras de precio según el tipo de alojamiento. Las viviendas completas o apartamentos tienden a presentar precios más elevados que las habitaciones privadas o compartidas, lo que es coherente con el mayor nivel de privacidad y capacidad que ofrecen.

El análisis por barrio reveló que los precios no son homogéneos en toda la ciudad. Los barrios más céntricos o turísticos presentan precios medianos más altos, mientras que otras zonas muestran precios más accesibles.

Asimismo, se identificaron alojamientos con precios extremadamente altos o bajos. Estos valores pueden estar asociados a alojamientos de lujo, ubicaciones premium, promociones puntuales o registros atípicos.

6.3 Valoraciones y reseñas

El análisis de las valoraciones muestra que la puntuación media de los alojamientos es relativamente alta, lo que indica una percepción general positiva por parte de los huéspedes.

Existen diferencias moderadas en las valoraciones según el tipo de alojamiento, lo que puede estar relacionado con las expectativas de los usuarios y la experiencia ofrecida.

La relación entre el número de reseñas y la valoración no es directa. Sin embargo, los alojamientos con un mayor número de reseñas tienden a mostrar valoraciones más estables, mientras que aquellos con pocas reseñas presentan mayor variabilidad.

Por barrio, se identificaron zonas con valoraciones medias más altas, lo que puede reflejar una mejor experiencia general del huésped.

Finalmente, el análisis de la relación entre precio y valoración muestra que no existe una relación directa, identificándose oportunidades de buena relación calidad-precio.

6.4 Disponibilidad y comportamiento de la oferta

El análisis de la disponibilidad anual (availability_365) muestra una distribución heterogénea. Algunos alojamientos están disponibles la mayor parte del año, mientras que otros presentan una disponibilidad mucho más limitada.

Se observaron diferencias de disponibilidad media entre barrios, lo que puede estar relacionado con la demanda o con distintos modelos de oferta.

La disponibilidad también varía según el tipo de alojamiento, sugiriendo comportamientos diferenciados entre estancias continuas y estacionales.

En algunos casos, una mayor disponibilidad parece asociarse a precios más bajos, lo que podría indicar una menor demanda, aunque esta relación no es uniforme.

7. Conclusiones finales del proyecto

A partir del análisis realizado en las distintas fases del proyecto, se pueden extraer las siguientes conclusiones generales:

El mercado de Airbnb en la ciudad analizada presenta una oferta amplia, pero concentrada geográficamente.

El precio de los alojamientos está fuertemente influido por el tipo de alojamiento y la ubicación.

La presencia de valores atípicos hace necesario el uso de métricas robustas como la mediana o precios ajustados.

Las valoraciones aportan información relevante sobre la calidad percibida, aunque no siempre están directamente relacionadas con el precio.

La disponibilidad proporciona una visión adicional sobre la demanda y el comportamiento de la oferta.

En conjunto, el análisis realizado proporciona una base sólida para comprender el comportamiento del mercado de Airbnb y apoyar la toma de decisiones estratégicas.

8. Fase 4 — Diseño de base de datos e inserción de datos (Bonus)

Como fase adicional del proyecto, se diseñó e implementó una base de datos relacional para almacenar la información de los alojamientos de Airbnb de forma organizada y escalable.

Se optó por una base de datos SQLite debido a su simplicidad y facilidad de uso en proyectos académicos. El diseño incluyó tres tablas principales: alojamientos, anfitriones y barrios, definiendo claves primarias y foráneas para establecer las relaciones entre ellas.

Los datos utilizados para la inserción provienen del conjunto de datos limpio obtenido en la Fase 2. La inserción se realizó de forma automatizada mediante scripts en Python, garantizando la coherencia y evitando duplicados.

Esta base de datos permite realizar consultas estructuradas sobre precios, disponibilidad y valoraciones, y constituye una base sólida para análisis futuros o ampliaciones del proyecto.

