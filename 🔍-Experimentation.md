# Experimentación de generación de música y CLAP

## MusicGen

MusicGen es un modelo Transformer autorregresivo de una sola etapa capaz de generar muestras de música de alta calidad acondicionadas sobre descripciones de texto o indicaciones de audio. Las descripciones de texto pasan a través de un modelo de codificador de texto congelado para obtener un secuencia de representaciones de estados ocultos. Luego, MusicGen se entrena para predecir tokens de audio discretos, o códigos de audio, condicionado a estos estados ocultos. Estos tokens de audio luego se decodifican utilizando un modelo de compresión de audio, como EnCodec, para recuperar la forma de onda de audio.

MusicGen es compatible con dos modos de generación: codicioso y de muestreo. En la práctica, el muestreo conduce a resultados significativos mejores resultados que codicioso, por lo que fomentamos el uso del modo de muestreo siempre que sea posible. El muestreo está habilitado de forma predeterminada, y se puede especificar explícitamente configurando do_sample=True.

La generación está limitada por las incrustaciones posicionales sinusoidales a entradas de 30 segundos. Es decir, MusicGen no puede generar más más de 30 segundos de audio (1503 tokens) y el audio de entrada pasado por Audio-Prompted Generation contribuye a este límite, por lo que Dada una entrada de 20 segundos de audio, MusicGen no puede generar más de 10 segundos de audio adicional.

Actualmente el proyecto implementó:

```
from transformers import pipeline
import scipy

synthesiser = pipeline("text-to-audio", "csc-unipd/tasty-musicgen-small")

music = synthesiser("sweet music for fine restaurents", forward_params={"do_sample": True})

scipy.io.wavfile.write("musicgen_out.wav", rate=music["sampling_rate"], data=music["audio"])
```

