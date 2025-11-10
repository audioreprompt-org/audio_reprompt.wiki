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
- **Hipótesis alterna ($H_1$)**: $\exists\, i, j \text{ con } a_i \ne a_j$
- **Interpretación**: Los alimentos tienen un impacto significativo sobre la respuesta generada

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

Resultados:
