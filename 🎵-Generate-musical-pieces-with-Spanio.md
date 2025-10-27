# Generate musical pieces with Spanio

## Justificación

Como parte de las actividades de la tarea 1 (Generación de piezas musicales a partir del modelo `tasty-musicgen-small`) a partir de los prompts base utilizados en el estudio de Spanio, se identificaron las siguientes necesidades:

Construir un mecanismo para estructurar prompts a partir de cuatro sabores (`sweet`, `salty`, `bitter`, `sour`) para reproducir la misma línea base con la que Spanio probó su modelo `tasty-musicgen-small`.

Evaluación de diferentes modelos y pesos para extraer los embeddings de texto y audio, con lo que se calcularía el CLAP score. Esto es porque los modelos no han estado expuestos a escenarios con ejemplos de descriptores de sabor asociados a la música. 


## Metodología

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



Tras la evaluación podemos establecer el nivel de coherencia en la relación audio-texto de la siguiente manera:

| Tipo de relación audio-texto | CLAP Score típico |
| ---------------------------- | ----------------- |
| Muy alta coherencia          | 0.7 – 0.9         |
| Moderada coherencia          | 0.4 – 0.6         |
| Poca coherencia              | 0.2 – 0.4         |
| Ruido o sin relación         | < 0.2             |



## Resultados
--------------

Para la experimentación se utilizó una semilla de aleatoriedad para reproducir y comparar más fácilmente los resultados y observar el comportamiento del CLAP score.  Esta semilla de aleatoriedad no será usada en el pipeline de producción.

<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/15e8b6d4-0041-4054-a7b2-ed39477eb006" />



<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/061c856a-3027-4612-9195-02322399c44e" />


### Conclusiones:

| Modelo                                   | Rango de valores             | Promedio general | Observaciones                                                           |
| ---------------------------------------- | ---------------------------- | ---------------- | ----------------------------------------------------------------------- |
| **Por defecto**                          | de **≈ -0.18** a **≈ +0.30** | **≈ 0.037**       | TBD |
| **music_audioset_epoch_15_esc_90.14.pt** | de **≈ -0.012** a **≈ 0.14** | **≈ -0.036**      | TBD |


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
