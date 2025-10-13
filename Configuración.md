## Módulo de Configuración

Este módulo de configuración que carga configuraciones desde un archivo YAML ubicado en la raíz del repositorio (`config.yaml`). El módulo de configuración proporciona acceso con seguridad de tipos a todas las configuraciones del proyecto para su uso en notebooks de Python y scripts.

### Características

- **Configuración con seguridad de tipos** con dataclasses de Python y autocompletado
- **Descubrimiento automático de YAML** desde la raíz del repositorio
- **Creación automática de directorios** para rutas de datos y salidas
- **Manejo completo de errores** y validación
- **Patrón singleton** para almacenamiento eficiente en caché de configuración

### Estructura de Configuración

El archivo `config.yaml` está organizado en las siguientes secciones:

- **`data`**: Rutas de datos, tamaños de lote, parámetros de procesamiento de audio
- **`model`**: Arquitectura de red neuronal e hiperparámetros
- **`training`**: Divisiones de datos, checkpoints, configuraciones de optimización
- **`inference`**: Parámetros de generación y configuraciones de salida
- **`logging`**: Niveles de log, formatos y rutas de archivos
- **`environment`**: Configuraciones de dispositivo, workers y sistema

### Uso Básico

#### 1. Importar y Configurar

```python
# Importar el módulo de configuración
from config.config import load_config, setup_project_paths

# Configurar directorios del proyecto y cargar configuración
setup_project_paths()  # Crea todos los directorios necesarios
config = load_config()
```

#### 2. Acceder a Secciones de Configuración

```python
from config.config import get_data_config, get_model_config, get_training_config
# Obtener secciones específicas de configuración con seguridad de tipos
data_config = get_data_config()
model_config = get_model_config()
training_config = get_training_config()

# Usar valores de configuración
batch_size = data_config.batch_size
learning_rate = model_config.learning_rate
sample_rate = data_config.sample_rate
```

#### 3. Acceder a Valores Específicos con Notación de Punto

```python
from config.config import get_config_value

# Acceder a valores específicos usando notación de punto
batch_size = get_config_value('data.batch_size')
hidden_size = get_config_value('model.hidden_size')
device = get_config_value('environment.device')

# Obtener valor con respaldo por defecto
custom_setting = get_config_value('optional.setting', 'default_value')
```

### Funciones Disponibles

El módulo de configuración expone las siguientes funciones:

| Función | Descripción |
|---------|-------------|
| `load_config()` | Cargar objeto de configuración completo |
| `get_data_config()` | Obtener sección de configuración de datos |
| `get_model_config()` | Obtener sección de configuración del modelo |
| `get_training_config()` | Obtener sección de configuración de entrenamiento |
| `get_inference_config()` | Obtener sección de configuración de inferencia |
| `get_logging_config()` | Obtener sección de configuración de logging |
| `get_environment_config()` | Obtener sección de configuración del entorno |
| `get_config_value(path)` | Obtener valor específico usando notación de punto |
| `setup_project_paths()` | Crear todos los directorios necesarios del proyecto |
| `reload_config()` | Forzar recarga de configuración desde disco |

### Ejemplos Prácticos

#### Configuración de DataLoader

```python
from config.config import get_data_config, get_config_value

data_config = get_data_config()

loader_config = {
    'batch_size': data_config.batch_size,
    'num_workers': get_config_value('environment.num_workers'),
    'pin_memory': get_config_value('environment.pin_memory'),
}
```

#### Inicialización del Modelo

```python
from config.config import get_model_config

model_config = get_model_config()

# Usar configuración para parámetros del modelo
hidden_size = model_config.hidden_size
num_layers = model_config.num_hidden_layers
num_heads = model_config.num_attention_heads
dropout_rate = model_config.dropout_rate
```

#### Configuración de Entrenamiento

```python
from config.config import get_training_config, get_model_config

training_config = get_training_config()
model_config = get_model_config()

# Establecer semilla aleatoria para reproducibilidad
import random
import numpy as np
random.seed(training_config.seed)
np.random.seed(training_config.seed)

# Configurar parámetros de entrenamiento
learning_rate = model_config.learning_rate
max_epochs = model_config.max_epochs
checkpoint_dir = training_config.checkpoint_dir
```