[Link](https://huggingface.co/csc-unipd/tasty-musicgen-small)

El pipeline("text-to-audio") de Hugging Face no documenta explícitamente todos los valores por defecto en la página del modelo, sino que los hereda internamente del objeto MusicGen de Audiocraft (Meta), que es la base del modelo tasty-musicgen-small.

En el synthesiser se carga internamente una clase llamada MusicgenForConditionalGeneration (de transformers) que a su vez utiliza el backend de Audiocraft.

```
synthesiser = pipeline("text-to-audio", "csc-unipd/tasty-musicgen-small")
```

El diccionario forward_params se pasa como argumentos del método .generate(), el cual hereda los parámetros estándar de generación de Hugging Face.

```
music = synthesiser("sweet music for fine restaurents", forward_params={"do_sample": True})
```

## Data: Base Prompts

### Experimentación con parámetro de do_sample con TSNE

#### Contexto

do_sample es un parámetro del modelo generativo tasty-musicgen-small, que indica si el modelo debe muestrear aleatoriamente las próximas predicciones o tomar siempre la más probable.

1. do_sample=False (determinista)

- El modelo no hace muestreo estocástico.

En cada paso, selecciona el token o frame de audio más probable. Resultado:

- Generación idéntica si se repite el mismo prompt.

- Audio más “seguro” o “predecible”.

- Menor creatividad y variabilidad, pero más reproducible.

2. do_sample=True (estocástico)

El modelo introduce aleatoriedad controlada: elige el siguiente token o frame de acuerdo a una distribución de probabilidad. Resultado:

- Cada vez que generes el mismo prompt, obtendrás una variación diferente.

- Mayor diversidad y expresividad en los audios.

- Ligeras diferencias de duración, timbre o progresión melódica.

#### Justificación

Confirmar el impacto que tiene el parámetro en la generación de las piezas musicales para los cuatro prompts base. En este caso se realiza la prueba de generar 5 piezas musicales por cada sabor, el resultado esperado es que no se presente variabilidad entre los audios por cada sabor, debido a que comparten el mismo prompt base. El objetivo de la actividad 1 es generar 25 audios distintos por cada sabor, de esta forma, se puede confirmar la importancia de tener este parámetro en True.

Adicionalmente:

MusicGen es compatible con dos modos de generación: codicioso y de muestreo. En la práctica, el muestreo conduce a resultados significativos mejores resultados que codicioso, por lo que fomentamos el uso del modo de muestreo siempre que sea posible. El muestreo está habilitado de forma predeterminada, y se puede especificar explícitamente configurando do_sample=True.

[Link](https://huggingface.co/docs/transformers/main/model_doc/musicgen)

#### Resultados

Los audios generados no presentan variabilidad, son los audios exactamente iguales, adicionalmente, las notas parecen constante, como si no lograran capturar la solicitud del prompt. 

### ¿Es necesario variar los otros parámetros del sintentizador?

#### Contexto

Para esta prueba es necesario que do_sample = True

Cuando do_sample=False, el modelo no “explora” diferentes posibilidades:

- Solo elige el token (o frame) más probable en cada paso de generación.

- Es un proceso determinista: con el mismo prompt, siempre obtendrás el mismo audio.

- Ignora cualquier parámetro de muestreo como temperature, top_k o top_p.

Los otros parámetros corresponden a:

Parámetro | Descripción | Efecto
-- | -- | --
do_sample | Activa o desactiva el muestreo aleatorio. | Si está en False, ignora los otros parámetros de muestreo (como temperature).
temperature | Controla la “suavidad” de la distribución de probabilidad. | Valores altos (≈1.0–1.5) → más creatividad; bajos (≈0.3–0.7) → más conservador.
top_k | Limita el muestreo a los k tokens más probables. | Reduce ruido, mantiene variedad controlada.
top_p (nucleus sampling) | Similar a top_k, pero selecciona tokens cuya probabilidad acumulada ≤ p. | Muy usado: top_p=0.9 da resultados balanceados.
max_new_tokens / max_length | Longitud máxima del audio generado (en “frames” o tokens). | Determina duración.
guidance_scale (si usa classifier-free guidance) | Controla cuánto sigue el modelo al texto frente a la creatividad libre. | Alto → más literal; bajo → más libre.

Pero si queremos replicar el experimento de Spanio con los prompts base, lo recomendable es utilizar la configuración por defecto, actualmente es la que maneja el proyecto:

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/7de5a01b-cfad-454e-8083-cbf6b0ae8a1a" />

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/c96d4df8-b8f0-40f1-b1d9-e5e6d8c3c9e0" />

### Experimentación con parámetro de enable_fusion = True de CLAP

#### Objetivo

Evaluar cómo el parámetro enable_fusion afecta la distribución y contraste de los CLAP scores entre distintos descriptores de sabor (sweet, salty, bitter, sour). Para ello se utiliza t-SNE para validar si la fusión (enable_fusion=True) está “aplacando” la separación entre descriptores o si, por el contrario, los embeddings sin fusión mantienen mejor la discriminación semántica.

Los pasos que se utilizan son:

1. Generar embeddings para cada muestra en las dos configuraciones: enable_fusion=False y enable_fusion=True. Para cada configuración extrae:

   - El embedding de audio
   - El embedding de texto.

2. Aplicar t-SNE (reducción a 2D) sobre:

   - Embeddings de audio (comparar cómo se agrupan por descriptor).
   - Embeddings de texto.

3. Graficar los puntos coloreados por descriptor (sweet, salty, bitter, sour) y con distintos marcadores por fusion y no fusion.

#### Contexto

CLAP (“Contrastive Language-Audio Pretraining”) es un modelo cross-modal que aprende una representación compartida entre texto y audio.

Internamente, el modelo tiene dos encoders:

- Text Encoder: convierte texto en embeddings.

- Audio Encoder: convierte audio en embeddings.

La opción enable_fusion controla si se combinan (fusionan) ambas representaciones durante la inferencia o si se usan de manera independiente, como en el entrenamiento contrastivo original.

##### enable_fusion=False

Modo clásico (contrastivo puro)

- Cada modalidad se procesa por separado.
- Los embeddings de texto y audio se obtienen de sus respectivos encoders sin mezcla.

Se usa cuando:

- Quieres medir la similitud entre texto y audio directamente (por ejemplo, CLAPScore).

- Buscas evaluar correspondencia semántica entre descripciones y sonidos.

- No necesitas que una modalidad condicione a la otra durante la codificación.

Ideal para evaluación cuantitativa (text–audio similarity).

No agrega información contextual entre modalidades.

##### enable_fusion=True

Modo fusión multimodal (late fusion)

- El modelo combina embeddings de texto y audio internamente, generando una representación más contextual o con conocimiento cruzado entre modalidades.

Se usa cuando:

- Quieres obtener embeddings enriquecidos que integren información conjunta.

- Buscas analizar coherencia multimodal (cómo el audio “responde” al texto).

- Se necesita robustez ante variaciones (por ejemplo, para clasificación conjunta audio+texto o generación condicionada).

Útil para evaluaciones perceptuales o contextuales.

Puede “homogeneizar” los resultados, perdiendo contraste entre prompts distintos (como observaste empíricamente).

##### t-SNE 

t-SNE (t-Distributed Stochastic Neighbor Embedding) es una técnica de reducción de dimensionalidad que:

- Toma datos de alta dimensión (ej: 512D) → los proyecta en 2D/3D

- Preserva las relaciones de vecindad, NO las distancias absolutas

- Las coordenadas resultantes no tienen significado cuantitativo

#### Proceso realizado

El pipeline realiza un análisis exploratorio de embeddings generados por el modelo CLAP, que representa en el espacio vectorial tanto audios como descripciones textuales de las piezas musicales.

El objetivo:

Evaluar si los embeddings (representaciones numéricas) agrupan coherentemente las piezas por descriptor de sabor (sweet, salty, bitter, sour), y comparar esa estructura entre dos modos del modelo:

- enable_fusion=False: audio y texto procesados de forma independiente.

- enable_fusion=True: embeddings de audio y texto fusionados durante el cálculo.
  
**1. Extracción de datos**

Se construyó un DataFrame con esta información por pieza musical:

columna | contenido
-- | --
id | nombre único, ej. sweet_01
descriptor | sabor (sweet, bitter, etc.)
audio_emb | vector del embedding del audio
text_emb | vector del embedding del texto descriptivo
fusion | si fue calculado con fusión (True/False)

Cada audio_emb o text_emb es un vector de alta dimensión.

**2 Filtrado**

Para no sobrecargar el análisis visual, se filtran las primeras N piezas por descriptor. Esto garantiza equilibrio entre clases (mismo número de ejemplos por sabor).

**3 Reducción de dimensionalidad**

Los embeddings son de alta dimensión (512), por lo tanto se aplica una reducción en dos pasos:

PCA (Principal Component Analysis): reduce de 512 a 50 dimensiones.

t-SNE (t-Distributed Stochastic Neighbor Embedding): reduce de 50 a 2 dimensiones.

**4. Interpretación del t-SNE**

El resultado del t-SNE se visualiza como un mapa 2D donde cada punto representa un embedding.

Visualización | Significado
-- | --
Color (hue=descriptor) | Indica el sabor o clase.
Forma (style=fusion) | Indica si el embedding fue generado con o sin fusión.
Cercanía entre puntos | Embeddings similares corresponden a puntos cercanos.

**5. Métricas de validación**

Se calculan métricas numéricas:

5.1 Silhouette Score

Evalúa qué tan bien separados están los clusters:

Rango: −1 a +1

- +1: grupos bien definidos
- 0: solapados
- −1: mezclados (mal clasificados)

Se calcula por separado para:

- fusion=False
- fusion=True

Si el silhouette_score mejora con fusion=True, significa que la fusión genera representaciones más discriminativas entre sabores.

5.2 Distancias intra/inter-cluster

Usando distancias coseno:

- Intra-cluster mean: distancia promedio entre piezas del mismo sabor. (Bajo = buena coherencia interna)
- Inter-cluster mean: distancia promedio entre piezas de diferentes sabores. (Alto = buena separación entre categorías)

Idealmente:

- intra ↓  (cercanos entre sí)
- inter ↑  (lejos entre clases)

#### Análisis del efecto de enable_fusion en los embeddings de audio

Para evaluar el impacto del parámetro enable_fusion en las representaciones acústicas generadas por el modelo, se aplicó un análisis de reducción de dimensionalidad mediante t-distributed Stochastic Neighbor Embedding (t-SNE) sobre los embeddings de audio correspondientes a todas los datos de cada descriptor de sabor (sweet, salty, bitter, sour). El objetivo fue visualizar la estructura latente del espacio embebido y cuantificar la coherencia interna y la separación entre categorías semánticas.

Nota: En realidad son 200 muestras, 100 de fusion=False y 100 de fusion=True, que da un total de 50 por cada sabor.

<img width="700" height="150" alt="image" src="https://github.com/user-attachments/assets/c35f1cd2-d178-41d8-bd1d-4d67b870b288" />

Gráfica de TSNE:

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/ecb51b0c-398c-4ec4-ae45-45c29d583bca" />

Nota: La posición horizontal es arbitraria, si ejecuta t-SNE otra vez o con otro rango de valores, podrían invertirse las posiciones.

1. Distribución general de los embeddings

En la visualización t-SNE se observaron dos conglomerados bien diferenciados:

- A la derecha, las muestras generadas con enable_fusion=False (representadas con círculos).

- A la izquierda, las muestras con enable_fusion=True (representadas con cruces “x”).

Cada grupo presenta los cuatro descriptores de sabor distribuidos de manera reconocible, aunque con distintos grados de dispersión. Esta separación indica que el parámetro enable_fusion ejerce un efecto estructural notable en el espacio de representación, desplazando los embeddings de manera sistemática y alterando su organización interna.



2. Resultados de métricas de agrupamiento

Métrica | Sin fusión (False) | Con fusión (True)
-- | -- | --
Silhouette score | 0.0499 | 0.0714
Distancia intra-cluster (media) | 0.62 | 0.63
Distancia inter-cluster (media) | 0.67 | 0.67
Desplazamiento promedio entre configuraciones | — | 45.36

Aunque los valores del índice de Silhouette son relativamente bajos, el incremento observado al habilitar la fusión (de 0.0499 a 0.0714) sugiere una ligera mejora en la cohesión interna y la separación global de los embeddings. El desplazamiento promedio de 45.35 unidades evidencia que la fusión induce una reconfiguración sustancial del espacio latente.

3. Interpretación conceptual

- Con enable_fusion=False, los embeddings presentan una estructura más discreta y segmentada por descriptor, lo que indica una mayor discriminabilidad intramodal entre sabores.

- Con enable_fusion=True, la representación se torna más continua y homogénea, favoreciendo la integración multimodal entre descriptores textuales y sonoros, aunque a costa de una menor diferenciación explícita entre categorías.

Desde una perspectiva conceptual, el parámetro enable_fusion modula el grado de acoplamiento semántico entre las modalidades. Su activación promueve una codificación más unificada entre texto y audio, mientras que su desactivación conserva mayor independencia entre dominios.

4. Conclusiones

El análisis t-SNE evidencia que:

- enable_fusion=False genera representaciones más estructuradas y separables por descriptor, adecuadas para tareas de clasificación o evaluación de consistencia intramodal.

- enable_fusion=True produce un espacio más cohesivo y semánticamente alineado, favoreciendo la correspondencia entre texto y audio en contextos multimodales.

En el contexto de este proyecto, orientado a la evaluación de la correspondencia entre descriptores de sabor y características acústicas, los resultados sugieren que la configuración con enable_fusion=True es más apropiada, al generar embeddings con mayor integración semántica entre ambas modalidades, condición deseable para un análisis de alineación multimodal robusto.

En síntesis, aunque enable_fusion=True introduce un desplazamiento sustancial en el espacio de embeddings, esto no representa una pérdida de información, sino una reorganización hacia un espacio más unificado entre texto y audio.

En el proyecto centrado en la evaluación de la correspondencia semántico–acústica, esta integración es deseable, ya que favorece la alineación multimodal y la posibilidad de medir coherencia entre descriptores lingüísticos y rasgos sonoros.

El proyecto no busca clasificar sabores (como una tarea intramodal), sino evaluar la correspondencia semántica entre descriptores textuales y sus manifestaciones acústicas. Por tanto, el objetivo no es maximizar la separación entre categorías, sino lograr una alineación coherente y significativa entre las modalidades.

🔸 En este contexto, la opción correcta y más coherente con el propósito del sistema es enable_fusion=True.

#### Análisis del efecto de enable_fusion en los embeddings de texto

Con el fin de evaluar el impacto del parámetro enable_fusion sobre las representaciones semánticas textuales, se aplicó una reducción de dimensionalidad mediante t-distributed Stochastic Neighbor Embedding (t-SNE) a los embeddings asociados a los descriptores de sabor (sweet, salty, bitter, sour).

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/684852cc-97e0-4596-9419-f2e5c5851a94" />

1. Distribución general de los embeddings

La proyección t-SNE muestra una separación espacial clara entre las representaciones con y sin fusión, distribuidas en dos regiones bien definidas:

- En el lado derecho, los embeddings con enable_fusion=False, representados por círculos.

- En el lado izquierdo, los embeddings con enable_fusion=True, representados con cruces “x”.

Dentro de cada región, los descriptores de sabor conforman agrupamientos extremadamente compactos y perfectamente delimitados, lo cual evidencia que el modelo textual distingue de forma nítida las categorías semánticas de sabor. A diferencia de los embeddings de audio que mostraban una integración multimodal más difusa, aquí la estructura es rígidamente separada, lo que sugiere una codificación puramente lingüística.

2. Resultados de métricas de agrupamiento

Métrica | Sin fusión (False) | Con fusión (True)
-- | -- | --
Silhouette score | 1.0000 | 1.0000
Distancia intra-cluster (media) | 0.51 | 0.51
Distancia inter-cluster (media) | 0.63 | 0.63
Desplazamiento promedio entre configuraciones | — | 41.13

Los valores del índice Silhouette alcanzan su máximo posible (1.0), indicando una separación perfecta entre categorías de sabor. La similitud entre las distancias intra e inter confirma una estructura de clusters bien definida y equidistante.

El desplazamiento promedio de 41.13 unidades entre configuraciones refleja que el cambio en enable_fusion produce un desplazamiento global del espacio semántico, sin degradar la coherencia interna de los grupos.

3. Interpretación conceptual

- Sin fusión (enable_fusion=False), los embeddings preservan una estructura puramente lingüística, donde cada descriptor se representa de manera altamente separable y consistente. Esto refleja que el modelo textual opera en un espacio semántico estable, con mínima interferencia de la modalidad acústica.

- Con fusión (enable_fusion=True), aunque la posición global del espacio cambia, los clusters mantienen su forma y cohesión, lo que indica una integración semántica controlada con la información multimodal, sin pérdida de separabilidad.

En contraste con los resultados de audio, aquí la fusión no introduce mezcla entre categorías, sino que conserva la identidad lingüística, desplazando los embeddings de forma coherente hacia un subespacio alineado con el componente acústico.

4. Conclusiones

El análisis t-SNE de los embeddings de texto muestra que:

- Ambos modos (True y False) mantienen una segmentación perfecta de las categorías de sabor.

- La activación de enable_fusion reconfigura el espacio semántico sin alterar la cohesión, manteniendo una separación impecable entre sabores.

- En conjunto con los resultados del modelo de audio, se evidencia que la fusión actúa como un mecanismo de alineación modal, afectando fuertemente el dominio acústico pero preservando la estructura textual.

Por tanto, desde una perspectiva multimodal, enable_fusion=True resulta favorable: integra el significado lingüístico y las propiedades sonoras en un espacio latente común, sin comprometer la semántica textual. Esto es particularmente valioso para tareas de correspondencia texto-audio o análisis de alineación semántica entre modalidades.

### Experimentación con parámetro de do_sample = False

TODO: Daniel.


## Data: Audio Caps

### Verificar la existencia del espacio denso con TSNE

#### Contexto

En esta actividad se trabajó exclusivamente con los embeddings de AudioCaps, un conjunto de datos que contiene descripciones textuales asociadas a fragmentos de audio. El propósito principal fue analizar la estructura latente del espacio de embeddings generado a partir de estos datos, con el fin de identificar patrones semánticos y posibles agrupamientos naturales entre las representaciones vectoriales.

Para ello, se aplicaron técnicas de reducción de dimensionalidad (como t-SNE y PCA) y métodos de agrupamiento (DBSCAN y K-Means) sobre los embeddings, evaluando la coherencia y densidad del espacio a través de métricas como la distancia intra e inter-cluster, el Silhouette Score y el Davies–Bouldin Index.

#### Descripción de los datos

El archivo audio_caps_embeddings.csv contiene una representación vectorial (embedding) para cada descriptor musical o caption del dataset MusicCaps, que se generó empleando el modelo CLAP_Module, que fue previamente entrenado para alinear información texto-audio.
Cada embedding representa el contenido semántico de un descriptor musical en un espacio latente multimodal.

El archivo tiene las columnas:

- text: el descriptor o frase musical (“emphatic drumming”).

- embedding: el vector de características correspondiente (normalizado y de dimensión 512).

#### Objetivo

El objetivo general fue explorar si los embeddings de AudioCaps forman regiones densas y coherentes en el espacio vectorial, lo que permitiría inferir que el modelo captura relaciones semánticas consistentes entre las descripciones textuales y los sonidos que representan. 

#### Resultados

1. Gráfica de Distribución t-SNE de Embeddings de Descriptores Musicales (MusicCaps)

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/6dd6bdef-dfdb-4126-8722-50e87639890f" />

El análisis de t-SNE muestra una gran nube continua, sin fronteras definidas entre regiones, lo que visualmente ya anticipa una estructura semántica difusa y distribuida.

Esto es característico de modelos contrastive multimodales (como CLAP o AudioCLIP), en los cuales los conceptos musicales no se organizan en categorías discretas, sino en un continuum semántico de similitud perceptual.


2. Encontrar el número de clusters "indicado"

- Silhouette

<img width="687" height="499" alt="image" src="https://github.com/user-attachments/assets/c700ac76-580f-4bd5-8985-cf732e72d954" />

El pico visual en la curva de silueta muestra el punto 4 como una buena estructura de clusters.

- DBScan

Indica un total de 32 clusters

- KMeans

Indica un total de 2 clusters.

Análisis

##### DBSCAN

- Detecta 32 clusters, pero con Davies–Bouldin Index alto (3.35) y Silhouette muy bajo (0.0675).

- Esto indica microestructuras densas locales (pequeños grupos de descriptores muy similares), pero sin coherencia global ni separaciones amplias.

- DBSCAN, al ser sensible a densidades, revela islas locales, pero estas no corresponden a categorías semánticas estables, sino a zonas de alta densidad dentro de un espacio esencialmente continuo.

##### Silhouette Method vs Silhouette Method con KMeans

El máximo valor de silueta (≈ 0.11) se da para k = 4, aunque el mejor puntaje global se ubica en k = 2 (0.1163).

Estos valores son bajos pero positivos, lo que implica:

- Cierta coherencia local (los puntos dentro de un grupo son algo similares entre sí),

- Pero superposición significativa entre clusters (espacio continuo y suavemente transicionado).

El embedding de MusicCaps parece organizarse en torno a un gradiente semántico principal, más que a clusters discretos.

Gráfica 

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/de7ea763-54f9-4d5d-8dc1-af767dd90e43" />

El “mejor número de clusters = 2” (según Silhouette)

Esto no significa que existan dos categorías semánticas reales, sino que el modelo encuentra una única partición global débilmente separable.

- El valor de Silhouette ≈ 0.11 sugiere ligera estructura binaria, pero muy difusa.

- Posiblemente una división entre descriptores de alta energía (instrumentales, dinámicos) vs baja energía (suaves, ambientales), o algún otro eje latente dominante.


3. Métricas para evaluar la calidad del espacio de embeddings

**Distancias intra/inter-cluster**

El espacio es continuo y denso, no discreto

El hecho de que:

- La distancia inter-cluster (0.0147) sea menor que la intra-cluster (0.0232)

- Y que la relación inter/intra < 1 (0.633)

Indica que los clusters se solapan fuertemente.

No hay fronteras netas, sino una nube semántica continua, donde los embeddings de distintos tipos de descriptores o sonidos transicionan suavemente entre sí.

Los valores intra-cluster por cluster son muy similares (≈ 0.022–0.025),
lo que significa que los grupos identificados tienen distribuciones de densidad equivalentes, sin un cluster “ruidoso” o dominante.


#### Desempeño enable_fusion = False

El embedding de MusicCaps (sin fusión) refleja un espacio semántico denso, continuo y no categórico, donde:

- No hay clases discretas o separaciones claras.

- La estructura refleja gradientes semánticos, más que fronteras de clasificación.

- Los descriptores están organizados de forma auto-consistente y contextual, ideal para tareas de búsqueda semántica, recuperación y alineación texto-audio,
pero no para clasificación supervisada o clustering rígido.


#### ¿Se puede descartar que hay un espacio denso en los embeddings?

No, no se puede descartar la existencia de un espacio denso en los embeddings. Los resultados obtenidos en particular, la baja separación entre clusters (distancia inter-cluster media de 0.0147 frente a una intra-cluster de 0.0232) y la relación inter/intra menor que uno (0.633) indican que los puntos del espacio latente se encuentran fuertemente solapados, sin fronteras claras entre grupos. 

Además, el valor moderadamente bajo del coeficiente de silueta y la identificación de solo dos clusters óptimos sugieren que la estructura del espacio es más continua que discreta, con una distribución de embeddings concentrada en una región densa donde las transiciones semánticas son graduales. En conjunto, estas evidencias respaldan la presencia de un **subespacio denso** en la representación de los embeddings.

# Experimentación de densidad de texto a texto en embeddings.

## ¿Qué se hizo?

- Variantes de modelo: probamos CLAP Default vs pesos espcializados, y fusion on/off.
- Transformaciones del espacio: raw, L2 y ABTT (p=1 y p=3), donde ABTT “limpia” direcciones dominantes de los embeddings.
- Forma de comparar: evaluamos cosine y dot (producto punto).
- Evaluación: medimos separación entre resultados, equilibrio del espacio (coseno medio aleatorio), colapso direccional (EVR₁) y repetición de documentos (hubness).

## ¿Cuáles fueron los resultados?

En los resultados se observa que las configuraciones con embeddings por defecto lograron los valores más altos de separación entre consultas y documentos. Esto indica que el modelo consiguió distinguir de forma efectiva los fragmentos más relevantes en comparación con los menos relacionados, mostrando una buena capacidad de discriminación dentro del espacio de búsqueda.

Al aplicar técnicas de normalización más avanzadas, como ABTT, el modelo mejoró la estabilidad de las representaciones y redujo ligeramente la dependencia de ciertos patrones repetitivos. En particular, las combinaciones con activación de fusión y normalización ABTT demostraron un mejor balance entre precisión y diversidad, evidenciando un espacio más equilibrado y menos redundante.

El mejor resultado correspondió a la configuración default_fusion_on con ABTT3 y similitud coseno, que alcanzó el valor de hubness más bajo. Esto significa que disminuyó la aparición constante de los mismos documentos en los primeros lugares, logrando una distribución más variada y representativa en los resultados. En conjunto, este enfoque ofrece un rendimiento sólido y un comportamiento más estable para extenderlo con etapas de re-ranking o evaluación final.

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/993661ee-b0a4-437d-94ef-cfbd1d6d6f4c" />

1. ´delta_k´: Mide la diferencia promedio entre el primer resultado y el décimo más similar (top-k separation). 

- Cuanto mayor, mejor. Indica que el modelo distingue bien los resultados más relevantes de los menos. 
- En la tabla, los mejores valores (~0.10–0.11) significan mejor discriminación.

2. ´hubness_gini´: Mide qué tanto se repiten los mismos documentos en los top-k de distintas queries.

- Cuanto menor, mejor (menos repetición).
- Aquí casi todos están cerca de 0.98–0.99, lo que indica poca diversidad (los mismos docs aparecen mucho).

3. ´cosine_mean_random_docs´: Mide la similitud promedio entre documentos aleatorios.

- Cuanto más cercano a 0, mejor, porque indica un espacio isotrópico y equilibrado.
- En los mejores casos (≈0.0015–0.0027) el espacio está bien distribuido; en malos (≈0.99) está colapsado.


4. ´pca_evr1_docs´: Indica cuánto del espacio está concentrado en la primera componente principal (colapso direccional).

- Cuanto menor, mejor (menos colapso, más variedad).
- Los buenos están en torno a 0.05–0.09, los malos pasan de 0.11.

5. ´win_score´: Cuenta cuántas métricas mejoran frente al baseline.

- Un 3 indica una configuración que mejora en casi todo.
