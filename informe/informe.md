📊 Proyecto 3 — Análisis de Datos de Airbnb en una Ciudad

Fases 1 y 2: Análisis Exploratorio y Transformación de Datos

1. Visión general del proyecto

En el contexto actual del turismo digital, plataformas como Airbnb generan una gran cantidad de datos relacionados con precios, localización, disponibilidad y valoraciones de los alojamientos. El análisis de estos datos permite comprender mejor el comportamiento del mercado turístico urbano y apoyar la toma de decisiones estratégicas tanto para anfitriones como para gestores turísticos.

El objetivo de este proyecto es analizar los datos de alojamientos de Airbnb en una ciudad concreta, utilizando información pública proporcionada por la plataforma InsideAirbnb. A través de un análisis exploratorio de datos (EDA) y una posterior fase de transformación, se busca identificar patrones, detectar problemas de calidad en los datos y preparar el conjunto de datos para análisis y visualización más avanzados en fases posteriores.

Los datos utilizados en este proyecto provienen de la fuente oficial https://insideairbnb.com/get-the-data
 y contienen información sobre los alojamientos, como su precio, tipo de alojamiento, barrio, disponibilidad y número de reseñas.

2. Metodología utilizada

El proyecto se ha desarrollado siguiendo una metodología estructurada en fases, tal como se indica en las instrucciones del enunciado.

2.1 Fase 1 — Análisis Exploratorio de Datos (EDA)

Antes de realizar cualquier transformación, se llevó a cabo un análisis exploratorio con el objetivo de comprender la estructura del conjunto de datos y detectar posibles problemas de calidad.

En esta fase se realizaron las siguientes tareas:

Identificación del número total de registros y del número de alojamientos únicos.

Análisis de los tipos de alojamiento disponibles y detección del tipo más común.

Estudio de la distribución de los alojamientos por barrio o zona, identificando posibles concentraciones geográficas.

Análisis de valores nulos para detectar qué variables presentan datos faltantes y en qué proporción.

Identificación de columnas que no aportan valor al análisis, como aquellas completamente vacías o con un único valor.

Exploración de la variable precio para detectar valores atípicos (outliers) y analizar su impacto sobre la media.

El análisis exploratorio permitió obtener una visión general del dataset y sentó las bases para tomar decisiones informadas durante la fase de transformación.

2.2 Fase 2 — Transformación de los datos

Una vez comprendido el conjunto de datos, se procedió a su limpieza y transformación con el objetivo de garantizar la coherencia y calidad de la información.

Las principales transformaciones realizadas fueron:

Eliminación de filas duplicadas para evitar sesgos en los análisis.

Conversión de la columna price, originalmente almacenada como texto con símbolos de moneda, a un formato numérico (price_num).

Eliminación de registros sin información de precio, ya que no permiten realizar análisis económicos.

Tratamiento de valores atípicos en el precio mediante la creación de una variable price_capped, recortando los valores extremos (percentiles 1% y 99%) para reducir su impacto en la media.

Conversión de columnas numéricas almacenadas como texto, como reviews_per_month y availability_365, a formato numérico.

Tratamiento de valores nulos en variables categóricas, sustituyéndolos por la categoría "Unknown" para no perder información.

Eliminación de columnas irrelevantes para el análisis, como aquellas con el 100% de valores nulos o sin variabilidad.

Como resultado de esta fase, se obtuvo un conjunto de datos limpio, coherente y preparado para realizar análisis más avanzados y visualizaciones en la siguiente fase del proyecto.

3. Resultados clave (Fases 1 y 2)

A partir del análisis exploratorio y la transformación de los datos, se obtuvieron los siguientes resultados principales:

El dataset contiene un número elevado de alojamientos únicos, lo que permite realizar un análisis representativo del mercado de Airbnb en la ciudad analizada.

El tipo de alojamiento más común corresponde a viviendas completas/apartamentos, seguido por habitaciones privadas.

Los alojamientos no se distribuyen de manera uniforme, existiendo una alta concentración en determinados barrios o zonas de la ciudad.

Se detectaron varias columnas con un alto porcentaje de valores nulos o sin variabilidad, las cuales fueron eliminadas para simplificar el análisis.

La variable precio presenta valores atípicos muy elevados, que influyen significativamente en la media. Por este motivo, se creó una versión ajustada del precio (price_capped) para análisis más robustos.

Tras la limpieza, el conjunto de datos resultante es más consistente y adecuado para el análisis de precios, valoraciones y disponibilidad.

4. Conclusión de las fases 1 y 2

Las fases de Análisis Exploratorio de Datos y Transformación permitieron comprender en profundidad el conjunto de datos de Airbnb, detectar problemas de calidad y aplicar las correcciones necesarias. El dataset limpio obtenido constituye una base sólida para continuar con la Fase 3 del proyecto, centrada en el análisis detallado y la visualización de precios, valoraciones y disponibilidad.

5. Reproducibilidad y entrega

Todo el código utilizado para el desarrollo de las fases 1 y 2 se encuentra disponible en el repositorio de GitHub del proyecto.
El archivo original listings.csv.gz no se ha incluido en el repositorio debido a su tamaño, siguiendo las buenas prácticas indicadas en las instrucciones del proyecto.

