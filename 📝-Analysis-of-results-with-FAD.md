# Analysis of results with FAD

## Fréchet Audio Distance (FAD)

[El artículo de Kilgour, Zuluaga, Roblek y Sharifi (2019) propone la Fréchet Audio Distance (FAD)](https://www.isca-archive.org/interspeech_2019/kilgour19_interspeech.pdf), una métrica de evaluación novedosa y libre de referencia diseñada para medir la calidad percibida de la música generada o mejorada por algoritmos de machine learning, especialmente en tareas de mejora (enhancement) musical.

FAD compara las estadísticas de embeddings de un conjunto de audio de salida (generado o mejorado) con las estadísticas de embeddings de un gran conjunto de música limpia y de referencia. 

La distancia Fréchet mide la similitud entre las distribuciones multivariadas de los embeddings. Cuanto más baja sea la puntuación FAD, más similar es la música generada a la música limpia de referencia en términos de calidad percibida.

### Fórmula

La fórmula mide la distancia entre las dos distribuciones gaussianas multivariadas, teniendo en cuenta tanto las diferencias en la media como las diferencias en la covarianza. Un valor de $F$ más bajo indica una mayor similitud entre la música generada y la música limpia de referencia1313.

$$F = ||\mu_e - \mu_r||^2 + \text{tr}(\Sigma_e + \Sigma_r - 2\sqrt{\Sigma_e \Sigma_r})$$

Donde:

- $\mu_{e}$ y $\mu_{r}$ son los vectores de media de los embeddings de los conjuntos de evaluación y referencia, respectivamente.
- $\Sigma_{e}$ y $\Sigma_{r}$ son las matrices de covarianza de los embeddings de los conjuntos de evaluación y referencia.
- $||\mu_{e} - \mu_{r}||^{2}$ representa la distancia al cuadrado entre las medias, capturando la diferencia en la posición central de las dos distribuciones en el espacio de embeddings.
- $tr(\Sigma_{e} + \Sigma_{r} - 2\sqrt{\Sigma_{e}\Sigma_{r}})$ involucra la traza (suma de los elementos diagonales) y las matrices de covarianza, lo que mide la diferencia en la estructura o varianza de las dos distribuciones.

### Los umbrales adecuados para poder interpretar los resultados obtenidos con esa métrica

El artículo no define umbrales absolutos generales (cut-offs) para la interpretación de los resultados FAD, ya que la métrica está diseñada para comparar la calidad de diferentes algoritmos o configuraciones de un modelo.

El estudio establece un punto de referencia clave en sus experimentos:

- Referencia del Audio Limpio: El puntaje FAD calculado sobre el audio limpio (no distorsionado) fue de 0.2. Las puntuaciones FAD para distorsiones apenas detectables oscilaron entre 0.2 y 0.3.

- Interpretación Relativa: La interpretación se basa en la tendencia: se espera que, para una función de distorsión dada, las configuraciones que distorsionan más el audio tengan una puntuación FAD más alta.

Los resultados de FAD se interpretan de forma relativa, se utiliza una puntuación base (o la puntuación FAD de una línea base/modelo de control) para determinar cuánto mejor o peor es una nueva configuración. Las puntuaciones más cercanas a cero (o al FAD del audio limpio, 0.2) indican una mayor calidad percibida.

## Análisis de resultados

###  1. FAD General: Prompt vs. Reprompt

La distancia FAD entre los audios generados con el prompt original (audios_without_reprompt) y los audios generados con la estrategia de reprompting (audios_with_reprompt) es de 0.1264. Este valor, al ser inferior al umbral de audio limpio (0.2), indica una **alta similitud perceptual** entre los dos conjuntos de audios. Esto sugiere que las diferencias introducidas por el proceso de reprompting fueron mínimas en términos de las características de audio subyacentes. En otras palabras, la manipulación de la estructura textual del prompt no alteró drásticamente la distribución sónica global de los audios generados. 

Por lo tanto:

- El reprompting produce audios cuyo espacio de embeddings está muy cerca del de los audios originales.

- La transformación introducida por el reprompting no altera significativamente la estructura estadística del audio.

- Los embeddings de CLAP para ambos conjuntos se solapan bien, lo que indica una buena preservación del estilo/acústica global.

Conclusión: El reprompting no distorsiona ni cambia demasiado el perfil general del audio, más bien actúa como una refinación suave, conservando propiedades globales del sonido.

### 2. FAD General: Spanio vs. Reprompt

La distancia FAD entre los audios base (audios_spanio) y los audios reprompted es de 0.4397. Este puntaje es significativamente más alto que el puntaje Prompt vs. Reprompt. Un FAD de 0.4397 indica una distancia perceptual notable entre los audios de la línea base de Spanio y los audios obtenidos con el reprompting. La ingeniería de prompts (reprompting) fue efectiva para forzar la generación de audios con características sónicas fundamentalmente distintas a las del conjunto de audio de la línea base (Spanio). Este hallazgo es crucial, ya que aísla la influencia de la entrada textual como el principal motor de las diferencias percibidas en la salida del modelo. 

### 3. Puntajes FAD por Sabor (Spanio vs Reprompted)

Categoría | FAD | Interpretación
-- | -- | --
Sweet | 0.5893 | Distancia alta, indicando una diferencia marcada respecto a la línea base.
Bitter | 0.7034 | Máxima distancia, sugiriendo la mayor divergencia sónica respecto a la línea base.
Salty | 0.5969 | Distancia alta, con una diferencia sónica significativa.
Sour | 0.5381 | Distancia más baja, indicando la mayor similitud con la línea base.

La tendencia observada en los puntajes FAD por sabor revela una divergencia significativa entre la distribución sónica de los audios reprompted y los audios base de Spanio para todas las categorías.

- Amargo (Bitter): Con un FAD de 0.7034, este sabor presentó la mayor distancia perceptual con respecto al conjunto de audio de la línea base. Esto implica que la estrategia de reprompting fue más eficiente y poderosa al invocar las características sónicas asociadas al amargor (como puede ser un tono bajo, instrumentación de trombón o música negativa) que el modelo base.

- Salado (Salty) y Dulce (Sweet): Estos sabores mostraron distancias FAD elevadas (0.5969 y 0.5893, respectivamente), indicando que la nueva estrategia de prompting indujo una diferenciación sónica robusta respecto a la línea base para estas categorías, validando la influencia del prompting en la generación de características asociadas (consonancia, legato para dulce, y staccato, tono medio para salado).

- Acidez (Sour): Aunque el puntaje 0.5381 sigue siendo alto, representa la menor divergencia sónica entre los sabores evaluados. Esto sugiere que, o bien el perfil de acidez del conjunto base de Spanio era intrínsecamente similar al perfil generado por el reprompting, o que el prompting fue marginalmente menos efectivo para manipular las características acústicas asociadas a la acidez (como tono alto, disonancia) en comparación con los otros sabores.

## Sección de resultados para el paper

El análisis de la Distancia de Audio Fréchet (FAD) se empleó para cuantificar la distancia perceptual y la calidad sónica de los audios generados, utilizando la métrica que ha demostrado correlacionar mejor con la percepción humana en tareas de evaluación de audio. Un puntaje FAD inferior indica una mayor similitud perceptual entre los conjuntos de audio comparados **Kilgour, Zuluaga, Roblek y Sharifi (2019)**.

Comparación de Conjuntos de Audio | FAD Score | Interpretación
-- | -- | --
Prompt vs. Reprompt | 0.1264 | Alta similitud sónica, el reprompting actúa como refinación.
Spanio vs. Reprompt | 0.4397 | Divergencia significativa, la ingeniería de prompts altera el perfil sónico respecto a la línea base.

La comparación entre los audios generados con el prompt original y aquellos obtenidos mediante la estrategia de refinamiento obtuvo un FAD de 0.1264. Este valor es notablemente inferior al umbral de 0.2 establecido para el audio limpio en la literatura de FAD, lo que indica una alta similitud perceptual entre ambos conjuntos de audio. Este hallazgo sugiere que la manipulación de la estructura textual no introdujo distorsiones significativas ni alteró drásticamente la estructura estadística de las características de audio subyacentes. El proceso de reprompting actúa como una refinación suave, conservando las propiedades acústicas y el estilo global del sonido.

Por otra parte, el FAD calculado entre los audios de la línea base de Spanio y el conjunto refinado con reprompting es de 0.4397. Este puntaje es significativamente alto y superior al 0.2, lo que evidencia una distancia perceptual notable entre la distribución sónica de la línea base y la obtenida con la nueva estrategia de prompting. Dado que la diferencia entre el prompt original y el reprompt es mínima (FAD 0.126), este alto FAD de 0.4397 aísla la influencia de la ingeniería de prompts (la estructura textual) como el principal motor de las diferencias percibidas en la salida del modelo. El reprompting fue efectivo para forzar al modelo a explorar un espacio de embeddings distinto a la línea base, generando características sónicas fundamentalmente divergentes.

Categoría | FAD Score (Spanio vs. Reprompt) | Interpretación del Efecto de Prompting
-- | -- | --
Amargo (bitter) | 0.7034 | Máxima Divergencia Perceptual. El reprompting fue más eficiente para alterar el perfil sónico del amargor respecto a la línea base.
Salado (salty) | 0.5969 | Divergencia Elevada. Indica una diferenciación sónica robusta.
Dulce (sweet) | 0.5893 | Divergencia Elevada. Indica una diferenciación sónica robusta.
Ácido (sour) | 0.5381 | Mínima Divergencia Perceptual. El reprompting resultó marginalmente menos efectivo que en otras categorías.

La jerarquía de los puntajes FAD revela que el sabor amargo presentó la mayor distancia perceptual (0.7034) respecto a la línea base. Este resultado implica que la estrategia de reprompting fue más eficiente y poderosa al invocar las características sónicas asociadas al amargor (como tono bajo, instrumentación de trombón o música negativa), validando la capacidad de la entrada textual para manipular este perfil crossmodal. Tanto el salado (0.5969) como el dulce (0.5893) mantuvieron distancias FAD elevadas, confirmando que el prompting indujo una diferenciación sónica robusta para características conocidas (consonancia y legato para dulce y staccato y tono medio para salado). Finalmente, la acidez con un FAD de 0.5381, presentó la menor divergencia. Si bien el puntaje indica una alteración sónica significativa, sugiere que el reprompting fue marginalmente menos efectivo para manipular las características acústicas asociadas a la acidez (como tono alto o disonancia) en comparación con los otros sabores.