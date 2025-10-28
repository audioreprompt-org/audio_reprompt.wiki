# Experimentación de generación de música y CLAP

## MusicGen

MusicGen es un modelo Transformer autorregresivo de una sola etapa capaz de generar muestras de música de alta calidad acondicionadas sobre descripciones de texto o indicaciones de audio. Las descripciones de texto pasan a través de un modelo de codificador de texto congelado para obtener un secuencia de representaciones de estados ocultos. Luego, MusicGen se entrena para predecir tokens de audio discretos, o códigos de audio, condicionado a estos estados ocultos. Estos tokens de audio luego se decodifican utilizando un modelo de compresión de audio, como EnCodec, para recuperar la forma de onda de audio.

MusicGen es compatible con dos modos de generación: codicioso y de muestreo. En la práctica, el muestreo conduce a resultados significativos mejores resultados que codicioso, por lo que fomentamos el uso del modo de muestreo siempre que sea posible. El muestreo está habilitado de forma predeterminada, y se puede especificar explícitamente configurando do_sample=True.

La generación está limitada por las incrustaciones posicionales sinusoidales a entradas de 30 segundos. Es decir, MusicGen no puede generar más más de 30 segundos de audio (1503 tokens) y el audio de entrada pasado por Audio-Prompted Generation contribuye a este límite, por lo que Dada una entrada de 20 segundos de audio, MusicGen no puede generar más de 10 segundos de audio adicional.

Actualmente el proyecto implementó:

```
from transformers import pipeline
import scipy

synthesiser = pipeline("text-to-audio", "csc-unipd/tasty-musicgen-small")

music = synthesiser("sweet music for fine restaurents", forward_params={"do_sample": True})

scipy.io.wavfile.write("musicgen_out.wav", rate=music["sampling_rate"], data=music["audio"])
```

