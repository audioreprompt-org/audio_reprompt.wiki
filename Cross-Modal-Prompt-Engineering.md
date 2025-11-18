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
        3. Temperature - choose: hot, warm, cold, iced
        4. Texture - top 3 texture terms
        5. Emotions - choose: anger, disgust, fear, happiness, sadness, surprise
        6. Color - choose: black, blue, brown, green, gray, orange, pink, purple, red, white, yellow
        7. Taste - choose: sweet, bitter, salty, sour

        Respond with single terms, comma-separated, formatted as:
        Chemical flavor profile|Human responses|Temperature|Texture|Emotions|Color|Taste
        In case the `food_item` is not a food returns only `No Label`. If any dimension cannot answered, use the label `No Label`
```

***Hallazgos***

Con este prompt observamos que el LLM responde respetando el formato de salida en todas las dimensiones. Al igual que con el _prompt_ base, suele usar términos fuera del espacio de respuesta en las dimensiones: _Color_ y _Taste_, aunque con mucha menor incidencia con respecto a la [variación 1](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering/_edit#variaci%C3%B3n-1).


### Ejemplo de formato de respuesta:

```
rich, creamy, sweet | indulgence, satisfaction | warm | smooth, velvety | happiness | brown | sweet
```

### Análisis de diversidad léxica

Objetivos del Análisis

- Examinar la diversidad léxica de términos en las diferentes dimensiones semánticas de respuestas generadas por un LLM para múltiples muestras de un mismo `food_item`.

### 1. Diseño Experimental

#### Dataset Analizado
- **Total de muestras**: 10 observaciones
- **Modelos usado**: `gpt-4o-mini-2024-07-18`
- **Items de comida**: 1 (Chocolate)
- **Muestras por alimento**: 10
- **Dimensiones semánticas**: 7
  - `sensations` (sensaciones químicas)
  - `human_responses` (respuestas fisiológicas)
  - `temperature` (temperatura asociada)
  - `texture` (características de textura)
  - `emotions` (emociones evocadas)
  - `color` (color asociado)
  - `taste` (sabor básico)

<img width="1489" height="593" alt="image" src="https://github.com/user-attachments/assets/066709cc-c437-420c-a36f-114bd93234fe" />


<img width="1489" height="1474" alt="image" src="https://github.com/user-attachments/assets/ee9ac7f9-79db-4909-91f0-be392ab7073f" />

### Resultados

- Observamos una mayor variabilidad en las dimensiones de sensaciones químicas, respuestas fisiológicas y textura.  Estas presentan un mayor número de términos únicos entre las muestras generadas para `Chocolate`.
- Las dimensiones temperatura, color, emoción y sabor cuyo espacio de respuesta estaba delimitado por una lista  presentaron una alta consistencia.

> **Nota**: En una revisión con los expertos, se validó que las muestras generadas reflejaban las correspondencias crossmodales de experiencias sensoriales para el `food_item` evaluado.

#### Dataset Analizado
- **Total de muestras**: 300 observaciones
- **Modelos usado**: `gpt-4o-mini-2024-07-18`
- **Items de comida**: 30
- **Muestras por alimento**: 10
- **Dimensiones semánticas**: 7
  - `sensations` (sensaciones químicas)
  - `human_responses` (respuestas fisiológicas)
  - `temperature` (temperatura asociada)
  - `texture` (características de textura)
  - `emotions` (emociones evocadas)
  - `color` (color asociado)
  - `taste` (sabor básico)

<img width="1585" height="1573" alt="image" src="https://github.com/user-attachments/assets/c8ae623e-9dfa-4442-a3b4-09cf08394685" />

<img width="1490" height="593" alt="image" src="https://github.com/user-attachments/assets/53715fbe-881d-4788-a105-0f6be86d3455" />

> Más diversa: human_responses (0.075)
> Menos diversa: emotions (0.003)

***

## Fase 2: Elección del modelo generativo

- Generar muestras sintéticas para la totalidad `food_item` del [vocabulario de términos](https://github.com/audioreprompt-org/audio_reprompt/wiki/Cross-Modal-Prompt-Engineering#vocabularios-de-t%C3%A9rminos-culinarios) usando los modelos Chat-GPT4o y Chat-GPT5-nano.
- Evaluar la consistencia y coherencia de las respuestas generadas para cada `food_item` y cada modelo mediante ANOVA.



### ANOVA Fase 2

### Objetivos del Análisis

1. **Evaluar diferencias entre modelos**: Determinar si los modelos generan respuestas significativamente diferentes
2. **Analizar variabilidad por alimento**: Identificar si diferentes alimentos producen respuestas distintas
3. **Detectar interacciones**: Descubrir si el comportamiento del modelo varía según el tipo de alimento

---

## Estrategia Metodológica

### 1. Diseño Experimental

#### Dataset Analizado
- **Total de muestras**: 1,399 observaciones
- **Modelos comparados**: 2
  - `gpt-4o-mini-2024-07-18`
  - `gpt-5-nano-2025-08-07`
- **Items de comida**: 70 alimentos únicos
- **Muestras por alimento**: ~10 por modelo (~20 total)
- **Dimensiones semánticas**: 7
  - `sensations` (sensaciones químicas)
  - `human_responses` (respuestas fisiológicas)
  - `temperature` (temperatura asociada)
  - `texture` (características de textura)
  - `emotions` (emociones evocadas)
  - `color` (color asociado)
  - `taste` (sabor básico)


<img width="1480" height="480" alt="image" src="https://github.com/user-attachments/assets/71c66bd9-a894-4a2d-80b0-e47304f7c5a9" />


### 2. Tipo de ANOVA: Dos Vías (Two-Way ANOVA)

#### Justificación
Se eligió ANOVA de dos vías porque tenemos:
- **Dos factores independientes**:
  1. **Factor A**: `model_used` (2 niveles)
  2. **Factor B**: `food_item` (70 niveles)
- **Una variable dependiente**: Métricas numéricas extraídas de cada dimensión

#### Modelo Estadístico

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

### 3. Transformación de Datos: Texto a Numérico

Dado que las dimensiones son textuales (ej: "rich, creamy, aromatic"), se extrajeron las siguientes métricas cuantitativas:

| Métrica | Descripción | Interpretación |
|---------|-------------|----------------|
| **term_count** | Número de términos separados por underscore | Mayor = respuesta más detallada |
| **avg_term_length** | Longitud promedio de los términos | Mayor = términos más complejos |
| **unique_term_ratio** | Ratio de términos únicos / total | Mayor = mayor diversidad léxica |
| **total_char_length** | Longitud total de la cadena | Mayor = respuesta más extensa |

**Análisis principal**: Se utilizó `term_count` como variable dependiente primaria.

### 4. Efectos Analizados

#### A. Efecto Principal del Modelo
- **Hipótesis nula ($H_0$)**: $M_1=M_2$
- **Hipótesis alterna ($H_1$)**: $M1 \neq M_2$
- **Interpretación**: ¿Los modelos generan respuestas significativamente diferentes?

#### B. Efecto Principal del Alimento
- **Hipótesis nula ($H_0$)**: $A_i = A_j,\ \forall\, i, j \text{ con } i \ne j$
- **Hipótesis alterna ($H_1$)**: $\exists\, i, j \text{ con } A_i \ne A_j$
- **Interpretación**: ¿Los diferentes alimentos producen respuestas significativamente diferentes?

#### C. Efecto de Interacción
- **Hipótesis nula (H₀)**: No hay interacción modelo × alimento
- **Interpretación**: ¿El comportamiento del modelo depende del tipo de alimento?

### 5. Verificación de Supuestos

Para cada análisis se verificaron:

1. **Normalidad**: Test de Shapiro-Wilk por grupo
2. **Homogeneidad de varianzas**: Test de Levene
3. **Independencia**: Garantizada por el diseño experimental

**Nota**: El ANOVA es robusto ante violaciones moderadas de normalidad, especialmente con muestras grandes. En este caso tenemos una muestra de 1400 resultados.

### 6. Tamaño del Efecto (Effect Size)

Se calculó **Eta-cuadrado (η²)** para medir la magnitud práctica de las diferencias:

- **η² < 0.06**: Efecto pequeño
- **0.06 ≤ η² < 0.14**: Efecto mediano
- **η² ≥ 0.14**: Efecto grande

> **Importancia**: Un efecto estadísticamente significativo (p < 0.05) puede no ser prácticamente relevante si η² es pequeño.

### 7. Corrección por Comparaciones Múltiples

Con 7 dimensiones y 3 efectos por dimensión (21 pruebas estadísticas):
- **Nivel de significancia ajustado**: α = 0.05 / 21 ≈ 0.0024 (corrección de Bonferroni)
- **Enfoque práctico**: Reportar tanto significancia nominal (p < 0.05) como ajustada

### 8. Resultados:

Los resultados de la ANOVA por variable se pueden apreciar en la siguiente tabla:

> Significancia: grande p < 0.001, mediano p < 0.01, bajo p <= 0.05, p > 0.05 no significativo

| Dimensión | Efecto Principal (Model) | $p$ (Model) | $\eta^2$ (Model) | Efecto Principal (Food) | $p$ (Food) | $\eta^2$ (Food) | Interacción Model $\times$ Food | $p$ (Interacción) | $\eta^2$ (Interacción) | Interpretación General |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Sensations** | F = 4.15 | 0.0419 | 0.0019 (pequeño) | F = 0.22 | 1.0000 | 0.0069 (pequeño) | F = 1.30 | 0.0548 | 0.0406 (pequeño) | Efecto pequeño del modelo; sin efecto del alimento |
| **Human Responses** | F = 1.08 | 0.2982 | 0.0006 (pequeño) | F = 1.60 | 0.0017 | 0.0636 (mediano) | F = 3.29 | 1.34e-16 | 0.1307 (mediano) | Efecto del alimento y de la interacción |
| **Temperature** | F = 23.46 | 1.43e-06 | 0.0114 (pequeño) | F = 0.08 | 1.0000 | 0.0025 (pequeño) | F = 3.88 | 7.50e-22 | 0.1283 (mediano) | Efecto del modelo y de la interacción |
| **Texture** | F = 17.33 | 3.36e-05 | 0.0085 (pequeño) | F = 0.62 | 0.9933 | 0.0208 (pequeño) | F = 3.53 | 1.06e-18 | 0.1183 (mediano) | Efecto del modelo y de la interacción |
| **Emotions** | F = 0.31 | 0.5808 | 0.0002 (pequeño) | F = 0.01 | 1.0000 | 0.0004 (pequeño) | F = 1.87 | 3.59e-05 | 0.0890 (mediano) | Sin efecto principal; interacción moderada |
| **Color** | F = 12.17 | 5.04e-04 | 0.0061 (pequeño) | F = 3.34 | 5.61e-17 | 0.1143 (mediano) | F = 3.44 | 6.12e-18 | 0.1180 (mediano) | Efectos significativos de alimento e interacción |
| **Taste** | F = 98.14 | 2.55e-22 | 0.0336 (pequeño) | F = 7.50 | 1.80e-55 | 0.1744 (grande) | F = 6.26 | 4.87e-44 | 0.1455 (grande) | Efectos significativos y grandes en todas las fuentes |

En general, se evidencia que:
- El modelo generativo tiene un efecto significativo en las respuestas de **temperature, texture, color y taste**, aunque ese efecto efecto es pequeño, dado que el $\eta<0.04$.
- El tipo de alimento muestra un efecto relevante principalmente en las respuestas de **human_responses, color y taste** con efectos medianos a grandes.
- Las interacciones entre modelo y alimento fueron significativas en la mayoría de respuestas a excepción de sensations, indicando que las respuestas del de los modelos dependen del tipo de alimento.
- Los mayores tamaños de efecto se observaron en taste, lo que indica que la respuesta gustativa es la más sensible para diferenciar el estiloo generativo de los modelos.


<img width="1979" height="1176" alt="image" src="https://github.com/user-attachments/assets/9b547382-d0d7-4a6b-b2b7-dda4f9a9d04d" />

> Significancia: *** p<0.001, ** p<0.01, * p<0.05, ns = no significativo

### 9. Análisis Adicionales:

Adicional al ANOVA, se realizaron análisis visuales sobre las respuestas de los modelos:

**Nube de palabras:**

<img width="966" height="253" alt="image" src="https://github.com/user-attachments/assets/889afefa-518a-471c-abdd-2c616f63cf26" />

Tambien se realizó un análisis de coherencia semántica entre los términos dentro de una respuesta y sobre la consistencia la cual mide la estabilidad de las respuestas del modelo frente a diferentes entradas del mismo alimento. Estos análisis se realizaron sobre los 
El serultado se puede apreciar en la siguiente imagen:

<img width="581" height="384" alt="image" src="https://github.com/user-attachments/assets/39a7ce22-c939-4d28-8740-0f1a9d226a30" />

De lo cual concluimos que:

- Ambos modelos tienen valores bajos ($<0.03$), lo cual indica que las respuestas son diversas o semánticamente dispersas, algo esperable en modelos generativos.
- El modelo GPT5 nano muestra un aumento leve ($+0.0048$ 0.021 vs 0.016) lo que sugiere mayor cohesión semántica en sus respuestas.
- El modelo GPT4 logra una consistencia más alta (0.53 vs 0.44) lo cual indica que sus respuestas son más uniformes.
- El modelo GPT5, aunque es levemente más coherente, presenta mayor variabilidad, ya que sus descriptores fluctúan más entre alimentos.

