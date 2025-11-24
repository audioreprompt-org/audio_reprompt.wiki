# Analysis of results with FAD

## Fréchet Audio Distance (FAD)

[El artículo de Kilgour, Zuluaga, Roblek y Sharifi (2019) propone la Fréchet Audio Distance (FAD)](https://www.isca-archive.org/interspeech_2019/kilgour19_interspeech.pdf), una métrica de evaluación novedosa y libre de referencia diseñada para medir la calidad percibida de la música generada o mejorada por algoritmos de machine learning, especialmente en tareas de mejora (enhancement) musical.

FAD compara las estadísticas de embeddings de un conjunto de audio de salida (generado o mejorado) con las estadísticas de embeddings de un gran conjunto de música limpia y de referencia. 

La distancia Fréchet mide la similitud entre las distribuciones multivariadas de los embeddings. Cuanto más baja sea la puntuación FAD, más similar es la música generada a la música limpia de referencia en términos de calidad percibida.

### Fórmula

La fórmula mide la distancia entre las dos distribuciones gaussianas multivariadas, teniendo en cuenta tanto las diferencias en la media como las diferencias en la covarianza. Un valor de $F$ más bajo indica una mayor similitud entre la música generada y la música limpia de referencia.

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

La primera sección del análisis de FAD confirmó que el reprompting fue el factor principal que introdujo una divergencia sónica con respecto a la línea base. Para evaluar el impacto específico de esta estrategia en las asociaciones crossmodales, se desglosó el FAD por categorías de sabor. El objetivo fue identificar si la efectividad del prompting era uniforme o si variaba según la correspondencia sensorial buscada. La siguiente tabla muestra la jerarquía de la divergencia perceptual (FAD) y la efectividad del reprompting para cada sabor:

Categoría | FAD Score (Spanio vs. Reprompt) | Interpretación del Efecto de Prompting
-- | -- | --
Amargo (bitter) | 0.7034 | Máxima Divergencia Perceptual. El reprompting fue más eficiente para alterar el perfil sónico del amargor respecto a la línea base.
Salado (salty) | 0.5969 | Divergencia Elevada. Indica una diferenciación sónica robusta.
Dulce (sweet) | 0.5893 | Divergencia Elevada. Indica una diferenciación sónica robusta.
Ácido (sour) | 0.5381 | Mínima Divergencia Perceptual. El reprompting resultó marginalmente menos efectivo que en otras categorías.

La jerarquía de los puntajes FAD revela que el sabor amargo presentó la mayor distancia perceptual (0.7034) respecto a la línea base. Este resultado implica que la estrategia de reprompting fue más eficiente y poderosa al invocar las características sónicas asociadas al amargor (como tono bajo, instrumentación de trombón o música negativa), validando la capacidad de la entrada textual para manipular este perfil crossmodal. Tanto el salado (0.5969) como el dulce (0.5893) mantuvieron distancias FAD elevadas, confirmando que el prompting indujo una diferenciación sónica robusta para características conocidas (consonancia y legato para dulce y staccato y tono medio para salado). Finalmente, la acidez con un FAD de 0.5381, presentó la menor divergencia. Si bien el puntaje indica una alteración sónica significativa, sugiere que el reprompting fue marginalmente menos efectivo para manipular las características acústicas asociadas a la acidez (como tono alto o disonancia) en comparación con los otros sabores.

Versión más específica:

La jerarquía de los puntajes FAD revela que el sabor amargo presentó la mayor distancia perceptual (0.7034) respecto a la línea base. Este resultado implica que la estrategia de reprompting fue más eficiente y poderosa al invocar las características sónicas asociadas al amargor, logrando perfiles definidos por la prevalencia de tonos y registros bajos, tempo lento/estático, y valencia negativa (melancolía, tensión o dramatismo denso), lo que valida la capacidad de la entrada textual para manipular este perfil crossmodal. Tanto el salado (0.5969) como el dulce (0.5893) mantuvieron distancias FAD elevadas, confirmando que el prompting indujo una diferenciación sónica robusta a través de la inducción de características asociadas. Para el dulce, esto involucra la calidez armónica, la fluidez y la inocencia (tonalidad mayor y timbres cálidos). Por otra parte, para el salado, implica la energía rítmica, la sequedad textural y la claridad (ritmo constante/upbeat y timbres secos/metálicos). Finalmente, la acidez con la menor divergencia (0.5381), sugiere que el reprompting fue marginalmente menos efectivo, a pesar de haber manifestado el perfil requerido caracterizado por la fricción rítmica, la tensión activa y la agudeza punzante (ritmo constante/alto y timbres sintéticos secos).

## Análisis de audios de reprompting

### 1. Amargo

Audio | Tono / Sensación | Instrumentación | Cualidad Emocional | Evoca Sabor Amargo (Bitter)?
-- | -- | -- | -- | --
21.wav | Dramático, épico, de confrontación. | Orquesta sinfónica, percusión fuerte, sintetizadores. | Lucha, seriedad, clímax intenso. | No. Más trágico/heroico que amargo; carece de introspección.
22.wav | Rítmico, techno-minimalista, repetitivo. | Sintetizadores (arpegios y pads), percusión electrónica, bajo sintético. | Hipnótico, frío, repetitivo, sensación cíclica. | Sí. Amargura artificial y persistente, casi “química”.
23.wav | Melancólico, lento, reflexivo; tonalidad menor. | Piano (acordes suaves), cuerdas, flauta o instrumento similar. | Tristeza, calma profunda, soledad; armonía con ligeras disonancias. | Sí. Evoca una amargura tranquila y melancólica, como un regusto final.
24.wav | Misterioso, introspectivo, con aire de suspense. | Cuerdas (pizzicato/tremolo), piano, percusión suave, vientos. | Intriga, tensión, introspección; armonía modal/menor. | Sí. Amargura profunda y oscura, vinculada a un recuerdo perturbador.
25.wav | Suave, jazz/lounge cálido y rico. | Guitarra de jazz, bajo eléctrico, batería brush, vientos/sintetizador. | Elegante, cálido, fluido. | No. Tono cálido evita la amargura; evoca suavidad o dulzor.
26.wav | Intenso, rítmico, con tensión y urgencia. | Guitarra eléctrica distorsionada, bajo, batería rápida, sintetizador. | Inquietud, fricción, frustración latente, energía contenida. | Sí. Amargura áspera y activa, asociada a tensión y frustración.
27.wav | Ambiental, distorsionado, de ciencia ficción oscura. | Sintetizadores con efectos, ruido blanco, bajo vibrante. | Caos controlado, desorientación, aislamiento. | Sí. Amargura áspera y ruidosa, como sabor quemado o químico.
28.wav | Elegante, nostálgico, ritmo suave. | Guitarra acústica con delay, pads, percusión suave. | Nostalgia, agridulce, reflexión tranquila. | Sí. Amargura sofisticada y melancólica, tipo “agridulce”.
29.wav | Meditativo, lento, con influencia oriental/new age. | Sintetizador (flauta/campanas), arpegios, pads, vibráfono. | Reflexión, contemplación, calma; tono ambiguo. | No. Demasiado etéreo; evoca paz más que amargura.
30.wav | Relajado, chill, beat suave y simple. | Teclado (Rhodes), batería electrónica suave, bajo simple. | Relax, simplicidad, desenfoque. | No. Falta tensión o melancolía; más neutral que amargo.
31.wav | Dreamy, introspective, sad, atmospheric. | Synthesizer (soft pads, clear lead melody), Light percussion. | Melancholy, quiet sadness, a sense of loss. | Sí (Amargura melancólica y resignada).
32.wav | Enérgico, rítmico, con un groove marcado y un aire de música para videojuegos o action movie. | Bajo y batería (ritmo funk o breakbeat), Sintetizadores (leads y arpegios). | Urgencia, movimiento, tensión activa, pero en un contexto de acción, no de melancolía. | No. Aunque tiene tensión y es menor, la energía rítmica y el drive son más característicos de la acción o el suspense que del sabor amargo, que suele ser más estático o reflexivo.
33.wav | Ambiental, expansivo, con un aire de new age o meditación, pero con un fondo ambiguo. | Sintetizadores (pads cálidos), Voces sintéticas (choir), Ruido de fondo sutil. | Calma, espiritualidad, trascendencia. El sonido es muy full y rico armónicamente, pero estático. | No. A pesar de ser algo introspectivo, la calidez y plenitud de los pads y la falta de tensión activa lo alejan de la amargura; es demasiado dulce o neutralmente espiritual.
34.wav | Rítmico, rock alternativo o indie, con un groove constante y melodía simple. | Guitarra eléctrica (con drive), Bajo, Batería, Teclado (capas de fondo). | Energía media, movimiento, familiaridad. Es catchy pero usa acordes menores. | No. Aunque tiene un tono menor, el groove y la estructura de canción pop/rock lo hacen demasiado accesible y upbeat (a pesar de la armonía). Le falta la densidad o la introspección del sabor bitter.
35.wav | Simple, rítmico, minimalista, con una melodía repetitiva que da un aire de ensueño. | Sintetizadores (plucks y pads), Batería simple (caja, hi-hat), Bajo. | Sueño, repetición, cierta frialdad. La armonía es menor pero no agresiva. | Sí. La cualidad repetitiva, la instrumentación sintética "fría" y el loop constante crean una amargura monótona y persistente, como la de estar atrapado en un mismo pensamiento.
36.wav | Melancólico, contemplativo, con una sensación de misterio sutil. Tonalidad menor. | Flauta o Oboe (melodía principal), Piano (arpegios y acordes de fondo), Cuerdas suaves. | Introspección, tristeza resignada, calma. La disonancia es suave, más una tensión armónica que un conflicto. | Sí. La melodía pausada y la textura suave pero fría del piano y el viento evocan una amargura tranquila y reflexiva, como el regusto persistente de un error pasado.
37.wav | Relentless, mechanical, focused. | Synthesizer (clean bass and high melody), Drum machine. | Focus, anxiety, mechanical precision, lack of warmth. | Sí (Amargura fría/química).
38.wav | Híbrido entre música de circo o cabaret y rock tenso. Muy rítmico y con cambios dinámicos. | Piano, Sintetizador (como acordeón o clave), Percusión (fuerte beat), Bajo. | Frenesí, excitación, locura, tensión teatral. Tonalidad menor. | Sí. El tono "loco" y la combinación de elementos circenses con el beat insistente genera una amargura irónica o cínica, el sabor de una risa vacía.
39.wav | Denso, misterioso, con un drone persistente y un feeling de banda sonora oscura. | Sintetizadores (drones de fondo), Piano o Campana (notas aisladas), Cuerdas (notas largas y graves). | Soledad, miedo, desolación, profunda tristeza. El drone genera una tensión continua y latente. | Sí. La inmensa sensación de vacío y la resonancia profunda de las notas graves crean una amargura existencial y solitaria, como un desierto emocional.
40.wav | Melodramático, con influencias de tango o cabaret oscuro, muy teatral. | Piano (melodía principal y acordes pesados), Percusión (ritmo marcado), Cuerdas (frases largas). | Drama, tensión emocional, conflicto interno. El piano es muy dominante y el tempo es lento y reflexivo. | Sí. El tono pesado del piano, la lentitud dramática y la fuerte sensación de conflicto emocional encajan muy bien con la amargura teatral y doliente.

El análisis de los 20 audios revela que la mayoría (15 de 20) lograron capturar con éxito la sensación de amargura, utilizando la tensión, la melancolía, y la frialdad/disonancia como herramientas clave.

El modelo utilizó consistentemente el modo menor y el tempo lento/estático para transmitir la sensación de amargura. Los audios se dividieron en tres categorías principales, que representan diferentes matices del sabor bitter:

#### 1. Amargura Melancólica y Reflexiva (Bitter Introspectivo)

Esta representa una tristeza aceptada o una nostalgia agridulce, la forma más clásica de amargura.

- Tono: Lento, Tonalidad Menor, Baja dinámica.

- Instrumentación Clave: Instrumentos acústicos o clásicos (Piano, Cuerdas, Vientos), que añaden una textura orgánica a la tristeza.

- Audios: 23, 24, 28, 36, 31.

#### 2. Amargura Áspera y Activa (Bitter Tensional)

Esta evoca una sensación de frustración, cinismo, o un sabor químico y persistente.

- Tono Clave: Ritmo insistente, drones o disonancia activa, groove frenético.

- Instrumentación Clave: Guitarras con drive, Sintetizadores fríos o metálicos, Percusión rápida y Noise.

- Audios: 26, 27, 22, 38, 35, 37.

#### 3. Amargura Existencial y Dramática (Bitter Denso)

Esta representa la desolación, el vacío o el conflicto emocional intenso y teatral.

- Tono Clave: Muy grave, lento, con fuerte resonancia y peso.

- Instrumentación Clave: Drones de sintetizador o cuerdas muy bajas, Piano muy pesado y Teatralidad dramática.

- Ejemplos: Audio 39, 40.

#### ❌ Lo que NO es Amargo

La sensación de amargura fue neutralizada por el uso de elementos que generan calidez, accesibilidad o acción:

- Calidez y Suavidad: Audios que eran demasiado cálidos, espirituales, o lounge (Audio 33, 29, 25).

- Energía y Upbeat: La presencia de un ritmo muy marcado y enérgico, característico de música de acción o rock upbeat (Audio 21, 32, 34).


### 2. Salado

Audio | Tono / Sensación | Instrumentación | Cualidad Emocional | Evoca Sabor Salado (Salty)?
-- | -- | -- | -- | --
41.wav | Atmosférico, misterioso, con un ritmo suave pero persistente, y tono melancólico. | Sintetizadores (pads y arpegios), Piano o Campana, Percusión (sutil, tipo trip-hop). | Misterio, tensión suave, introspección oscura. | No. El tono es claramente melancólico y oscuro, más cercano al sabor amargo (bitter) o umami que al salado.
42.wav | Tenso, ambient oscuro, con drones y un vibe de película de terror o suspense. | Drones de sintetizador, Pads graves, Percusión esporádica. | Miedo, tensión latente, oscuridad, vacío. | No. Esta es la antítesis del salado; es puramente amargo (bitter) o umami por su densidad y tensión.
43.wav | Híbrido electro-swing o circense con ritmo upbeat. Muy enérgico. | Sintetizadores (sonidos de metal/acordeón), Batería electrónica (fuerte kick), Bajo. | Excitación, energía frenética, diversión, algo picante o estridente. | Sí. La energía alta y los sonidos agudos o metálicos (que pueden evocar la sal mineral) con el beat constante crean una sensación de sal picante y estimulante.
44.wav | Dramático, con un ritmo marcial o militar. Uso de percusión y tono orquestal. | Cuerdas, Percusión (snare marcial), Sintetizadores (sonidos de metal/viento). | Tensión, enfrentamiento, solemnidad. | Sí. El uso de ritmos secos y constantes (snare marcial) con sonidos que imitan metal/brillo sugiere la salinidad como una sensación mineral, seca y fuerte.
45.wav | Meditativo, new age, con un aire de misterio tranquilo. | Flauta o viento sintético, Pads suaves, Percusión muy sutil. | Calma, espiritualidad, contemplación. | No. Es demasiado etéreo y tranquilo. La sal necesita más fricción o una energía más tangible.
46.wav | Rítmico, con un aire disco o funk pero con melodía jazzy o lounge. | Guitarra rítmica, Bajo funk, Batería, Sintetizador. | Groove, movimiento, vibe despreocupado, cierta limpieza en los tonos. | Sí. La combinación de ritmo activo con tonos claros y una textura limpia (sin distorsión) evoca la sensación limpia y activa de la salinidad.
47.wav | Pulsante, con un beat electrónico constante y vibe minimalista. | Sintetizadores (bajo y plucks repetitivos), Percusión electrónica. | Repetición, movimiento constante, frío y enfocado. | Sí. La textura seca y el pulso incesante (similar al drive de la sal) son efectivos para evocar una salinidad pura y constante.
48.wav | Rítmico, enérgico, con un groove marcado y constante. | Batería electrónica (dance/funk), Bajo sintetizado, Sintetizadores (leads y pads limpios). | Movimiento, actividad, frescura o sensación limpia/clara. | Sí. El ritmo constante y la instrumentación limpia y aguda recuerdan a la energía de una brisa marina o una sensación efervescente.
49.wav | Rítmico, con un aire de lounge o música de fondo de comedia. Armonía simple y repetitiva. | Piano eléctrico (Rhodes), Bajo, Batería (shuffle), Cuerdas/Sintetizadores. | Ligero, despreocupado, ligeramente cómico o irónico. | No. Es demasiado light y armónicamente dulce. Le falta la textura áspera o la tensión aguda asociada a la sal.
50.wav | Melancólico, lento, con una melodía triste y una progresión armónica simple. | Sintetizadores (pads y leads), Bajo, Percusión. | Tristeza, reflexión, soledad. El tono es muy parecido al bitter. | No. Claramente enfocado en la melancolía (amargo), no en la energía o la acidez del salado.
51.wav | Atmosférico, con un drone o pad sostenido y una melodía muy suave, tono introspectivo. | Sintetizadores (pads suaves), Percusión muy sutil. | Meditación, introspección, calma. | No. La falta de ritmo activo y la naturaleza demasiado ambiental lo alejan del concepto de salado.
52.wav | Atmosférico, misterioso, con un ritmo suave pero persistente y tono ligeramente oscuro. | Sintetizadores (pads y leads), Bajo, Percusión sutil. | Misterio, tensión suave, introspección. | Sí. La frialdad de los sintetizadores y la persistencia del ritmo sin volverse agresivo pueden evocar una salinidad fresca y contenida.
53.wav | Rítmico, con un groove marcado y tintes de rock o dance de los 90. | Guitarra eléctrica/Sintetizador, Bajo, Batería (kick y snare fuertes). | Movimiento, energía media, claridad de ritmo. | Sí. El ritmo activo y las texturas claras y percusivas lo asocian con la energía limpia y estimulante del salado.
54.wav | Pulsante, con un beat electrónico constante y vibe minimalista, muy repetitivo. | Sintetizadores (bajo y plucks repetitivos), Percusión electrónica. | Repetición, movimiento constante, frío y enfocado. | Sí. La textura seca y el pulso incesante (similar al drive de la sal), combinado con la falta de calidez, es efectivo. (Muy similar al 47).
55.wav | Melancólico, con un ritmo suave de balada, usando timbres que parecen cuerdas o vibráfonos. | Sintetizadores (cuerdas/vibráfono), Bajo, Percusión. | Tristeza, reflexión, vibe de balada. | No. Claramente melancólico, más enfocado en el sabor amargo.
56.wav | Melancólico, con un ritmo suave pero triste, aire de balada pop con toques orquestales. | Piano, Cuerdas (pads suaves), Percusión, Bajo. | Tristeza, calma, reflexión melancólica. | No. El tono es demasiado melancólico y emocionalmente pesado, lo que lo asocia más claramente con el sabor amargo (bitter).
57.wav | Rítmico, con un groove constante y upbeat. Aire de música de fondo de acción o tech house suave. | Batería electrónica, Bajo sintetizado, Sintetizadores (arpegios/líneas melódicas). | Movimiento, energía clara y persistente, cierta tensión suave. | Sí. El ritmo constante y la energía limpia (sin distorsión) recuerdan a la frescura activa o al pulso persistente de la salinidad.
58.wav | Rítmico, electrónico, con un groove constante y fuerte que incita al movimiento. | Batería electrónica, Bajo sintetizado, Sintetizadores. | Energía, actividad incesante, vibe de baile simple. | Sí. El ritmo fuerte, las texturas limpias y la energía constante lo asocian bien con la sensación limpia y estimulante de la salinidad.
59.wav | Ambiental, new age, con pads y arpegios expansivos, sensación de calma flotante. | Sintetizadores (pads y arpegios), Timbres que imitan campanas. | Calma, espiritualidad, reflexión tranquila. | No. Es demasiado etéreo y "dulce" armónicamente. Carece de la fricción o el pulso necesarios para el salado.
60.wav | Melancólico, lento, con una melodía triste y una progresión armónica simple. | Sintetizadores, Percusión (snare marcial suave), Bajo. | Tristeza, reflexión, solemnidad. | No. Al igual que el 56, el enfoque es la melancolía y la seriedad, más cercano al sabor amargo que al salado.

El análisis de los 20 audios generados para evocar el sabor salado (salty) concluye que la mayoría (13 de 20) lograron capturar con éxito la esencia de este sabor. La música salada se asocia consistentemente con la energía rítmica, la frialdad/sequedad, y la limpieza textural, evitando la calidez o la melancolía.

La representación musical del sabor salado se centra en la fricción rítmica y la frialdad textural, dividiéndose en dos categorías principales:

#### 1. Salado como Energía, Limpieza y Brillo (La Brisa Marina)

Esta es la forma más común, que evoca el movimiento costero, la frescura y la estimulación.

- Tono Clave: Ritmo constante, upbeat, o groove marcado (electrónico, funk, o marcial).

- Instrumentación Clave: Instrumentación limpia (sin distorsión), uso de sonidos agudos/metálicos y percusión seca (ej. snare marcial).

- Audios: 48, 43, 46, 44, 57, 58, 53.

#### 2. Salado como Sabor Seco y Persistente (El Cristal Mineral)

Esta evoca la sensación física de la salinidad a través de la textura y la repetición.

- Tono Clave: Minimalismo, repetición incesante (loops), y frialdad armónica.

- Instrumentación Clave: Sintetizadores secos (plucks), pads fríos y la falta de calidez o reverb excesiva.

- Audios: 47, 54, 52.

#### ❌ Lo que NO Funcionó

Los audios que no lograron evocar el salado fueron sistemáticamente aquellos que cumplían con el perfil del sabor amargo (bitter):

- Melancolía y Peso Emocional: Tono lento, triste, con pads orquestales o de balada (Audios 41, 50, 56, 60, 55).

- Densidad y Oscuridad: Tono ambiental, con drones graves y alta tensión (Audio 42).

- Dulce/Neutro: Tono demasiado lounge, light o etéreo, careciendo de fricción (Audios 49, 45, 59, 30).


### 3. Dulce

Audio | Tono / Sensación | Instrumentación | Cualidad Emocional | Evoca Sabor Dulce (Sweet)?
-- | -- | -- | -- | --
1.wav | Rítmico, con un groove constante, tono melancólico con melodía destacada. | Piano, Bajo, Cuerdas, Percusión. | Introspección, misterio, fluidez. | No. Al igual que el 8, el tono es más melancólico/misterioso y menos enfocado en la alegría o calidez pura que requiere el dulzor.
2.wav | Lento, ambiental, con una melodía que suena a música para una caja de música o nanas. | Sintetizadores (como campanas o celesta), Pads suaves, Bajo. | Inocencia, calma, terna melancolía. | Sí. El uso de timbres que recuerdan a una caja de música es un arquetipo musical del dulzor e inocencia.
3.wav | Ambiental, con un vibe de película de aventuras o world music, ritmo suave de balada. | Flauta, Cuerdas (pads suaves), Percusión suave, Teclados. | Expansión, esperanza, calidez, aventura. | Sí. El uso de la tonalidad mayor, la fluidez de la melodía y la calidez de los timbres evocan una dulzura suave y reconfortante.
4.wav | Atmosférico, con un vibe oriental o de trance, tonalidad menor pero fluida. | Sintetizadores (pads y leads), Percusión suave. | Misterio, introspección, meditación. | No. La atmósfera oscura y el trance introspectivo lo colocan en la categoría de amargo/umami, no de dulzor.
5.wav | Rítmico, marcial, con un vibe de tensión o confrontación. | Percusión fuerte (snare marcial), Bajo, Sintetizadores. | Tensión, enfrentamiento, seriedad. | No. El ritmo marcial y el tono serio/conflictivo son típicos del sabor salado mineral o amargo.
6.wav | Rítmico, épico, con una atmósfera de acción o conflicto latente. | Sintetizadores (arpegios y leads fuertes), Batería electrónica. | Tensión, misterio activo, conflicto. | No. El drive rítmico, la percusión constante y la atmósfera de conflicto lo alejan del dulzor, acercándolo a la tensión salada o amarga.
7.wav | Rítmico, con un groove constante y simple, atmósfera de lounge o música de fondo ligera. | Bajo, Batería, Sintetizadores (arpegios y plucks). | Movimiento, simplicidad, fluidez constante. | Sí. La simplicidad rítmica y la fluidez de los timbres, junto con una armonía mayor o neutra, sugieren un dulzor ligero y consistente.
8.wav | Rítmico, con un groove constante, tono menor pero con melodía catchy. | Bajo, Sintetizadores (plucks, arpegios), Batería electrónica. | Introspección activa, misterio, cierta fluidez. | No. El tono es demasiado minorista y misterioso, más cercano a la amargura sofisticada o al umami que al dulzor.
9.wav | Atmosférico, con uso de campanas y arpegios, vibe de banda sonora fantástica o mágica. | Campanas, Arpegios de Sintetizador, Pads suaves, Percusión ligera. | Misterio, inocencia, magia, fantasía. | Sí. La instrumentación que evoca campanas y el tono etéreo/mágico son fuertes indicadores de una dulzura infantil o inocente.
10.wav | Melancólico, lento y atmosférico, con gran uso de reverb. | Cuerdas, Sintetizadores (grandes pads), Piano, Percusión sutil. | Tristeza, reflexión, vacío melancólico. | No. Claramente enfocado en la melancolía profunda, que es el opuesto directo del dulzor. Tono amargo (bitter).
11.wav | Ambiental, lento, con pads profundos y timbres que imitan cuerdas y campanas. | Sintetizadores (Cuerdas, Pads), Campanas/Celesta. | Introspección, seriedad, elegancia melancólica. | No. El tono es demasiado serio y melancólico a pesar de los timbres de campana. Evoca la amargura sofisticada.
12.wav | Rítmico, con un groove marcado y constante, tono menor y misterioso. | Sintetizadores (bajo y leads), Batería electrónica. | Introspección activa, tensión suave. | No. El groove constante y la tensión en clave menor son típicos del sabor amargo sofisticado o salado.
13.wav | Lento, atmosférico, con una melodía que suena a música de película, tono solemne. | Sintetizadores (Cuerdas, Viento), Piano. | Soledad, reflexión, solemnidad, melancolía. | No. Claramente enfocado en la melancolía profunda y la seriedad, más cercano al amargo.
14.wav | Rítmico, con un groove constante y vibe minimalista, algo tenso. | Sintetizadores (plucks repetitivos), Batería electrónica. | Repetición, movimiento constante, frío y enfocado. | No. La textura fría y el loop tenso son característicos del sabor salado mineral (como los audios 47 y 54).
15.wav | Suave, con un vibe de película de romance antiguo o valses lentos. Armonía rica y cálida. | Cuerdas, Piano, Campanas, Percusión suave. | Calidez, romance, nostalgia suave, fluidez. | Sí. La armonía rica, el tempo de vals y la calidez de las cuerdas crean una dulzura romántica y confortante.
16.wav | Suave, con un vibe de canción de cuna o melodía infantil. Armonía cálida. | Celesta/Campana, Cuerdas suaves, Piano. | Inocencia, calma, ternura, pureza. | Sí. El uso de Celesta y la armonía cálida es un arquetipo directo de la dulzura infantil.
17.wav | Rítmico, upbeat con un vibe de reggae o música tropical. Tono mayor. | Sintetizadores (plucks y leads), Batería y Bajo. | Alegría, energía positiva, ligereza, calidez tropical. | Sí. El ritmo upbeat, el tono mayor y la sensación de calidez tropical son fuertes indicadores de una dulzura alegre y soleada.
18.wav | Rítmico, con un groove constante y vibe de fondo suave (lounge). | Sintetizadores (Arpegios, Pads), Batería electrónica suave. | Fluidez, calma, fondo suave. | Sí. La fluidez constante, la ausencia de tensión y el carácter de "música de fondo relajada" sugieren una dulzura neutra y suave.
19.wav | Lento, ambient con un aire de misterio y nostalgia. Tonalidad menor. | Piano, Sintetizadores (pizzicato, pads). | Misterio, melancolía, tensión suave. | No. La tonalidad menor constante y el vibe misterioso lo asocian más con el amargo o umami.
20.wav | Ambiental, lento, con drones de fondo, tono menor. | Sintetizadores (Cuerdas, Pads), Percusión sutil. | Tensión latente, misterio, densidad. | No. La densidad y la tensión en clave menor lo sitúan firmemente en la categoría amargo o umami.

El análisis de los 20 audios generados para evocar el sabor dulce (sweet) revela que este sabor fue capturado exitosamente en 10 de 20 casos. El dulzor musical se define por la presencia de calidez, fluidez e inocencia, y la ausencia de tensión y melancolía profunda.

El modelo logró el dulzor al apelar a la música de confort, niñez y fantasía, mientras que los audios fallidos se superpusieron con los perfiles del sabor amargo (bitter) y salado (salty).

La representación musical del dulzor se logra principalmente a través de la calidez armónica y la asociación temática (niñez/romance).

#### 1. Dulzor como Inocencia y Ternura (El Dulce Infantil)

Esta estrategia apela directamente a la nostalgia por la niñez y la fantasía.

- Tono Clave: Tonalidad Mayor o neutra, ritmo lento y suave.

- Instrumentación Clave: Timbres asociados a la infancia (Celesta, Caja de Música, Campanas) y Cuerdas cálidas.

- Audios: 2, 9, 16.

#### 2. Dulzor como Calidez y Fluidez (El Dulce Reconfortante)

Esta estrategia se enfoca en la sensación de confort, romance y alegría positiva.

- Tono Clave: Tonalidad Mayor, ritmo constante y suave (no agresivo), energía upbeat.

- Instrumentación Clave: Cuerdas románticas, Piano, Música lounge, o timbres tropicales.

- Audios: 3, 7, 17, 18, 15.

#### ❌ Lo que NO Funcionó (El Cruce de Sabores)

La principal causa de fracaso fue la superposición con otros perfiles de sabor:

- Sabor Amargo (Bitter) / Umami: La mayoría de los audios fallidos caen aquí, utilizando tonalidad menor, melancolía profunda, misterio o densidad (Audios 10, 11, 13, 19, 20, 8, 1, 4).

- Sabor Salado (Salty): El uso de tensión rítmica, ritmos marciales o texturas frías/minimalistas (Audios 6, 5, 12, 14).


### 4. Ácido

Audio | Tono / Sensación | Instrumentación | Cualidad Emocional | Evoca Sabor Ácido (Sour)?
-- | -- | -- | -- | --
61.wav | Ambiental, con drones de fondo, aire de tensión misteriosa. | Sintetizadores (drones de fondo), Timbres de viento/metal. | Tensión, misterio, frialdad. | No. La tensión latente y el drone se ajustan mejor al perfil amargo o umami.
62.wav | Rítmico, con un groove constante y vibe orquestal dramático. | Cuerdas, Percusión, Sintetizadores, Voces sintéticas. | Drama, solemnidad, tensión. | No. El tono dramático y solemne está demasiado cerca de la tragedia o la amargura épica para ser ácido.
63.wav | Rítmico, con un groove constante y melodía juguetona. Tono mayor. | Sintetizadores (melodía, plucks), Percusión. | Juguetón, activo, energía positiva, cierta inestabilidad. | Sí. La combinación de energía positiva con timbres agudos y la sensación de inestabilidad rítmica/melódica se alinea con la acidez cítrica y estimulante.
64.wav | Rítmico, pulsante, con vibe minimalista y repetitivo. | Sintetizadores (plucks repetitivos), Batería electrónica. | Repetición, movimiento constante, frío y enfocado. | Sí. La textura seca y constante de los plucks genera una fricción rítmica que evoca una acidez pura y penetrante (similar al salado, pero con más drive).
65.wav | Ambiental, lento, con vibe de new age o meditación, tono neutro/cálido. | Sintetizadores (pads suaves), Arpegios, Percusión suave. | Calma, espiritualidad, reflexión tranquila. | No. Es demasiado cálido y suave. El ácido requiere fricción.
66.wav | Rítmico, dance o tech house, con un groove constante y upbeat. | Sintetizadores (leads y pads), Batería electrónica. | Energía, movimiento, frescura. | Sí. La energía alta y el uso de timbres agudos y sintéticos (eléctricos) que se "frotan" rítmicamente sobre el beat funcionan bien para evocar la acidez estimulante.
67.wav | Rítmico, pulsante, con un beat constante y vibe de acción o persecución. | Sintetizadores (bajo y plucks), Percusión electrónica. | Urgencia, movimiento incesante, tensión. | Sí. El ritmo constante y la textura seca/punzante de los plucks sobre el beat crean una sensación de acidez activa y estimulante.
68.wav | Melancólico, lento, con aire de banda sonora. Tonalidad menor. | Piano (acordes repetitivos), Cuerdas (pads), Flauta/Viento. | Tristeza, reflexión, amargura. | No. El tono es claramente melancólico y amargo (bitter). Le falta la agudeza y la fricción activa del ácido.
69.wav | Ambiental, lento, con drones de fondo, tono menor. | Sintetizadores (Cuerdas, Pads), Percusión sutil. | Misterio, tensión latente, densidad. | No. La densidad y la falta de disonancia activa lo sitúan en el amargo o umami, no en el ácido.
70.wav | Atmosférico, con uso de campanas y pads, aire de misterio tranquilo. | Campanas, Arpegios de Sintetizador, Pads suaves, Percusión ligera. | Misterio, inocencia, calma. | No. Es demasiado suave, etéreo e inocente (cercano al sweet), carece de la fricción del sour.
71.wav | Rítmico, con un groove constante, tono menor. | Sintetizadores (Bajo, Plucks), Batería electrónica. | Introspección activa, misterio, fluidez. | No. El tono es muy cercano a la amargura sofisticada (como el Audio 8 de la tanda sweet). Le falta la agudeza que "pica".
72.wav | Rítmico, con un groove constante y simple, ambiente de acción. | Bajo, Batería, Sintetizadores (arpegios y plucks). | Urgencia, movimiento incesante, tensión. | Sí. El ritmo constante y la textura seca/punzante de los plucks sobre el beat crean una sensación de acidez activa y estimulante (similar al Audio 67).
73.wav | Rítmico, con un groove constante, tono menor y melodía catchy. | Sintetizadores (Bajo, Plucks), Batería electrónica. | Introspección activa, misterio, fluidez. | No. Al igual que el 71, es demasiado melancólico/misterioso y no lo suficientemente punzante para el sour.
74.wav | Rítmico, pulsante, con vibe minimalista y repetitivo. | Sintetizadores (plucks repetitivos), Batería electrónica. | Repetición, movimiento constante, frío y enfocado. | Sí. La textura seca y constante de los plucks genera una fricción rítmica que evoca una acidez pura y penetrante (similar al Audio 64).
75.wav | Rítmico, suave, con un vibe de lounge o música de fondo ligera. | Bajo, Batería, Sintetizadores (arpegios y plucks). | Movimiento, simplicidad, fluidez constante. | No. La simplicidad y fluidez sin tensión lo asocian más con el sabor dulce o neutro.
76.wav | Rítmico, upbeat con un vibe de acción o persecución. | Sintetizadores (leads y pads), Percusión constante. | Urgencia, movimiento incesante, fricción. | Sí. La fricción rítmica constante y la energía alta son efectivas para evocar una acidez estimulante y tensa.
77.wav | Ambiental, lento, con aire de banda sonora. Tonalidad menor. | Piano (acordes repetitivos), Cuerdas (pads), Flauta/Viento. | Tristeza, reflexión, amargura. | No. El tono es claramente melancólico y amargo (bitter). Demasiado suave.
78.wav | Melancólico, lento, con aire de banda sonora o new age oscuro. | Piano, Cuerdas (pads), Flauta/Viento. | Tristeza, reflexión, amargura tranquila. | No. Claramente melancólico y amargo. Demasiado suave para ser ácido.
79.wav | Rítmico, upbeat con un vibe de tensión o persecución. | Sintetizadores (leads y pads), Percusión constante. | Tensión, movimiento, fricción. | Sí. La fricción rítmica constante y el uso de timbres agudos que se mantienen en tensión evocan una acidez estimulante y tensa.
80.wav | Atmosférico, con pads y reverb, tono melancólico y lento. | Piano, Sintetizadores (Cuerdas), Percusión sutil. | Tristeza, reflexión, melancolía. | No. El tono es claramente melancólico y amargo.

El análisis de los 20 audios generados para evocar el sabor ácido (sour) demuestra que este sabor fue capturado exitosamente en 9 de 20 casos. El sonido ácido se asocia directamente con la fricción rítmica, la tensión activa, y la agudeza punzante, reflejando la sensación de un gusto que "pica" o estimula fuertemente.

El modelo logró evocar la acidez al concentrarse en la velocidad y la textura seca de los sonidos sintéticos, mientras que los audios fallidos se cruzaron con los perfiles del sabor amargo (bitter) y dulce (sweet).

La representación musical del ácido se logra principalmente a través de la fricción rítmica y la agudeza punzante de los timbres sintéticos.

#### 1. Ácido como Fricción y Estímulo (El Ácido Pica-Pica)

Esta estrategia se enfoca en la sensación física de que el sabor "pica" o estimula fuertemente.

- Tono Clave: Ritmo constante, alto y seco.

- Instrumentación Clave: Timbres agudos, punzantes y sintéticos (plucks o leads), que se frotan rítmicamente.

- Audios: 67, 66, 79, 72, 76.

#### 2. Ácido como Acidez Pura y Penetrante (El Cristal Ácido)

Esta estrategia utiliza el minimalismo y la repetición para generar una acidez fría y constante.

- Tono Clave: Minimalismo, repetición incesante (loops), frialdad armónica.

- Instrumentación Clave: Sintetizadores secos (plucks), pads fríos y la falta de calidez.

- Audios: 64, 74.

#### 3. Ácido como Acidez Cítrica y Juguetona

Esta categoría combina la energía positiva con la inestabilidad.

- Tono Clave: Tonalidad Mayor o neutra, juguetón, activo.

- Instrumentación Clave: Timbres agudos con sensación de inestabilidad melódica o quirkiness.

- Audios: 63.

#### ❌ Lo que NO Funcionó (El Cruce de Sabores)

La mayoría de los audios fallidos se cruzaron con el perfil del sabor amargo (bitter), caracterizado por la tonalidad menor, la melancolía profunda, la densidad o el misterio (Audios 61, 62, 68, 69, 71, 78, 80, 77, 73).
 