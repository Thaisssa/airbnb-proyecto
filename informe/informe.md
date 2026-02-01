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