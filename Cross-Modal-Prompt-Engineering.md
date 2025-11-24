# Vocabularios de términos culinarios

Se preparó un conjunto de datos de 70 términos que representan alimentos básicos, alimentos procesados y alimentos preparados que llamaremos _**Food items**_ o `food_item`.

|food_item|
|---|
|Chocolate|
|creamy peas|
|aperol|
|croissant|
|Yogurt|
|brazilian caipiriña|
|...|

Este conjunto de datos fue preparada a partir de las siguientes fuentes de datos:

|Conjunto de datos|Fuente|
|-----|-----|
|Daily Food Nutrition Dataset|[Kaggle](https://www.kaggle.com/datasets/adilshamim8/daily-food-and-nutrition-dataset)|
|Vocabulario Daily Food Nutrition|[Kaggle](https://www.kaggle.com/datasets/utsavdey1410/food-nutrition-dataset/data)|
|Food.com - Recipes and Reviews Dataset|[Kaggle](https://www.kaggle.com/datasets/irkaal/foodcom-recipes-and-reviews)|


# Metodología

## Fase 1: Construcción de prompt

- Definir variaciones de __prompts__ que pidan descripciones semánticas de alimentos `food_item` que contengan correspondencias crosmodales de experiencias sensoriales.
- Generar 10 muestras sintéticas a partir de los __prompts__ diseñados para un sub conjunto de `food_item` usando __ChatGPT-4o__.
- Evaluar que las respuestas generadas contengan correspondencias cross modales entre sensaciones físicas y cognitivas a través de validación de expertos.
- Evaluar la consistencia y coherencia del __prompt__ entre las muestras sintéticas para un mismo ítem mediante análisis de diversidad léxica.
- Elegir el prompt que mejor se ajuste a las expectativas de formato, criterio de expertos y consistencia.

> Nota:  Se parte del supuesto de que los LLMs inherentemente capturan interrelaciones sensoriales complejas (como aquellas entre sabores, formas, colores, emociones) debido a que han sido expuestos a datos lingüísticos, reflejando potencialmente las sutilezas emocionales y perceptuales de las correspondencias crosmodales a través de sus salidas generadas (Prickett et al., 2024, [doi.org/10.1017/langcog.2024.19](https://doi.org/10.1017/langcog.2024.19)).

### Base

Este prompt fue construido a partir de los prompts utilizados por Motoki et al (2024) [Colour/shape-taste correspondences across three languages in ChatGPT, Cognition, Volume 253](https://doi.org/10.1016/j.cognition.2024.105936).  Se establece una pregunta tipo encuesta para pedirle al LLM que responda como si fuera una persona que es sujeto de estudio.  Aunque no se menciona de manera explícita el rol, el contexto de la pregunta guía al LLM a asumirlo.

Se delimita el espacio de respuesta para las dimensiones: _Temperature_, _Emotions_, _Color_ y _Taste_.

```
This is a survey on associations between sensations, emotions, and tastes. I would like to inquire about the sensations the {food_item} produces in you by answering the following questions:

1.  Chemical flavor profile: What are the top 3 terms that better describe the sensations related to the {food_item} chemical profile?
2. Human responses: What are the top 3 terms that better describe the physiological effects related to eating {food_item}?
3. Temperature:  Among the following temperature terms (hot, warm, cold, iced), which term do you think goes best with {food_item}?
4. Texture: What are the top 3 terms that better describe the texture of {food_item}?
5. Emotions: Among the following emotions (anger, disgust, fear, happiness, sadness, and surprise), which emotion do you think goes best with {food_item}?
6. Color: Among the following colors (black, blue, brown, green, gray, orange, pink, purple, red,  white, yellow), which color do you think goes best with {food_item}?
7. Taste: Among the following basic tastes (sweet, bitter, salty, sour), which taste do you think goes best with {food_item}?

For each question, please provide up to 3 terms.

Reduce your answers to single terms in a coma-separated list, and format your response as follows: `Chemical flavor profile` | `Human responses` | `Temperature` | `Texture` | `Emotions` | `Color` | `Taste`
```

***Hallazgos***

Con este prompt observamos que el LLM suele responder con párrafos de texto en las dimensiones _Chemical flavor profile_, _Human responses_, y _Texture_, ignorando la petición de reducir la respuesta a 3 términos.  También suele usar términos fuera del espacio de respuesta en las dimensiones: _Temperature_, _Emotions_, _Color_ y _Taste_.

### Variación 1

Conserva el contexto de la encuesta y simplifica la redacción con el fin de disminuir la cantidad de tokens a procesar por parte del LLM.

```
Survey on associations between sensations, emotions, and tastes of `{food_item}`. Answer briefly:

1. Chemical flavor profile - top 3 sensation terms  
2. Human responses - top 3 physiological effects  
3. Temperature - choose: hot, warm, cold, iced  
4. Texture - top 3 texture terms  
5. Emotions - choose: anger, disgust, fear, happiness, sadness, surprise  
6. Color - choose: black, blue, brown, green, gray, orange, pink, purple, red, white, yellow  
7. Taste - choose: sweet, bitter, salty, sour  

Respond with single terms, comma-separated, formatted as:  
`Chemical flavor profile` | `Human responses` | `Temperature` | `Texture` | `Emotions` | `Color` | `Taste`
```

***Hallazgos***

Con este prompt observamos que el LLM responde respetando el formato de salida en todas las dimensiones. Al igual que con el _prompt_ base, suele usar términos fuera del espacio de respuesta en las dimensiones: _Temperature_, _Emotions_, _Color_ y _Taste_.


### Variación 2

Similar a la [variación 1](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-1), agrega una regla para guiar al LLM a establecer la etiqueta `No Label` cuando no pueda reconocer un `food_item` como una comida o cuando no pueda dar una respuesta dentro del espacio de respuesta.

```
Survey on associations between sensations, emotions, and tastes of `{food_item}`. Answer briefly:

1. Chemical flavor profile - top 3 sensation terms
2. Human responses - top 3 physiological effects
3. Temperature - choose only one: hot, warm, cold, iced
4. Texture - top 3 texture terms
5. Emotions - choose only one: anger, disgust, fear, happiness, nostalgic, surprise
6. Color - choose only one: blue, purple, green, brown, red, orange, yellow, white
7. Taste - choose only one of: sweet, bitter, salty, sour

Respond with single terms, comma-separated, no header, formatted as:
chemical flavor profile|human responses|temperature|texture|emotions|color|taste
In case the `food_item` is not a food returns only `No Label`. If a dimension cannot be answered, fill the dimension as `No Label`
```

***Hallazgos***

Con este prompt observamos que el LLM responde respetando el formato de salida en todas las dimensiones. Al igual que con el _prompt_ base, suele usar términos fuera del espacio de respuesta en las dimensiones: _Color_ y _Taste_, aunque con mucha menor incidencia con respecto a la [variación 1](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-1).  Cuando esto sucede, se considera que la respuesta es parcialmente correcta.

### Variación 3

Similar a la [variación 2](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-1), introduce criterios de aceptación para inducir al LLM a reflexionar sobre el formato y la conformidad de la respuesta.

```
Survey on associations between sensations, emotions, and tastes of `{food_item}`. Answer briefly:

        1. Chemical flavor profile - top 3 sensation terms
        2. Human responses - top 3 physiological effects
        3. Temperature - choose one of: hot, warm, cold, iced
        4. Texture - top 3 texture terms
        5. Emotions - choose one of: anger, disgust, fear, happiness, sadness, surprise
        6. Color - choose one of: black, blue, brown, green, gray, orange, pink, purple, red, white, yellow
        7. Taste - choose one of: sweet, bitter, salty, sour

        Respond with single terms, comma-separated, formatted as:
        Chemical flavor profile|Human responses|Temperature|Texture|Emotions|Color|Taste

Acceptance Criteria: 
-  In case the `{food_item}` is not a food, return only `No Label` to all dimensions. 
-  If any dimension cannot be answered, use the label `No Label` for that given dimension.
-  Answers on dimensions Temperature, Emotions, Color, and Taste must stick to the corresponding available options.
```

***Hallazgos***

Con este prompt observamos que el LLM suele usar menos términos fuera del espacio de respuesta en las dimensiones: _Color_ y _Taste_, pero con mucha mayor incidencia de `No Label` con respecto a la [variación 2](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-2).  Esto quiere decir que en lugar de intentar corregir la respuesta, el modelo se abstiene de dar una respuesta.  Cuando esto sucede, se considera que la respuesta no es nula.


### Ejemplo de formato de respuesta

La respuesta es una cadena de texto con los descriptores cross-modales donde las dimensiones están separadas por (`|`) y los términos dentro de cada dimensión están separados por coma (,), así:

```
rich, creamy, sweet | indulgence, satisfaction | warm | smooth, velvety | happiness | brown | sweet
```

### Análisis de diversidad léxica

Objetivos del Análisis

- Examinar la diversidad léxica de términos en las diferentes dimensiones semánticas de las respuestas generadas por un LLM para múltiples muestras de un mismo `food_item`.
- Examinar la diversidad léxica de términos en las diferentes dimensiones semánticas de las respuestas generadas por un LLM para múltiples muestras de una muestra de `food_item` y comparar 2 variaciones de prompts.

#### Un solo item de comida

- **Total de muestras**: 10 observaciones
- **Modelos usado**: `gpt-4o-mini-2024-07-18`
- **Items de comida**: 1 (Chocolate)
- **Muestras por alimento**: 10
- **Prompt utilizados**: [Variación 2](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-2)
- **Dimensiones semánticas**: `sensations` (sensaciones químicas), `human_responses` (respuestas fisiológicas), `temperature` (temperatura asociada), `texture` (características de textura), `emotions` (emociones evocadas), `color` (color asociado), `taste` (sabor básico).

***Resultados***

|Dimensión|Total términos|Términos únicos|Diversidad (Términos únicos / Total de términos)|
| :--- | :---: | :---: | :---: |
|**Sensations**       |30|7|0.233|
|**Human Responses**  |30|4|0.133|
|**Temperature**      |10|1|0.10|
|**Texture**          |30|5|0.167|
|**Emotions**         |10|1|0.10|
|**Color**            |10|1|0.10|
|**Taste**            |10|1|0.10|

**Media:** 0,133285714285714

**Varianza:** 0,00258523809523811

- Observamos una mayor diversidad léxica en las dimensiones Sensations y Human Responses y Texture.  Estas presentan un mayor número de términos únicos entre las muestras generadas para `Chocolate`.   
- Las dimensiones Temperature, Color, Emotions y Taste, cuyo espacio de respuesta estaba delimitado por una lista, presentaron una alta consistencia asignando un mismo descriptor respectivo a cada dimensión en todas las muestras.
- Observamos entonces que el LLM genera muestras sintéticas de descriptores cross modales de manera consistente y manteniendo una diversidad léxica moderada a baja lo que permite reproducir el patrón de respuesta para un alimento dado.

> **Nota**: En una revisión con los expertos, se validó que las muestras generadas reflejaban las correspondencias crossmodales de experiencias sensoriales para el alimento `food_item` evaluado (Chocolate).

<img width="1589" height="1573" alt="image" src="https://github.com/user-attachments/assets/53218d8a-a555-4c0f-8dfa-a4cf4225d6af" />


#### Varios items de comida

- **Total de muestras**: 300 observaciones
- **Modelos usado**: `gpt-4o-mini-2024-07-18`
- **Items de comida**: 30
- **Muestras por alimento**: 10
- **Prompt utilizados**: [Variación 2](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-2) y [variación 3](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-3)
- **Dimensiones semánticas**: `sensations` (sensaciones químicas), `human_responses` (respuestas fisiológicas), `temperature` (temperatura asociada), `texture` (características de textura), `emotions` (emociones evocadas), `color` (color asociado), `taste` (sabor básico).

***Resultados***

<table>
  <thead>
    <tr>
      <th rowspan="2">Dimensión</th>
      <th colspan="2">Total términos</th>
      <th colspan="2">Términos únicos</th>
      <th colspan="2">Diversidad (Términos únicos / Total de términos)</th>
    </tr>
    <tr>
      <th>Variación 2</th>
      <th>Variación 3</th>
      <th>Variación 2</th>
      <th>Variación 3</th>
      <th>Variación 2</th>
      <th>Variación 3</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Sensations</td>
      <td>904</td>
      <td>889</td> 
      <td>62</td>
      <td>73</td> 
      <td>0.069</td>
      <td>0.082</td> 
    </tr>
    <tr>
      <td>Human Responses</td>
      <td>897</td>
      <td>865</td> 
      <td>75</td>
      <td>83</td> 
      <td>0.084</td>
      <td>0.096</td> 
    </tr>
    <tr>
      <td>Temperature</td>
      <td>299</td>
      <td>295</td> 
      <td>5</td>
      <td>5</td> 
      <td>0.017</td>
      <td>0.017</td> 
    </tr>
    <tr>
      <td>Texture</td>
      <td>897</td>
      <td>871</td> 
      <td>54</td>
      <td>54</td> 
      <td>0.060</td>
      <td>0.062</td> 
    </tr>
    <tr>
      <td>Emotions</td>
      <td>299</td>
      <td>295</td> 
      <td>3</td>
      <td>2</td> 
      <td>0.010</td>
      <td>0.007</td> 
    </tr>
    <tr>
      <td>Color</td>
      <td>299</td>
      <td>295</td> 
      <td>9</td>
      <td>13</td> 
      <td>0.030</td>
      <td>0.044</td> 
    </tr>
    <tr>
      <td>Taste</td>
      <td>299</td>
      <td>301</td> 
      <td>8</td>
      <td>9</td> 
      <td>0.027</td>
      <td>0.030</td> 
    </tr>
  </tbody>
</table>

|Variación|Media|Varianza|
|:--|:--|:--|
|Variación 2|0,0424285714285714|0,000805619047619048|
|Variación 3|0,0482857142857143|0,0011062380952381|


- Observamos que, para ambas variaciones del prompt, en la dimensiones Temperature, Texture, Color y Taste presentan un número de términos únicos que excede su correspondiente espacio de respuesta.  Esto nos indica que hay alimentos `food_item` cuyas respuestas pueden tener alucinaciones generadas por LLM.
- También vemos que la variación 3 presenta ligeramente menor número de términos en las respuestas, lo que indica respuestas menos detalladas para algunas comidas `food_item`.  Esto se observó sobretodo en las dimensiones Sensations, Human responses y Texture donde el LLM respondió con menos de 3 términos.
- La variación 3 presenta una diversidad léxica ligeramente mayor.  Aunque, al revisar la distribución de los términos observamos que esa mayor diversidad viene de alucinaciones.

|Variación 2|Variación 3|
|----|----|
|<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/3b0c9d48-28a6-430a-b0c0-d369832a2141" />|<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d993751d-3277-4564-8261-eb173b4d83ce" />|

- Con la variación 3, el LLM asignó la emoción (Emotion) "happiness" consistentemente para todas la mayoría de muestras y algunas con "No Label".  Por otra parte, con la variación 2 observamos un mejor comportamiento para Emotions con valores como "happiness" y "nostalgic".
- En comparación a la variación 2, la variación 3 presentó una mayor incidencia de respuestas `No Label` para las dimensiones Temperature, Emotions, Taste, Color.
- Ambas variaciones presentan distribuciones de términos similares en todas las dimensiones. Lo que indica que su consistencia en las respuestas es similar cuando no hay alucinaciones.

**Comparativa de la diversidad léxica**

**Por item de comida**

|Food Item| Mean (Variación 2) | Var (Variación 2) | Min (Variación 2) | Max (Variación 2) |Mean (Variación 3) | Var (Variación 3) | Min (Variación 3) | Max (Variación 3) |
| :--- | :---: | :---: | :---: | :---: |:---: | :---: | :---: | :---: |
|Chocolate | 0.961538 | 0.001644 | 0.923077 | 1.0| 0.984615 | 0.001052 | 0.923077 | 1.0|
|Orange Juice | 0.984615 | 0.001052 | 0.923077 | 1.0| 0.992308 | 0.000592 | 0.923077 | 1.0|
|Popcorn | 0.961538 | 0.001644 | 0.923077 | 1.0| 0.946154 | 0.002696 | 0.846154 | 1.0|
|Yogurt | 0.923077 | 0.0 | 0.923077 | 0.923077| 0.923077 | 0.0 | 0.923077 | 0.923077|
|aperol | 0.969231 | 0.002893 | 0.846154 | 1.0| 0.802814 | 0.124067 | 0.142857 | 1.0|
|brazilian caipiriña | 0.915385 | 0.003222 | 0.846154 | 1.0| 0.947253 | 0.002463 | 0.857143 | 1.0|
|brazilian feijoada | 1.0 | 0.0 | 1.0 | 1.0| 0.984615 | 0.001052 | 0.923077 | 1.0|
|chocolate cookies | 0.984615 | 0.001052 | 0.923077 | 1.0| 0.984615 | 0.001052 | 0.923077 | 1.0|
|coffee | 0.992308 | 0.000592 | 0.923077 | 1.0| 0.984615 | 0.001052 | 0.923077 | 1.0|
|creamy peas | 0.930769 | 0.001907 | 0.846154 | 1.0| 0.976923 | 0.001381 | 0.923077 | 1.0|
|croissant | 0.976923 | 0.001381 | 0.923077 | 1.0| 0.946154 | 0.001381 | 0.923077 | 1.0|
|curry chicken | 0.946154 | 0.001381 | 0.923077 | 1.0| 0.938462 | 0.001052 | 0.923077 | 1.0|
|fish and chips | 0.961538 | 0.001644 | 0.923077 | 1.0| 0.946154 | 0.001381 | 0.923077 | 1.0|
|honey apple cake | 0.992308 | 0.000592 | 0.923077 | 1.0| 0.961538 | 0.001644 | 0.923077 | 1.0|
|lavender sorbet | 0.992308 | 0.000592 | 0.923077 | 1.0| 0.938462 | 0.002367 | 0.846154 | 1.0|
|mascarpone tiramisu | 0.869231 | 0.002696 | 0.846154 | 1.0| 0.884615 | 0.002959 | 0.846154 | 1.0|
|meatballs | 0.930769 | 0.001907 | 0.846154 | 1.0| 0.938462 | 0.001052 | 0.923077 | 1.0|
|pasta carbonara | 0.923077 | 0.0 | 0.923077 | 0.923077| 0.907692 | 0.001052 | 0.846154 | 0.923077|
|pistachio cake | 0.930769 | 0.000592 | 0.923077 | 1.0| 0.930769 | 0.000592 | 0.923077 | 1.0|
|poached egg | 1.0 | 0.0 | 1.0 | 1.0| 0.976923 | 0.001381 | 0.923077 | 1.0|
|pumpkin cookies | 0.901099 | 0.001261 | 0.846154 | 0.923077| 0.903077 | 0.003211 | 0.800000 | 1.0|
|ranch noodles | 0.946154 | 0.001381 | 0.923077 | 1.0| 0.478022 | 0.187719 | 0.142857 | 1.0|
|ricotta roll | 0.969231 | 0.001578 | 0.923077 | 1.0| 0.930769 | 0.003222 | 0.846154 | 1.0|
|salmon cooked | 1.0 | 0.0 | 1.0 | 1.0| 1.0 | 0.0 | 1.0 | 1.0|
|shrimp creole | 0.969231 | 0.001578 | 0.923077 | 1.0| 0.946154 | 0.001381 | 0.923077 | 1.0|
|strawberry | 0.946154 | 0.001381 | 0.923077 | 1.0| 0.976923 | 0.001381 | 0.923077 | 1.0|
|sweet potato pone | 0.915385 | 0.000592 | 0.846154 | 0.923077| 0.923077 | 0.0 | 0.923077 | 0.923077|
|tacos | 0.969231 | 0.001578 | 0.923077 | 1.0| 0.984615 | 0.001052 | 0.923077 | 1.0|
|teriyaki marinade | 0.923077 | 0.001315 | 0.846154 | 1.0| 0.923077 | 0.0 | 0.923077 | 0.923077|
|thai spring rolls | 1.0 | 0.0 | 1.0 | 1.0| 0.992308 | 0.000592 | 0.923077 | 1.0|	

**Por variación de prompt**

|Prompt| mean | var | min | max|
|:--|:--|:-- |:--|:--|
|Variación 2 | 0.9562 | 0.0022 | 0.8462 | 1.0 |
|Variación 3 | 0.9318 | 0.0192 | 0.1429 | 1.0 |


### Mejor prompt

Aunque ambas variaciones de prompt tuvieron comportamientos simulares desde un punto de vista cuantitivo. El prompt variación 2 es el que mejor se ajusta a las expectativas de formato, criterio de expertos y consistencia. Adicional a esto, y desde un punto de vista de costo eficiencia, la variación 2 tiene menos texto lo que implica que LLM debe procesar menos tokens de entrada y por tanto menor costo y tiempo de procesamiento.

Cabe resaltar que las alucinaciones en las respuestas son inherentes a los LLM, pero pueden mitigarse mediante reglas de validación posteriores, especialmente en dimensiones con espacios de respuesta delimitados (Temperature, Emotions, Color, Taste). En Sensations, Human Responses y Texture, las alucinaciones suelen ser parciales, es decir, de los tres términos requeridos, al menos uno resulta válido como descriptor cross-modal.

***

## Fase 2: Elección del modelo generativo

### Estrategia Metodológica

- Generar muestras sintéticas para la totalidad `food_item` del [vocabulario de términos](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering#vocabularios-de-t%C3%A9rminos-culinarios) usando los modelos Chat-GPT4o y Chat-GPT5-nano.
- Evaluar la consistencia y coherencia de las respuestas generadas para cada `food_item` y cada modelo mediante ANOVA.
- Evaluar diferencias entre modelos para determinar si los modelos generan respuestas significativamente diferentes
- Analizar variabilidad por alimento para identificar si diferentes alimentos producen respuestas distintas
- Detectar interacciones para descubrir si el comportamiento del modelo varía según el tipo de alimento


#### Diseño Experimental

Se eligió ANOVA de dos vías porque tenemos:
- **Dos factores independientes**:
  1. **Factor A**: `model_used` (2 niveles)
  2. **Factor B**: `food_item` (70 niveles)
- **Una variable dependiente**: Métricas numéricas extraídas de cada dimensión

**Modelo Estadístico**

```
Y_ijk = μ + α_i + β_j + (αβ)_ij + ε_ijk

Donde:
- Y_ijk = variable dependiente (métrica numérica)
- μ = media global
- α_i = efecto del modelo i
- β_j = efecto del food_item j
- (αβ)_ij = interacción modelo × food_item
- ε_ijk = error aleatorio
```
Dado que las dimensiones son textuales (ej: "rich, creamy, aromatic"), se extrajeron las siguientes métricas cuantitativas:

| Métrica | Descripción | Interpretación |
|---------|-------------|----------------|
| **term_count** | Número de términos separados por underscore | Mayor = respuesta más detallada |
| **unique_term_ratio** | Ratio de términos únicos / total | Mayor = mayor diversidad léxica |

> Análisis principal: Se utilizó `unique_term_ratio` como variable dependiente primaria.

**Efectos Analizados**

|Efecto|Hipótesis nula|Hipótesis alterna|Interpretación|
| :--- | :---: | :---: | :---: |
|Efecto Principal del Modelo|($H_0$)**: $M_1=M_2$|($H_1$)**: $M1 \neq M_2$|¿Los modelos generan respuestas significativamente diferentes?|
|Efecto Principal del Alimento|($H_0$)**: $A_i = A_j,\ \forall\, i, j \text{ con } i \ne j$|($H_1$)**: $\exists\, i, j \text{ con } A_i \ne A_j$|¿Los diferentes alimentos producen respuestas significativamente diferentes?|
|Efecto de Interacción|No hay interacción modelo × alimento||¿El comportamiento del modelo depende del tipo de alimento?|

**Tamaño del Efecto (Effect Size)**

Se calculó **Eta-cuadrado (η²)** para medir la magnitud práctica de las diferencias:

- **η² < 0.06**: Efecto pequeño
- **0.06 ≤ η² < 0.14**: Efecto mediano
- **η² ≥ 0.14**: Efecto grande

> **Importancia**: Un efecto estadísticamente significativo (p < 0.05) puede no ser prácticamente relevante si η² es pequeño.

Con 7 dimensiones y 3 efectos por dimensión (21 pruebas estadísticas):
- **Nivel de significancia ajustado**: α = 0.05 / 21 ≈ 0.0024 (corrección de Bonferroni)
- **Enfoque práctico**: Reportar tanto significancia nominal (p < 0.05) como ajustada

**Dataset Analizado**
- **Total de muestras**: 1,399 observaciones
- **Modelos comparados**: 2
  - `gpt-4o-mini-2024-07-18`
  - `gpt-5-nano-2025-08-07`
- **Items de comida**: 70 alimentos únicos
- **Muestras por alimento**: ~10 por modelo (~20 total)
- **Dimensiones semánticas**: `sensations` (sensaciones químicas), `human_responses` (respuestas fisiológicas), `temperature` (temperatura asociada), `texture` (características de textura), `emotions` (emociones evocadas), `color` (color asociado), `taste` (sabor básico).

<img width="1480" height="480" alt="image" src="https://github.com/user-attachments/assets/71c66bd9-a894-4a2d-80b0-e47304f7c5a9" />



### Resultados

Los resultados de la ANOVA por variable se pueden apreciar en la siguiente tabla:

> Significancia: grande p < 0.001, mediano p < 0.01, bajo p <= 0.05, p > 0.05 no significativo
  
> Tamaño del efecto ($\eta^2$): pequeño <0.06, mediano 0.06-0.14, grande >0.14

|Dimension |	Efecto Principal (Model) |	$p$ (Model) |	$\eta^2$ (Model) | Efecto Principal (Food)	| $p$ (Food)	| $\eta^2$ (Food)	| Interacción Model $\times$ Food | $p$ (Interacción) | $\eta^2$ (Interacción) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
|**Sensations**.     | F = 0.000| (ns) 1.00 | (ns) 0.000 | F = 1.944 | (grande) 1.19e-05 | (pequeño) 0.002 | F = 0.972 | (ns) 5.43e-01 | (pequeño)	0.001|
|**Human Responses** | F = 66.107 | (grande) 1.03e-15 | (pequeño) 0.019 | F = 0.213 | (ns) 1.00 | (pequeño) 0.004 | F = 9.022 | (grande) 3.60e-69 |	(grande)	0.180|
|**Temperature**     | F = 65.700 | (grande) 1.25e-15 |	(pequeño) 0.019 | F = 0.212 | (ns) 1.00 | (pequeño) 0.004 | F = 8.775 | (grande) 5.53e-67 |	(grande)	0.177|
|**Texture**         | F = 65.700 | (grande) 1.25e-15 |	(pequeño) 0.019 | F = 0.212 | (ns) 1.00 | (pequeño) 0.004 | F = 8.775 | (grande) 5.53e-67 |	(grande)	0.177|
|**Emotions**        | F = 65.700 | (grande) 1.25e-15 |	(pequeño) 0.019 | F = 0.212 | (ns) 1.00 | (pequeño) 0.004 | F = 8.775 | (grande) 5.53e-67 |	(grande)	0.177|
|**Color**           | F = 65.700 | (grande) 1.25e-15 |	(pequeño) 0.019 | F = 0.212 | (ns) 1.00 | (pequeño) 0.004 | F = 8.775 | (grande) 5.53e-67 |	(grande)	0.177|
|**Taste**           | F = 49.862 | (grande) 2.74e-12 |	(pequeño) 0.017 | F = 0.161 | (ns) 1.00 | (pequeño) 0.004 | F = 6.787 | (grande) 5.78e-49 |	(grande)	0.161|

En general, se evidencia que:

- En cuanto al efecto principal del modelo, el modelo tiene un efecto significativo en casi todas las dimensiones (excepto *Sensations*), con valores de $p < 0.001$. Aunque los tamaños de efecto $\eta^2 \approx 0.017–0.019$ son pequeños, la consistencia estadística confirma que la elección del modelo impacta de manera sistemática en la generación de descriptores crossmodales.

- En cuanto a el efecto principal del alimento, el alimento no presenta efectos relevantes en la mayoría de las dimensiones. Solo en *Sensations* se observa significancia $p = 1.19e-05$, pero con un tamaño de efecto muy bajo $\eta^2 = 0.002$, lo que indica que las características del alimento influyen mínimamente en las respuestas.
- Las interacciones entre modelo y alimento son altamente significativas en *Human Responses, Temperature, Texture, Emotions, Color* y *Taste*, con tamaños de efecto grandes $\eta^2 \approx 0.161–0.180$. Esto demuestra que el desempeño del modelo varía según el alimento, generando patrones diferenciales en la calidad y consistencia de las respuestas.
- La dimensión *Sensations* se distingue del resto. El modelo no tiene efecto significativo, mientras que el alimento sí muestra influencia estadística, aunque con efecto muy pequeño. Esto sugiere que las sensaciones dependen más de las propiedades intrínsecas del alimento que de la capacidad del modelo para representarlas.

<img width="1979" height="1176" alt="image" src="https://github.com/user-attachments/assets/e6dada31-b249-4e55-95c7-361f4a4e509e" />

> Significancia: *** p<0.001, ** p<0.01, * p<0.05, ns = no significativo

### Análisis Adicionales

Adicional al ANOVA, se realizaron análisis visuales sobre las respuestas de los modelos:

**Nube de palabras:**

<img width="966" height="253" alt="image" src="https://github.com/user-attachments/assets/889afefa-518a-471c-abdd-2c616f63cf26" />

Tambien se realizó un análisis de coherencia semántica entre los términos dentro de una respuesta y sobre la consistencia la cual mide la estabilidad de las respuestas del modelo frente a diferentes entradas del mismo alimento. Estos análisis se realizaron sobre los 
El serultado se puede apreciar en la siguiente imagen:

<img width="581" height="384" alt="image" src="https://github.com/user-attachments/assets/39a7ce22-c939-4d28-8740-0f1a9d226a30" />

### Conclusiones y mejor modelo

- Ambos modelos tienen valores bajos ($<0.03$), lo cual indica que las respuestas son diversas o semánticamente dispersas, algo esperable en modelos generativos.
- El modelo GPT5 nano muestra un aumento leve ($+0.0048$ 0.021 vs 0.016) lo que sugiere mayor cohesión semántica en sus respuestas.
- El modelo GPT4 logra una consistencia más alta (0.53 vs 0.44) lo cual indica que sus respuestas son más uniformes.
- El modelo GPT5, aunque es levemente más coherente, presenta mayor variabilidad, ya que sus descriptores fluctúan más entre alimentos.

El modelo seleccionado para la generación de muestras sintéticas es **gpt-4o-mini-2024-07-18**.

