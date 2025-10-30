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

Se usó el modelo GPT-5

1. **Beverages, Breakfast**  
Clean-refreshing, Bitter-earthy, Sweet-citrusy | Calm-focus, Comfort-nostalgia, Energized-optimism | Cool-crisp, Warm-creamy, Bright-smooth  

2. **Beverages, Dinner**  
Sweet-citrusy, Bitter-roasted, Creamy-sweet | Relaxed-content, Reflective-warmth, Invigorated-alert | Cool-bright, Warm-bold, Smooth-rich  

3. **Beverages, Lunch**  
Creamy-sweet, Bitter-earthy, Refreshing-light | Comfort-indulgence, Focused-calm, Uplifted-fresh | Smooth-cool, Warm-balanced, Crisp-light  

4. **Beverages, Snack**  
Sweet-citrusy, Clean-refreshing, Bitter-earthy | Cheerful-energized, Calm-focus, Comfort-nostalgia | Bright-smooth, Cool-crisp, Warm-creamy  

5. **Dairy, Breakfast**  
Savory-rich, Creamy-mild, Tangy-fresh | Comforting-homely, Nurtured-calm, Cheerful-light | Warm-soft, Smooth-creamy, Cool-bright  

6. **Dairy, Dinner**  
Tangy-fresh, Creamy-mild, Buttery-rich | Relaxed-soothed, Comfort-nostalgia, Content-warm | Cool-smooth, Warm-soft, Rich-silky  

7. **Dairy, Lunch**  
Savory-rich, Buttery-smooth, Creamy-mild | Comforting-homely, Relaxed-content, Cheerful-light | Warm-soft, Silky-rich, Smooth-creamy  

8. **Dairy, Snack**  
Tangy-fresh, Buttery-rich, Savory-creamy | Cheerful-light, Comfort-nostalgia, Relaxed-soothed | Cool-bright, Warm-soft, Smooth-creamy  

9. **Fruits, Breakfast**  
Crisp-sweet, Juicy-fresh, Tangy-bright | Energized-optimism, Cheerful-joy, Refreshed-light | Cool-crisp, Bright-smooth, Juicy-fresh  

10. **Fruits, Dinner**  
Sweet-juicy, Tangy-bright, Crisp-fresh | Relaxed-content, Cheerful-joy, Light-uplifted | Smooth-bright, Cool-fresh, Crisp-light  

11. **Fruits, Lunch**  
Crisp-sweet, Creamy-soft, Tangy-bright | Comfort-indulgence, Cheerful-joy, Energized-light | Cool-crisp, Smooth-soft, Bright-fresh  

12. **Fruits, Snack**  
Creamy-soft, Tangy-bright, Crisp-sweet | Cheerful-joy, Energized-light, Comfort-indulgence | Smooth-soft, Bright-fresh, Cool-crisp  

13. **Grains, Breakfast**  
Nutty-earthy, Warm-hearty, Mild-sweet | Comfort-grounded, Energized-steadfast, Calm-focus | Warm-soft, Hearty-chewy, Smooth-light  

14. **Grains, Dinner**  
Nutty-earthy, Chewy-hearty, Mild-sweet | Relaxed-content, Comfort-grounded, Steady-calm | Warm-soft, Hearty-rich, Smooth-light  

15. **Grains, Lunch**  
Nutty-earthy, Mild-sweet, Hearty-soft | Comfort-grounded, Energized-steadfast, Relaxed-content | Warm-soft, Smooth-light, Hearty-chewy  

16. **Grains, Snack**  
Nutty-earthy, Chewy-soft, Mild-sweet | Calm-focus, Comfort-grounded, Relaxed-content | Warm-soft, Hearty-light, Smooth-balanced  

17. **Meat, Breakfast**  
Savory-umami, Rich-protein, Smoky-warm | Energized-strong, Comfort-grounded, Satisfied-bold | Warm-hearty, Juicy-rich, Firm-savory  

18. **Meat, Dinner**  
Rich-umami, Savory-juicy, Smoky-bold | Relaxed-satisfied, Comfort-grounded, Strong-energized | Warm-hearty, Juicy-rich, Bold-firm  

19. **Meat, Lunch**  
Savory-umami, Rich-protein, Smoky-warm | Comfort-grounded, Energized-strong, Satisfied-bold | Warm-hearty, Juicy-rich, Firm-savory  

20. **Meat, Snack**  
Rich-umami, Smoky-bold, Savory-juicy | Bold-satisfied, Comfort-grounded, Energized-strong | Warm-hearty, Juicy-rich, Firm-savory  

21. **Snacks, Breakfast**  
Crunchy-nutty, Sweet-indulgent, Salty-savory | Cheerful-joy, Comfort-indulgence, Energized-playful | Crisp-light, Smooth-rich, Crunchy-bold  

22. **Snacks, Dinner**  
Crunchy-nutty, Salty-savory, Sweet-indulgent | Relaxed-playful, Comfort-indulgence, Cheerful-joy | Crisp-light, Bold-crunchy, Smooth-rich  

23. **Snacks, Lunch**  
Sweet-indulgent, Crunchy-nutty, Salty-savory | Cheerful-joy, Comfort-indulgence, Energized-playful | Smooth-rich, Crisp-light, Bold-crunchy  

24. **Snacks, Snack**  
Sweet-indulgent, Crunchy-nutty, Salty-savory | Cheerful-joy, Comfort-indulgence, Playful-light | Smooth-rich, Crisp-light, Bold-crunchy  

25. **Vegetables, Breakfast**  
Green-earthy, Fresh-crisp, Sweet-mild | Energized-light, Calm-focus, Cheerful-fresh | Cool-crisp, Bright-fresh, Smooth-light  

26. **Vegetables, Dinner**  
Sweet-earthy, Juicy-fresh, Mild-savory | Relaxed-content, Comfort-grounded, Cheerful-light | Warm-soft, Bright-fresh, Smooth-light  

27. **Vegetables, Lunch**  
Green-earthy, Hearty-soft, Sweet-mild | Comfort-grounded, Energized-light, Calm-focus | Warm-soft, Cool-crisp, Smooth-light  

28. **Vegetables, Snack**  
Sweet-earthy, Hearty-soft, Fresh-crisp | Cheerful-light, Comfort-grounded, Energized-fresh | Warm-soft, Cool-crisp, Bright-fresh  
