## Justificación

Como parte de las actividades 2 (Construcción de Modelo Proxy a partir de Prompts) y 3 (Evaluación de Resultados) definidas para el desarrollo de esta solución se identificó la necesidad de utilizar un dataset de descriptores musicales que permita recuperar información para acotar la generación musical usando el modelo `tasty-musicgen-small`. A continuación se describe el proceso para su creación y validación.

## Metodología

Para la construcción de este componente se utilizó el dataset MusicCaps disponible en [Kaggle](https://www.kaggle.com/datasets/googleai/musiccaps/data).
El conjunto de datos MusicCaps contiene 5.521 ejemplos musicales, cada uno de los cuales está etiquetado con una lista de descriptores en inglés y un título de texto libre escrito por músicos. 

El valor de este dataset se considera importante debido a que contiene información curada por expertos sobre _"como"_ (percepción) la musica suena. Ademas las fuentes de datos (sonido) relacionadas hacen parte del dataset **AudioSet**, un dataset utilizado por muchos modelos generativos de audio incluyendo CLAP.

Para utilizar este recurso, se aplicó la siguiente pipeline de procesamiento en cada una de las listas descriptores musicales.
- Se separó cada uno de los descriptores musicales y se construyó un vocabulario único.
- Se obtuvieron embeddings para cada uno de los descriptores del vocabulario usando el modelo CLAP.
- Se guardaron los embeddings junto a su descriptor en una base de datos (AWS RDS Postgres) con pgvector, una extensión para operaciones con vectores.

Para validar la representación de este dataset se realizaron las siguientes tareas:

1. Construir una interfaz que use la tabla de descriptores/embeddings para recuperar información (RAG) a partir de una entrada (embedding)
2. Usar la información recuperada para construir un pseudo-prompt y generar piezas musicales usando el modelo `tasty-musicgen-model`
3. Obtener los embeddings de los audios generados usando el modelo CLAP y guardarlos en la DB.
4. Obtener los embeddings de un conjunto de datos originales (baseline) y guardarlos en la DB.
5. Comparar los audios generados con audios originales o de referencia y calcular las métricas CLAPScore y Fréchet Audio Distance.

### Nota:

Para realizar la comparación a través de estas actividades se utilizaron los siguientes recursos:
- Se utilizaron los prompts de entrenamiento de Spanio que relacionan cada pieza de Guedes para obtener un embedding usando CLAP.
- Los embeddings fueron utilizados para recuperar información de los top 10 descriptores en la DB para construir el pseudo-prompt.
- Los audios originales utilizados para la validación fueron las 100 piezas originales de la DB de Guedes (Taste&Effect).
- Los audios generados desde los pseudo-prompts fueron comparados con los embeddings obtenidos para la DB de Guedes.


## Resultados

### Recuperación en Sistema RAG
Para evaluar el sistema recuperación RAG se utilizó la similitud coseno con el fin de determinar que tan coherente es el emparejamiento prompt-captions_recuperados. Este análisis se realiza sobre los embeddings de los prompts de entrenamiento de Spanio y el resultado de la recuperación del top 10 descriptores de MusicCaps. A partir de esto, se construyó una tabla que en cada fila corresponde a un prompt de Spanio y cada columna representa la similitud coseno del retrieve K usando el RAG, y se calcularon estadísticas de los promedios por fila y por columna, de la siguiente manera:

| ID | Prompt | Retrieve_1 | Retrieve_2 | Retrieve_3 | ... | Retrieve_K | Mean_per_Prompt | Std_per_Prompt |
|----|---------|-------------|-------------|-------------|-----|-------------|------------------|----------------|
| 1  | <texto del prompt 1> | <sim_1_1> | <sim_1_2> | <sim_1_3> | ... | <sim_1_K> | <promedio fila 1> | <desviación fila 1> |
| 2  | <texto del prompt 2> | <sim_2_1> | <sim_2_2> | <sim_2_3> | ... | <sim_2_K> | <promedio fila 2> | <desviación fila 2> |
| 3  | <texto del prompt 3> | <sim_3_1> | <sim_3_2> | <sim_3_3> | ... | <sim_3_K> | <promedio fila 3> | <desviación fila 3> |
| ...| ... | ... | ... | ... | ... | ... | ... | ... |
| N  | <texto del prompt N> | <sim_N_1> | <sim_N_2> | <sim_N_3> | ... | <sim_N_K> | <promedio fila N> | <desviación fila N> |

 Los valores promedio por fila representan la similitud media de cada *prompt* respecto a los *captions*.  
 Los valores promedio por columna representan la similitud media de cada *caption* respecto a los *prompts*.  

Como resultado se obtuvo una similitud coseno promedio por columna entre 0.9993 y 0.9995, indicando que los retrieves se encuentran en una región semántica muy cercana al prompt, con una tendencia decreciente a medida que k aumenta, indicando que el RAG ordena correctamente los documentos según su relevancia.
![imag_res_ent1](https://github.com/user-attachments/assets/1f1aad96-c27f-4b61-8131-4b244baa7cdc)

Con respecto a la similitud coseno promedio por fila, se evidencia una alta consistencia entre los retrieves del mismo prompt, con una media global del 0.9995, lo cual indica que l RAG esta recuperando un conjunto de documentos muy homogéneo y cercano al prompt.
| Métrica | Valor |
|----------|--------|
| Count | 100 |
| Mean | 0.999497 |
| Std | 0.000149 |
| Min | 0.999093 |
| 25% | 0.999393 |
| 50% | 0.999533 |
| 75% | 0.999598 |
| Max | 0.999762 |

En general, los resultados reflejan una recuperación estable, coherente y homogénea.

 
### Comparación de Audios Generados vs Audios Guedes DB

Para evaluar las piezas musicales de la base de datos de Guedes con los audios generados se utilizó la métrica Fréchet Audio Distance (FAD).
FAD es una métrica que evalúa la calidad del audio generado comparando distribuciones estadísticas completas en lugar de muestras individuales. Funciona extrayendo características de alto nivel (embeddings) de ambos conjuntos de audio (real y generado) mediante un encoder  de audio como CLAP, luego modela cada conjunto como una distribución Gaussiana calculando su media (μ) y covarianza (Σ).

Para el cálculo de FAD para los datasets objetivos se obtuvieron los embeddings de audio de cada pieza usando CLAP, luego se calculó en múltiples instancias obteniendo un valor en el rango de 0.0096 - 0.0125, que sugiere un alto grado de similitud entre las distribuciones de audio generado y real, indicando que el modelo produce audio de calidad adecuado y comparable al dataset de referencia.