[Link](https://huggingface.co/csc-unipd/tasty-musicgen-small)

El pipeline("text-to-audio") de Hugging Face no documenta explícitamente todos los valores por defecto en la página del modelo, sino que los hereda internamente del objeto MusicGen de Audiocraft (Meta), que es la base del modelo tasty-musicgen-small.

En el synthesiser se carga internamente una clase llamada MusicgenForConditionalGeneration (de transformers) que a su vez utiliza el backend de Audiocraft.

```
synthesiser = pipeline("text-to-audio", "csc-unipd/tasty-musicgen-small")
```

El diccionario forward_params se pasa como argumentos del método .generate(), el cual hereda los parámetros estándar de generación de Hugging Face.

```
music = synthesiser("sweet music for fine restaurents", forward_params={"do_sample": True})
```

## Data: Base Prompts

### Experimentación con parámetro de do_sample = False

#### Contexto

do_sample es un parámetro del modelo generativo tasty-musicgen-small, que indica si el modelo debe muestrear aleatoriamente las próximas predicciones o tomar siempre la más probable.

1. do_sample=False (determinista)

- El modelo no hace muestreo estocástico.

En cada paso, selecciona el token o frame de audio más probable. Resultado:

- Generación idéntica si se repite el mismo prompt.

- Audio más “seguro” o “predecible”.

- Menor creatividad y variabilidad, pero más reproducible.

2. do_sample=True (estocástico)

El modelo introduce aleatoriedad controlada: elige el siguiente token o frame de acuerdo a una distribución de probabilidad. Resultado:

- Cada vez que generes el mismo prompt, obtendrás una variación diferente.

- Mayor diversidad y expresividad en los audios.

- Ligeras diferencias de duración, timbre o progresión melódica.

#### Justificación

Confirmar el impacto que tiene el parámetro en la generación de las piezas musicales para los cuatro prompts base. En este caso se realiza la prueba de generar 5 piezas musicales por cada sabor, el resultado esperado es que no se presente variabilidad entre los audios por cada sabor, debido a que comparten el mismo prompt base. El objetivo de la actividad 1 es generar 25 audios distintos por cada sabor, de esta forma, se puede confirmar la importancia de tener este parámetro en True.

Adicionalmente:

MusicGen es compatible con dos modos de generación: codicioso y de muestreo. En la práctica, el muestreo conduce a resultados significativos mejores resultados que codicioso, por lo que fomentamos el uso del modo de muestreo siempre que sea posible. El muestreo está habilitado de forma predeterminada, y se puede especificar explícitamente configurando do_sample=True.

[Link](https://huggingface.co/docs/transformers/main/model_doc/musicgen)

#### Resultados

Los audios generados no presentan variabilidad, son los audios exactamente iguales, adicionalmente, las notas parecen constante, como si no lograran capturar la solicitud del prompt. 

### ¿Es necesario variar los otros parámetros del sintentizador?

#### Contexto

Para esta prueba es necesario que do_sample = True

Cuando do_sample=False, el modelo no “explora” diferentes posibilidades:

- Solo elige el token (o frame) más probable en cada paso de generación.

- Es un proceso determinista: con el mismo prompt, siempre obtendrás el mismo audio.

- Ignora cualquier parámetro de muestreo como temperature, top_k o top_p.

Los otros parámetros corresponden a:

Parámetro | Descripción | Efecto
-- | -- | --
do_sample | Activa o desactiva el muestreo aleatorio. | Si está en False, ignora los otros parámetros de muestreo (como temperature).
temperature | Controla la “suavidad” de la distribución de probabilidad. | Valores altos (≈1.0–1.5) → más creatividad; bajos (≈0.3–0.7) → más conservador.
top_k | Limita el muestreo a los k tokens más probables. | Reduce ruido, mantiene variedad controlada.
top_p (nucleus sampling) | Similar a top_k, pero selecciona tokens cuya probabilidad acumulada ≤ p. | Muy usado: top_p=0.9 da resultados balanceados.
max_new_tokens / max_length | Longitud máxima del audio generado (en “frames” o tokens). | Determina duración.
guidance_scale (si usa classifier-free guidance) | Controla cuánto sigue el modelo al texto frente a la creatividad libre. | Alto → más literal; bajo → más libre.

Pero si queremos replicar el experimento de Spanio con los prompts base, lo recomendable es utilizar la configuración por defecto, actualmente es la que maneja el proyecto:

<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/7de5a01b-cfad-454e-8083-cbf6b0ae8a1a" />

<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/c96d4df8-b8f0-40f1-b1d9-e5e6d8c3c9e0" />

### Experimentación con parámetro de enable_fusion = True de CLAP

#### Contexto

CLAP (“Contrastive Language-Audio Pretraining”) es un modelo cross-modal que aprende una representación compartida entre texto y audio.

Internamente, el modelo tiene dos encoders:

- Text Encoder: convierte texto en embeddings.

- Audio Encoder: convierte audio en embeddings.

La opción enable_fusion controla si se combinan (fusionan) ambas representaciones durante la inferencia o si se usan de manera independiente, como en el entrenamiento contrastivo original.

##### enable_fusion=False

Modo clásico (contrastivo puro)

- Cada modalidad se procesa por separado.
- Los embeddings de texto y audio se obtienen de sus respectivos encoders sin mezcla.

Se usa cuando:

- Quieres medir la similitud entre texto y audio directamente (por ejemplo, CLAPScore).

- Buscas evaluar correspondencia semántica entre descripciones y sonidos.

- No necesitas que una modalidad condicione a la otra durante la codificación.

Ideal para evaluación cuantitativa (text–audio similarity).

No agrega información contextual entre modalidades.

##### enable_fusion=True

Modo fusión multimodal (late fusion)

- El modelo combina embeddings de texto y audio internamente, generando una representación más contextual o con conocimiento cruzado entre modalidades.

Se usa cuando:

- Quieres obtener embeddings enriquecidos que integren información conjunta.

- Buscas analizar coherencia multimodal (cómo el audio “responde” al texto).

- Se necesita robustez ante variaciones (por ejemplo, para clasificación conjunta audio+texto o generación condicionada).

Útil para evaluaciones perceptuales o contextuales.

Puede “homogeneizar” los resultados, perdiendo contraste entre prompts distintos (como observaste empíricamente).





  




