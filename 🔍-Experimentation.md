# Experimentación de generación de música y CLAP

## 1. Base Prompts


### Experimentación con parámetro de do_sample

#### Contexto

do_sample es un parámetro del modelo generativo tasty-musicgen-small, que indica si el modelo debe muestrear aleatoriamente las próximas predicciones o tomar siempre la más probable.

1. do_sample=False (determinista)

- El modelo no hace muestreo estocástico.

En cada paso, selecciona el token o frame de audio más probable. Resultado:

- Generación idéntica si se repite el mismo prompt.

- Audio más “seguro” o “predecible”.

- Menor creatividad y variabilidad, pero más reproducible.

2. do_sample=True → estocástico

El modelo introduce aleatoriedad controlada: elige el siguiente token o frame de acuerdo a una distribución de probabilidad. Resultado:

- Cada vez que generes el mismo prompt, obtendrás una variación diferente.

- Mayor diversidad y expresividad en los audios.

- Ligeras diferencias de duración, timbre o progresión melódica.

#### Justificación

Confirmar el impacto que tiene el parámetro en la generación de las piezas musicales para los cuatro prompts base. En este caso se realiza la prueba de generar 5 piezas musicales por cada sabor, el resultado esperado es que no se presente variabilidad entre los audios por cada sabor, debido a que comparten el mismo prompt base. El objetivo de la actividad 1 es generar 25 audios distintos por cada sabor, de esta forma, se puede confirmar la importancia de tener este parámetro en True.

  




