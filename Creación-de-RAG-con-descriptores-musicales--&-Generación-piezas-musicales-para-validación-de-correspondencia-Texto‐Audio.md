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

### Comparación de Audios Generados vs Audios Guedes DB

Para evaluar las piezas musicales de la base de datos de Guedes con los audios generados se utilizó la métrica Fréchet Audio Distance (FAD).
FAD es una métrica que evalúa la calidad del audio generado comparando distribuciones estadísticas completas en lugar de muestras individuales. Funciona extrayendo características de alto nivel (embeddings) de ambos conjuntos de audio (real y generado) mediante un encoder  de audio como CLAP, luego modela cada conjunto como una distribución Gaussiana calculando su media (μ) y covarianza (Σ).

Para el cálculo de FAD para los datasets objetivos se obtuvieron los embeddings de audio de cada pieza usando CLAP, luego se calculó en múltiples instancias obteniendo un valor en el rango de 0.0096 - 0.0125, que sugiere un alto grado de similitud entre las distribuciones de audio generado y real, indicando que el modelo produce audio de calidad adecuado y comparable al dataset de referencia.

