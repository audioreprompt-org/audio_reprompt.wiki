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