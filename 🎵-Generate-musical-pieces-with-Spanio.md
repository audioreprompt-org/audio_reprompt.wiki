# Generate musical pieces with Spanio

## Justificación

Como punto de partida para el desarrollo del sistema inteligente de diseño y validación de prompts musicales, la primera actividad consistió en replicar experimentalmente las condiciones originales bajo las cuales fue evaluado el modelo tasty-musicgen-small (Spanio et al., 2025). Este proceso busca establecer una línea base de validación que sirva como referencia objetiva para las fases posteriores del proyecto, centradas en el enriquecimiento y evaluación automatizada de descriptores textuales.

## Metodología

Durante el desarrollo de esta actividad se abordaron dos aspectos técnicos principales:

### 1. Generación automatizada de piezas musicales a partir de descriptores de sabor

Los prompts empleados en esta etapa siguen la plantilla:
"<sabor> music, ambient for fine restaurants",
donde <sabor> corresponde a los descriptores sweet, salty, bitter y sour.

Estos términos funcionan como ejes semánticos controlados, diseñados para evaluar la capacidad del modelo de generar variaciones expresivas y coherentes a partir de conceptos sensoriales simples y claramente delimitados.

Para ello, se implementó un mecanismo automatizado de generación controlada de piezas musicales que, empleando el modelo afinado tasty-musicgen-small, produce 25 variaciones por descriptor. Con el fin de lograr que el modelo presentara una mayor creatividad y variabilidad en las salidas generadas, se habilitó un muestreo estocástico durante el proceso de inferencia. 

En conjunto, establece una línea base de referencia que permitirá comparar, en etapas posteriores, la efectividad de los prompts enriquecidos frente a los originales.

### 2. Evaluación de pesos para la extracción de embeddings

Se llevó a cabo un experimento de validación para analizar el impacto de diferentes configuraciones de pesos dentro del wrapper de CLAP en la extracción de embeddings de texto y audio, utilizados para el cálculo del CLAPScore. En particular, se compararon los pesos por defecto con pesos especializados para música, con el objetivo de examinar cómo la especialización del modelo influye en la consistencia semántica entre descriptores textuales y piezas musicales.

Este análisis permitió observar el efecto que tiene la exposición del modelo a escenarios más específicos del dominio musical, aportando información relevante sobre la precisión y sensibilidad del cálculo de similitud cross-modal.

Finalmente, las piezas musicales generadas fueron procesadas para la extracción de embeddings y almacenadas en una base de datos, con el fin de habilitar su uso posterior en el cálculo de métricas cross-modales y en la validación comparativa de los resultados obtenidos en etapas subsiguientes del pipeline.

## Resultados

Para la experimentación se utilizó una semilla de aleatoriedad para reproducir y comparar más fácilmente los resultados y observar el comportamiento del CLAP score.  Esta semilla de aleatoriedad no será usada en el pipeline de producción.

<img width="989" height="500" alt="image" src="https://github.com/user-attachments/assets/9924a1d5-f5da-49db-bf16-6350c69ed9ad" />

Estadísticas:

El cambio de pesos en el wrapper de CLAP produce una variación significativa en la distribución de los CLAPScores, lo que evidencia que la especialización del modelo afecta la forma en que se mide la similitud semántica entre texto y audio.

- Con los pesos por defecto (BASE PROMPTS), los scores presentan una mayor amplitud de valores (std promedio ≈ 0.124) y una polarización positiva en el descriptor sweet, lo que sugiere una mayor sensibilidad a ciertos términos semánticos.

- En contraste, los pesos especializados para música (MUSIC AUDIOSET) muestran menor dispersión (std promedio ≈ 0.060) y una contracción del rango de valores, lo que indica una evaluación más estable y consistente, aunque con menor contraste entre categorías.

Esto sugiere que el modelo especializado tiende a homogeneizar la respuesta cross-modal, priorizando la correspondencia acústica sobre la semántica literal del prompt.

| Modelo                                   | Rango de valores             | Promedio general |
| ---------------------------------------- | ---------------------------- | ---------------- | 
| **Por defecto**                          | de **≈ -0.18** a **≈ +0.30** | **≈ 0.037**       |
| **music_audioset_epoch_15_esc_90.14.pt** | de **≈ -0.012** a **≈ 0.14** | **≈ -0.036**      |

