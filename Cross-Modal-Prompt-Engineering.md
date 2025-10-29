# Vocabularios de términos culinarios

## Daily Food Nutrition Dataset

Fuente: [Kaggle](https://www.kaggle.com/datasets/adilshamim8/daily-food-and-nutrition-dataset)

>This dataset is not to be taken seriously. It has been synthetically generated to simulate real-world dietary records and reflects diverse >food intake patterns through a randomized data generation process. It includes food categories, meal types, and nutritional values based on >general nutritional guidelines and publicly available food databases.

>Dataset Overview:
>The Daily Food & Nutrition Dataset is designed for health-related machine learning models to analyze dietary patterns, nutritional intake, >and their impact on health. This dataset contains 10,000 records of food intake data from 1,000 unique users, covering a wide variety of food >items and their nutritional values.

***Ejemplo de la entrada***

Food_Item | Category | Meal_Type
-- | -- | --
Eggs | Meat | Lunch
Apple | Fruits | Lunch
Chicken Breast | Meat | Breakfast
Banana | Fruits | Snack
Banana | Fruits | Lunch

***Vocabulario generado***

Este vocabulario aporta términos únicos asociados a momentos del día en que se consumen alimentos como el desayuno, almuerzo, cena, snack. También asocia estos términos a categorías que permiten establecer la naturaleza o composición del alimento como bebidas, lacteos, carnes, etc.

El vocabulario está compuesto por listas únicas de (Unique_Food_Terms) agrupadas por tipo de comida (Meal Type) y categoría (Beverages, Dairy, Meat, etc).

Category | Meal_Type | Unique_Food_Terms
-- | -- | --
Beverages | Breakfast | [Water, Green Tea, Milkshake, Coffee, Orange Juice]
Beverages | Dinner | [Orange Juice, Coffee, Milkshake, Water, Green Tea]
Beverages | Lunch | [Milkshake, Coffee, Green Tea, Water, Orange Juice]
Beverages | Snack | [Orange Juice, Water, Green Tea, Milkshake, Coffee]
Dairy | Breakfast | [Cheese, Butter, Paneer, Milk, Yogurt]