El proyecto se entrega mediante la publicación del repositorio en GitHub, que incluye:

Código fuente del análisis

Estructura del proyecto

Informe detallado de resultados

##  Fase 3 — Análisis y visualización de resultados

### Objetivo de la fase

El objetivo de la Fase 3 es analizar en profundidad el comportamiento de los alojamientos de Airbnb a partir del conjunto de datos limpio obtenido en las fases anteriores. Para ello, se realizaron análisis descriptivos y visualizaciones que permiten comprender mejor los patrones de precios, valoraciones y disponibilidad, así como su relación con el tipo de alojamiento y la ubicación geográfica.

Las visualizaciones generadas en esta fase facilitan la interpretación de los resultados y apoyan la toma de decisiones basada en datos.

---

###  Análisis de precios

El análisis de precios mostró que el precio medio de los alojamientos es superior al precio mediano, lo que confirma la presencia de valores atípicos elevados. Este comportamiento indica que existen algunos alojamientos con precios muy altos que influyen significativamente en la media, mientras que la mayoría de los alojamientos se concentra en un rango de precios más moderado.

Al analizar el precio según el tipo de alojamiento, se observan diferencias claras. Las viviendas completas o apartamentos presentan, en general, precios más elevados que las habitaciones privadas o compartidas. Este patrón es coherente con el mayor nivel de privacidad y capacidad que ofrecen este tipo de alojamientos.

El análisis por barrio muestra que los precios no son homogéneos en toda la ciudad. Existen barrios con precios medianos significativamente más altos, que suelen corresponder a zonas céntricas o con mayor atractivo turístico. Por el contrario, otros barrios presentan precios más bajos, lo que puede estar relacionado con menor demanda o ubicaciones menos turísticas.

Además, se identificaron alojamientos con precios extremadamente altos o bajos. Los precios muy altos pueden deberse a alojamientos de lujo, ubicaciones premium o viviendas con gran capacidad, mientras que los precios muy bajos pueden estar asociados a habitaciones compartidas, ofertas puntuales o registros atípicos.

---

###  Valoraciones y reseñas

El análisis de las valoraciones muestra que la puntuación media de los alojamientos es relativamente alta, lo que indica una percepción general positiva por parte de los huéspedes.

Al comparar las valoraciones según el tipo de alojamiento, se observan diferencias moderadas. Algunos tipos de alojamiento presentan valoraciones medias ligeramente superiores, lo que puede estar relacionado con las expectativas de los usuarios y la experiencia ofrecida.

El estudio de la relación entre el número de reseñas y la valoración indica que no siempre más reseñas implican una mejor puntuación. Sin embargo, los alojamientos con un mayor número de reseñas suelen mostrar valoraciones más estables, mientras que aquellos con pocas reseñas presentan mayor variabilidad.

Por barrio, se identificaron zonas con valoraciones medias más altas, lo que puede reflejar una mejor experiencia general del huésped, ya sea por la calidad de los alojamientos o por el entorno y los servicios disponibles en la zona.

El análisis de la relación entre precio y valoración muestra que no existe una relación directa. Es posible encontrar alojamientos con precios elevados y valoraciones medias, así como alojamientos más económicos con valoraciones altas, lo que sugiere oportunidades de buena relación calidad-precio.

---

### Disponibilidad y comportamiento de la oferta

El análisis de la disponibilidad anual de los alojamientos, medida a través de la variable `availability_365`, muestra una distribución heterogénea. Algunos alojamientos están disponibles la mayor parte del año, mientras que otros presentan una disponibilidad mucho más limitada.

Al analizar la disponibilidad media por barrio, se observan diferencias relevantes. Algunos barrios presentan una mayor disponibilidad, lo que puede estar relacionado con una menor demanda o con un modelo de oferta más flexible.

La disponibilidad también varía según el tipo de alojamiento. Determinados tipos tienden a estar disponibles durante más días al año, mientras que otros parecen estar más orientados a un uso puntual o estacional.

Finalmente, al analizar la relación entre disponibilidad y precio, se observa que, en algunos casos, una mayor disponibilidad puede estar asociada a precios más bajos, lo que podría indicar una menor demanda. No obstante, esta relación no es uniforme y depende de otros factores como la ubicación y el tipo de alojamiento.

---

## Conclusiones finales del proyecto

A partir del análisis realizado en las tres fases del proyecto, se pueden extraer las siguientes conclusiones generales:

- El mercado de Airbnb en la ciudad analizada presenta una oferta amplia, pero concentrada geográficamente en determinados barrios.
- El precio de los alojamientos está fuertemente influido por el tipo de alojamiento y la ubicación.
- La presencia de valores atípicos en el precio hace necesario el uso de métricas robustas como la mediana o precios ajustados.
- Las valoraciones y reseñas aportan información clave sobre la calidad percibida de los alojamientos, aunque no siempre están directamente relacionadas con el precio.
- La disponibilidad ofrece una visión adicional sobre la demanda y el comportamiento de la oferta en distintos barrios y tipos de alojamiento.

En conjunto, el análisis realizado proporciona una base sólida para comprender el comportamiento de los alojamientos de Airbnb y puede servir como apoyo para la toma de decisiones estratégicas tanto para anfitriones como para otros actores del sector turístico.




