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

***Vocabulario generado***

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

```
I will give you a food item name. I want you map the top 3 main produced sensations 
based on chemical flavor profile. From there, find out the top 3 human emotional responses. 
Finally, map each identified emotion to a temperature and texture caption.
``` Food Item: {}```
Respond only with a concatenate string with captions for: senstations, human responses, temperature and texture. Each caption separated by coma and each dimension separated by a pipe
```

