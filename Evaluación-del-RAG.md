## 1. Introducción

En esta sección se presenta una evaluación cuantitativa del sistema Retrieval-Augmented Generation (RAG) aplicado al dominio de food embeddings. El objetivo es analizar hasta qué punto el sistema es capaz de recuperar food_items relevantes a partir de dos tipos de representaciones semánticas:

Embeddings de los prompts completos, que incluyen descripción, contexto y referencias culinarias.

Embeddings de las comidas explícitamente mencionadas, sin el contexto adicional del prompt.

La comparación permite determinar si el contexto lingüístico afecta la precisión de la recuperación y si las representaciones puras del concepto alimenticio capturan mejor la semántica requerida para el RAG.

## 2. Hipótesis Evaluadas

H1 — Los embeddings de los prompts base presentan menor similitud con los food_items relevantes debido al ruido contextual.
H2 — Los embeddings de comidas puras (sin contexto) deben mostrar mayor similitud, especialmente cuando existe coincidencia directa comida ↔ food_item.

## 3. Resultados:

**Similitud entre prompts y food_items recuperados**
| Métrica | Valor     |
|--------|-----------|
| mean   | 0.345726  |
| std    | 0.062627  |
| min    | 0.180168  |
| 25%    | 0.304838  |
| 50%    | 0.340460  |
| 75%    | 0.384702  |
| max    | 0.725170  |

**Similitud entre comidas explícitas y food_items recuperados**
| Métrica | Valor     |
|--------|-----------|
| mean   | 0.457930  |
| std    | 0.083805  |
| min    | 0.297194  |
| 25%    | 0.403025  |
| 50%    | 0.449811  |
| 75%    | 0.496535  |
| max    | 0.944908  |

## 4. Análisis y Discusión
** Diferencias globales entre prompts y comidas**

Los resultados muestran diferencias marcadas entre ambos tipos de embeddings:

* El valor medio aumenta de 0.35 → 0.46, lo cual representa un incremento del 31% en similitud.

* El rango máximo pasa de 0.72 → 0.94, indicando que algunas comidas son excepcionalmente bien representadas por sus embeddings puros.

* La mediana sube de 0.34 → 0.45, reforzando que la mejora no se debe solo a casos extremos.

**Conclusión parcial:** el contexto del prompt introduce ruido semántico que aleja su embedding del concepto alimenticio puro, reduciendo la similitud con los food_items correctos.


