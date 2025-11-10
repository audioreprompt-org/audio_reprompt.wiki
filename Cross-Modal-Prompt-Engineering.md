# Vocabularios de términos culinarios

## Daily Food Nutrition Dataset

Fuente: [Kaggle](https://www.kaggle.com/datasets/adilshamim8/daily-food-and-nutrition-dataset)

>This dataset is not to be taken seriously. It has been synthetically generated to simulate real-world dietary records and reflects diverse food intake patterns through a randomized data generation process. It includes food categories, meal types, and nutritional values based on general nutritional guidelines and publicly available food databases.

>Dataset Overview:
The Daily Food & Nutrition Dataset is designed for health-related machine learning models to analyze dietary patterns, nutritional intake, and their impact on health. This dataset contains 10,000 records of food intake data from 1,000 unique users, covering a wide variety of food items and their nutritional values.

***Ejemplo de la entrada***

Food_Item | Category | Meal_Type
-- | -- | --
Eggs | Meat | Lunch
Apple | Fruits | Lunch
Chicken Breast | Meat | Breakfast
Banana | Fruits | Snack
Banana | Fruits | Lunch

### Vocabulario Daily Food Nutrition

Este vocabulario aporta términos únicos de alimentos asociados a momentos del día en que se consumen alimentos como el desayuno, almuerzo, cena, snack. También asocia estos términos a categorías que permiten establecer la naturaleza o composición del alimento, como bebidas, lácteos, carnes, etc.

El vocabulario está compuesto por listas únicas de (Unique_Food_Terms) agrupadas por tipo de comida (Meal Type) y categoría (Beverages, Dairy, Meat, etc).

Category | Meal_Type | Unique_Food_Terms
-- | -- | --
Beverages | Breakfast | [Water, Green Tea, Milkshake, Coffee, Orange Juice]
Beverages | Dinner | [Orange Juice, Coffee, Milkshake, Water, Green Tea]
Beverages | Lunch | [Milkshake, Coffee, Green Tea, Water, Orange Juice]
Beverages | Snack | [Orange Juice, Water, Green Tea, Milkshake, Coffee]
Dairy | Breakfast | [Cheese, Butter, Paneer, Milk, Yogurt]

## Food Nutrition Dataset

Fuente: [Kaggle](https://www.kaggle.com/datasets/utsavdey1410/food-nutrition-dataset/data)

>Overview:
The Comprehensive Nutritional Food Database provides detailed nutritional information for a wide range of food items commonly consumed around the world. This dataset aims to support dietary planning, nutritional analysis, and educational purposes by providing extensive data on the macro and micronutrient content of foods.

***Vocabulario generado***

Este vocabulario aporta términos únicos de alimentos procesados y no procesados disponibles para consumo.

|food
|--
|cream cheese
|neufchatel cheese
|requeijao cremoso light catupiry
|ricotta cheese
|cream cheese low fat


## Food.com - Recipes and Reviews Dataset

Fuente [Kaggle](https://www.kaggle.com/datasets/irkaal/foodcom-recipes-and-reviews)

>Overview: The recipes dataset contains 522,517 recipes from 312 different categories. This dataset provides information about each recipe like cooking times, servings, ingredients, nutrition, instructions, and more.


***Vocabulario generado***

Este vocabulario aporta parejas llave-valor donde la llave es el nombre de la receta y el valor es una lista de ingredientes.  Cada receta representa un alimento preparado, compuesto de otros alimentos "primarios".

TBD

# Plantillas de propmts

## Base

```
I will give you a food item name. I want you map the top 3 main produced sensations 
based on chemical flavor profile. From there, find out the top 3 human emotional responses. 
Finally, map each identified emotion to a temperature and texture caption.
``` Food Item: {}```
Respond only with a concatenate string with captions for: senstations, human responses, temperature and texture. Each caption separated by coma and each dimension separated by a pipe
```

## Variación 1

```
I will give you a food item name, compounded by Category, Meal Type, and Unique Food Terms. I want you to map the top 3 main produced sensations based on the chemical flavor profile. From there, find out the top 3 human emotional responses. Finally, map each identified emotion to a temperature and texture caption.
``` Food Item: {}```
Respond only with a concatenate string with captions for: senstations, human responses, temperature and texture. Each caption separated by coma and each dimension separated by a pipe
```

### Etiquetas generadas

Las siguientes etiquetas fueron generadas reemplazando la variable `{}` con los términos del vocabulario [Daily Food Nutrition Dataset](#vocabulario-daily-food-nutrition).  Por ejemplo:

``` Food Item: Beverages | Breakfast |[Water, Green Tea, Milkshake, Coffee, Orange Juice]``` 

# ANOVA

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

### 3. Transformación de Datos: Texto → Numérico

Dado que las dimensiones son textuales (ej: "rich_creamy_aromatic"), se extrajeron las siguientes métricas cuantitativas:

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
- **Interpretación**: Las respuestas de los modelos son significativamente diferentes con respecto al número de términos

#### B. Efecto Principal del Alimento
- **Hipótesis nula ($H_0$)**: $A_i = A_j,\ \forall\, i, j \text{ con } i \ne j$
- **Hipótesis alterna ($H_1$)**: $\exists\, i, j \text{ con } A_i \ne A_j$
- **Interpretación**: Al menos un alimento produce una respuesta significativamente diferente en las variables analizadas, lo que indica que el tipo de alimento tiene un efecto significativo sobre la respuesta generada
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


| Dimensión        | Efecto Principal (Model) | p (Model) | η² (Model) | Efecto Principal (Food) | p (Food) | η² (Food) | Interacción Model×Food | p (Interacción) | η² (Interacción) | Interpretación General |
|------------------|---------------------------|------------|-------------|--------------------------|------------|-------------|-------------------------|-------------------|---------------------|
| **Sensations**     | F = 4.15  | 0.0419 | 0.0019 (pequeño) | F = 0.22  | 1.0000 | 0.0069 (pequeño) | F = 1.30  | 0.0548 | 0.0406 (pequeño) | Efecto pequeño del modelo; sin efecto del alimento |
| **Human Responses**| F = 1.08  | 0.2982 | 0.0006 (pequeño) | F = 1.60  | 0.0017 | 0.0636 (mediano) | F = 3.29  | 1.34e-16 | 0.1307 (mediano) | Efecto del alimento y de la interacción |
| **Temperature**    | F = 23.46 | 1.43e-06 | 0.0114 (pequeño) | F = 0.08 | 1.0000 | 0.0025 (pequeño) | F = 3.88 | 7.50e-22 | 0.1283 (mediano) | Efecto del modelo y de la interacción |
| **Texture**        | F = 17.33 | 3.36e-05 | 0.0085 (pequeño) | F = 0.62 | 0.9933 | 0.0208 (pequeño) | F = 3.53 | 1.06e-18 | 0.1183 (mediano) | Efecto del modelo y de la interacción |
| **Emotions**       | F = 0.31  | 0.5808 | 0.0002 (pequeño) | F = 0.01 | 1.0000 | 0.0004 (pequeño) | F = 1.87 | 3.59e-05 | 0.0890 (mediano) | Sin efecto principal; interacción moderada |
| **Color**          | F = 12.17 | 5.04e-04 | 0.0061 (pequeño) | F = 3.34 | 5.61e-17 | 0.1143 (mediano) | F = 3.44 | 6.12e-18 | 0.1180 (mediano) | Efectos significativos de alimento e interacción |
| **Taste**          | F = 98.14 | 2.55e-22 | 0.0336 (pequeño) | F = 7.50 | 1.80e-55 | 0.1744 (grande) | F = 6.26 | 4.87e-44 | 0.1455 (grande) | Efectos significativos y grandes en todas las fuentes |

En general, se evidencia que:
- El modelo generativo tiene un efecto significativo en las respuestas de **temperature, texture, color y taste**, aunque ese efecto efecto es pequeño, dado que el $\eta<0.04.
- El tipo de alimento muestra un efecto relevante principalmente en las respuestas de **human_responses, color y taste** con efectos medianos a grandes.
- Las interacciones entre modelo y alimento fueron significativas en la mayoría de respuestas a excepción de sensations, indicando que las respuestas del de los modelos dependen del tipo de alimento.
- Los mayores tamaños de efecto se observaron en taste, lo que indica que la respuesta gustativa es la más sensible para diferenciar el estiloo generativo de los modelos.

### 9. Análisis Adicionales:

Adicional al ANOVA, se realizaron análisis visuales sobre las respuestas de los modelos:

**Nube de palabras:**
<img width="966" height="253" alt="image" src="https://github.com/user-attachments/assets/889afefa-518a-471c-abdd-2c616f63cf26" />

Tambien se realizó un análisis de coherencia semántica entre los términos dentro de una respuesta y sobre la consistencia la cual mide la estabilidad de las respuestas del modelo frente a diferentes entradas del mismo alimento. 
El serultado se puede apreciar en la siguiente imagen:
<img width="581" height="384" alt="image" src="https://github.com/user-attachments/assets/39a7ce22-c939-4d28-8740-0f1a9d226a30" />

De lo cual tenemos que:
- Ambos modelos tienen valores bajos ($<0.03$), lo cual indica que las respuestas son diversas o semánticamente dispersas, algo esperable en modelos generativos.
- El modelo GPT5 nano muestra un aumento leve ($+0.0048$) lo que sugiere mayor cohesión semántica en sus respuestas.
- El modelo GPT4 logra una consistencia más alta (0.53 vs 0.44) lo cual indica que sus respuestas son más uniformes.
- El modelo GPT5, aunque es levemente más coherente, presenta mayor variabilidad, ya que sus descriptores fluctúan más entre alimentos,