1. Pesos por defecto

<img width="1982" height="150" alt="image" src="https://github.com/user-attachments/assets/746ced9a-f310-4cfb-acf6-89ad4aaed970" />

2. Pesos especializados

<img width="1982" height="150" alt="image" src="https://github.com/user-attachments/assets/8db78438-da2e-44c8-9bfc-ed6c50c72542" />

### Comparación por descriptor

#### 1. Bitter

BASE PROMPTS: media = –0.095

MUSIC AUDIOSET: media = –0.047

El uso de pesos musicales mejora el CLAPScore (menos negativo), reduciendo la desviación estándar y concentrando los valores en torno a la media. Esto indica una mejor alineación texto–audio y una menor variabilidad entre muestras, probablemente por una interpretación más musical del descriptor.

#### 2.Sour

BASE PROMPTS: media = 0.019

MUSIC AUDIOSET: media = 0.024

El cambio es leve, pero la desviación estándar se reduce notablemente (de 0.082 a 0.022). Esto sugiere que los pesos musicales mejoran la consistencia interna de la métrica sin alterar significativamente la tendencia del modelo. 

#### 3. Sweet

BASE PROMPTS: media = 0.210

MUSIC AUDIOSET: media = –0.091

Para este sabor se evidencia el impacto más drástico el CLAPScore pasa de positivo a negativo. Los pesos musicales reducen la variabilidad pero revierten la tendencia de correspondencia semántica. Esto puede indicar que el modelo especializado interpreta “sweet” musicalmente de forma diferente, priorizando patrones acústicos más neutrales o ajenos a la semántica afectiva del término.

#### Salty

BASE PROMPTS: media = 0.022

MUSIC AUDIOSET: media = –0.033

El cambio de signo también aparece aquí, aunque menos pronunciado. La desviación estándar se mantiene similar (≈ 0.05–0.78), pero los pesos musicales producen dos valores atípicos positivos, lo que podría reflejar casos específicos donde la interpretación musical coincide más fuertemente con el descriptor textual.

### Otras estadísticas

#### Análisis de simetría y outliers

En ambos casos hay muy pocos outliers, lo que sugiere que los procesos de generación fueron estables.

Sin embargo, el único caso con outliers es salty en Music Audioset. Lo que indica que ciertas muestras de audio presentan características sonoras muy distintas (puede ser por el muestreo estocástico)

#### IQR

- Base Prompts: los IQR son mayores (hasta 0.105 para sour), lo que implica mayor variabilidad dentro de cada grupo.

- Music Audioset: IQR más estrechos (0.02–0.08), lo que indica una mayor homogeneidad interna.

### Conclusiones:

- Los pesos especializados para música logran una evaluación más estable (menor varianza) y tienden a reducir los extremos del rango de similitud.

- Sin embargo, esta estabilidad viene acompañada de una disminución de la sensibilidad semántica, especialmente visible en sweet y salty, donde el modelo deja de asociar positivamente los descriptores textuales con las características sonoras esperadas.

- En cambio, bitter y sour mantienen o mejoran su coherencia, lo que podría sugerir que estos conceptos, al ser menos emocionalmente cargados, se benefician de la especialización musical.

- El uso de pesos musicales en CLAP puede reducir la correlación semántica directa entre texto y audio, sobre todo en descriptores con connotaciones afectivas claras (sweet, salty). Resulta más adecuado para tareas de validación musical global, pero menos sensible a las sutilezas lingüísticas de prompts cortos y simples.

---


**Cálculo CLAP**

<img width="300" height="83" alt="Screenshot 2025-10-26 at 10 54 34 PM" src="https://github.com/user-attachments/assets/c8b26728-782b-47b0-99d8-3178ccc71f57" />



Tras la evaluación podemos establecer el nivel de coherencia en la relación audio-texto de la siguiente manera:

| Tipo de relación audio-texto | CLAP Score típico |
| ---------------------------- | ----------------- |
| Muy alta coherencia          | 0.7 – 0.9         |
| Moderada coherencia          | 0.4 – 0.6         |
| Poca coherencia              | 0.2 – 0.4         |
| Ruido o sin relación         | < 0.2             |






---------

# Implementación

