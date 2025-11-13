# Frontend and Backend Implementation

Este proyecto corresponde a la aplicación del sistema de generación de piezas musicales a partir del re prompting.

Está compuesto por dos servicios:

- Frontend: Dashboard desarrollado en Vue y Javascript.
- Backend: API en FastAPI que expone los datos y genera las piezas musicales.

## Frontend

### 1. Prompt Screen

Esta pantalla constituye el punto de inicio de la aplicación, donde el usuario responde en lenguaje natural a la pregunta: ¿dónde estás, qué vas a comer y quién acompaña este momento?. A partir del prompt del usuario, el sistema generará una pieza musical.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/e0e65476-4f37-4c05-a6d3-d35641399f29" />

Los componentes son:

#### 1. Campo de entrada (Prompt)

#### 2. Área de texto amplia y centrada donde el usuario redacta el prompt.

#### 3. Incluye validaciones automáticas:

- El área de texto debe de tener un prompt del usuario para ser enviado.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/12e3c669-2b81-43e3-9e2f-0141144ad5b7" />

- Longitud mínima y máxima de caracteres.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/e43d36e0-082c-46a8-ab89-8e67ba28d2f9" />

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/7672acb2-1f3e-4416-a95f-c7576142a1a5" />

- Detección de idioma (solo inglés, alfabeto latino).

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/bffb6346-4eef-40c7-9977-e58b9cf0b9ab" />

- Filtros de seguridad para evitar inyecciones HTML, SQL o de scripts.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/ac553ff3-8e86-42c7-974d-d16bf87c59d8" />

Al enfocar el campo, el texto de ejemplo se borra, si el usuario no escribe nada y pierde el foco, el prompt se restablece al texto por defecto.

#### 4. Mensajes de validación

Si el texto no cumple alguna regla, aparece un mensaje de error en rojo bajo el campo de entrada (por ejemplo: “El prompt es demasiado corto” o “Por favor, escribe tu prompt en inglés”).

#### 5. Botón “GENERATE MUSIC”

- Envía el texto al sistema después de superar todas las validaciones.

- Mientras se genera la música, el botón muestra el estado “GENERATING…” y se desactiva para evitar múltiples envíos.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/38ad64dd-e394-4d14-89f5-88239eea951b" />

#### 6. Animación y mensajes de carga

Durante el proceso de generación, se muestran símbolos musicales animados y una serie de mensajes creativos en rotación (por ejemplo: “Capturando el ambiente de tu momento…”, “Traduciendo tus palabras en melodías…”).

Estos mensajes aportan dinamismo y sensación de progreso artístico.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/6e04be9e-7e9c-4ae2-bb2d-313392823e4e" />


### 2. Prompt Screen

Esta pantalla muestra el resultado de la generación musical, incluyendo el prompt original del usuario, la versión refinada empleada por el modelo, y la pieza de audio final creada.

Los componentes son:

#### 1. Visualización de prompts

Se presentan dos cuadros informativos:

- Original Prompt: texto introducido por el usuario.

- Refined Prompt: versión mejorada o enriquecida generada automáticamente por el sistema.

Ambos cuadros tienen efecto “hover” para dar sensación de interactividad y equilibrio visual.

#### 2. Reproductor de audio personalizado

Controles diseñados dentro de la interfaz:

- Botón principal de reproducir / pausar, que cambia dinámicamente según el estado del audio.

- Barra de progreso interactiva, que refleja el avance de la reproducción.

- Visualización del tiempo transcurrido y total (formato mm:ss).

Al cargar una nueva pista, el reproductor se reinicia automáticamente.

#### 3. Botón de descarga

- Permite al usuario descargar la pista generada en formato .wav.

- Realiza una solicitud fetch al enlace del audio, crea un objeto temporal en memoria y activa la descarga local de manera segura.

- Incluye manejo de errores en caso de que el archivo no esté disponible.

#### 4. Botón “NEW PROMPT”

- Detiene la reproducción (si está activa) y envía un evento al componente principal para reiniciar el flujo y volver a la primera pantalla.

#### 5. Pie de página (Footer)

Presenta la información del proyecto