Este documento explica el flujo de la generación de piezas musicales a partir del **dataset de Spanio**, utilizando el modelo **Tasty-MusicGen-Small** y el script `GenMusicSpanio.py`.  

Los pasos implementados son los siguiente:

1. Usar los prompts de Spanio y pasarlos a csv.

2. Cargar el modelo tasty-musicgen-small.

3. Definir e implementar un pipeline para generar piezas musicales a partir de los prompts.

4. Calcular el CLAP Score de las piezas musicales.

5. Crear un script que ejecute el pipeline de generación de audio.

## Estructura del Proyecto es la siguiente:

```
├── 📁 .dvc/
├── 📁 .git/ 
├── 📁 .venv/
├── 📁 app/
├── 📁 audio_reprompt.egg-info/
├── 📁 config/
│   ├── 🐍 config.py
│   ├── 🐍 manager.py
│   └── 🐍 types.py
├── 📁 data/
│   ├── 📁 cleaned/
│   ├── 📁 docs/
│   │   └── 📄 descriptions.json
│   ├── 📁 prompts/
│   │   └── 📄 spanio_prompts.csv
│   ├── 📁 raw/
│   ├── 📁 scores/
│   │   └── 📄 results_with_clap.csv
│   ├── 📁 tracks/
│   │   └── 📁 generated_music/
│   │       ├── 📄 1.wav
│   │       ├── 📄 2.wav
│   │       ├── 📄 3.wav
│   │       └── 📄 4.wav
|   │            ...
│   ├── 📁 train/
│   ├── 📄 cleaned.dvc
│   ├── 📄 docs.dvc
│   ├── 📄 prompts.dvc
│   ├── 📄 raw.dvc
│   ├── 📄 scores.dvc
│   ├── 📄 tracks.dvc
│   └── 📄 train.dvc
├── 📁 docs/
├── 📁 logs/
├── 📁 models/
│   ├── 📁 checkpoints/
│   ├── 📁 notebooks/
│   │   └── 📓 GenMusicSpanio.ipynb
│   ├── 📁 scripts/
│   │   ├── 🐍 GenMusicSpanio.py
│   │   └── 🐍 test.py
│   ├── 📁 tasty-musicgen-small/
│   │   ├── 📄 config.json
│   │   ├── 📄 generation_config.json
│   │   ├── 📄 model.safetensors
│   │   ├── 📄 special_tokens_map.json
│   │   ├── 📄 tokenizer.json
│   │   └── 📄 tokenizer_config.json
│   └── 📄 tasty-musicgen-small.dvc
├── 📁 outputs/
├── 📄 .dvcignore
├── 🚫 .gitignore
├── 📜 LICENSE
├── 📖 README.md
├── ⚙️ config.yaml
├── 🔒 dvc.lock
├── ⚙️ dvc.yaml
├── ⚙️ pyproject.toml
└── 🔒 uv.lock
```

## Datos

### 1. Archivo json con los prompts de Spanio

Ruta: data/docs/descriptions.json

El conjunto de datos corresponde a una colección de 100 prompts textuales asociados a música, donde cada registro describe un estímulo sonoro en función de instrumentación y atributos perceptivos relacionados con sabores (sweet, bitter, salty, sour, etc.).

[Ver link](https://github.com/matteospanio/taste-music-dataset/blob/main/descriptions.json)

El archivo json está conformado por:

- id: identificador numérico único por cada prompt.
- instrument: variable categórica que especifica el o los instrumentos musicales principales (ej. piano, strings, electronic, choir).
- description: variable textual que describe las características de la pieza musical, tanto en términos musicales (tempo, compás, instrumentación) como en asociaciones perceptivas ligadas a sensaciones de sabor (sweet, bitter, sour, salty).

### 2. Prompts de Spanio en Formato CSV

Ruta: data/prompts/spanio_prompts.csv

El archivo CSV es una versión tabular del dataset JSON, generada mediante la clase LoadSpanioDataset, que permite su integración directa con los procesos de generación musical.

### 3. Piezas Musicales Generadas

Ruta: data/tracks/generated_music

Contiene los archivos de salida en formato .wav generados por el modelo Tasty-MusicGen-Small a partir de las descripciones textuales del dataset.

Cada archivo corresponde a un registro del dataset, identificado por su id.


Nota: si desea puede descargar el modelo o utilizar el modelo cargado en dvc.

Para descargar el modelo, descargar el comentario en el notebook:

<img width="1795" height="376" alt="image" src="https://github.com/user-attachments/assets/d659783a-a731-4c65-9f1c-c9962245e901" />


### 4. Resultados de Evaluación CLAP

Ruta: data/scores/results_with_clap.csv

Archivo CSV que almacena los CLAP Scores (métricas de similitud texto-audio) obtenidos para cada pieza generada.
Estos valores permiten evaluar la coherencia semántica entre la descripción textual y el contenido sonoro producido.


## Clap Score

**Flujo de cálculo**:

1. Carga del modelo CLAP con fusión activada.

2. Extracción de embeddings.

3. Normalización y similitud coseno.

4. Registro de resultados en CSV

```
results_with_clap.csv → id, instrument, description, audio_path, clap_score
```


## Configuración (config.yaml)

Por el momento no se realiza fine-tuning del modelo.
Sin embargo, se dejó la configuración de los parámetros en el archivo config.yaml para permitir su implementación futura si se considera necesario.

## Ejecución del script

1. Activar el ambiente virtual:

```
# Por ejemplo:
source .venv311/bin/activate
```

2. Manejo de dependencias:

```
# Instalar uv si no lo tienes.
pip install uv

# Sincronizar dependencias (maneja mejor los conflictos).
uv sync
```

3. Para utilizar los datos y el modelo:

Hay que configurar las credenciales:

```
aws configure
```

Solicitará:

```
AWS Access Key ID: [tu_access_key_id]
AWS Secret Access Key: [tu_secret_access_key] 
Default region name: [us-east-1 o tu región]
Default output format: [json]
```

Nota: Las credenciales corresponden a las suministradas por el compañero Jorge.

```
# Verificar que las credenciales están configuradas.
aws sts get-caller-identity
```

Usar DVC:

```
# Pull de datos desde el remote S3.
dvc pull
```

4. Ejecutar el archivo desde la raíz del proyecto, usando el modo módulo -m:

```
python -m models.scripts.GenMusicSpanio
```

Salida esperada:

```
Cargando configuración...
Cargados 100 registros desde descriptions.json
Generando música para 100 prompts...
```

Nota: Si desea hacer el seguimiento de solo un registro en particular puede añadir la línea en el pipeline:

```
# Seleccionar el índice que desea (3:4)
dataset.records = dataset.records[3:4]
```

<img width="1540" height="729" alt="image" src="https://github.com/user-attachments/assets/49996395-9002-4a11-b6bb-fc7e8dfcf105" />


### Generación de audio

Para la generación de los audios se generaron 25 variaciones por cada sabor, para un total de 100 audios generados. Para lograr que el modelo fuera más "creativo" durante la generación, se habilitó un muestreo estocástico.

Ruta: models/tasty-musicgen-small


Características:

- Arquitectura: Transformer autoregresivo. [Ver link](https://huggingface.co/csc-unipd/tasty-musicgen-small/tree/main)

- Frecuencia de muestreo: 32 kHz.

### CLAP Score

El CLAP Score (Contrastive Language-Audio Pretraining Score) evalúa la coherencia entre un audio generado y su descripción textual, midiendo qué tan bien se alinean en el espacio multimodal.

`CLAP_Module`:

Es un wrapper del modelo CLAP que permite el uso del modelo CLAP para obtener embeddings de audio y texto, calcular similitudes o entrenar nuevos modelos multimodales.

Frecuencia de muestreo: 48 kHz.

Parámetro:

- `enable_fusion`: activa o desactiva un mecanismo interno del modelo CLAP que combina información de audio y texto en una representación conjunta, es decir, un embedding fusionado. Esto permite calcular de forma directa una similitud entre embeddings audio ↔ texto, sin necesidad de entrenar un modelo adicional. Si es False, el modelo cargaría solo el codificador de audio o texto, sin capacidad de comparar entre ellos, por lo que el cálculo de similitud coseno no tendría sentido.


**Cálculo CLAP**

<img width="300" height="83" alt="Screenshot 2025-10-26 at 10 54 34 PM" src="https://github.com/user-attachments/assets/c8b26728-782b-47b0-99d8-3178ccc71f57" />
