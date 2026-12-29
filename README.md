# local-ai-security-lab

Laboratorio práctico de **IA local con Ollama** ejecutado en un portátil de **8 GB de RAM**, enfocado en medir el consumo real de hardware, configurar modelos con `Modelfile`, evaluar límites al conectar interfaces externas en terminal y analizar consideraciones de privacidad (ejecución offline vs. nube).

> **Nota de alcance:** las pruebas con variantes `abliterated` (`huihui_ai/qwen3.5-abliterated:4b`) se realizaron exclusivamente en un entorno local controlado con fines de aprendizaje técnico.

## Estructura del repositorio

```text
local-ai-security-lab/
├── README.md
├── docs/
│   └── requisitos-hardware.md
├── modelfiles/
│   └── Modelfilecaso1
└── screenshots/
    ├── consumo.jpg
    ├── claudee.jpg
    ├── qwen35-4k.jpg
    └── 4096.jpg
```

## Hallazgos principales (pruebas reales)

- **8 GB de RAM se quedan cortos:** un modelo de 4B (`3.3 GB` en disco) sube a **`4.2 GB`** en ejecución, usando **`100% CPU`** y **`CONTEXT 32768`** en `llamacpp`.
- **Un prompt corto no arregla la velocidad:** incluso limitando el `SYSTEM` en español y pidiendo no mostrar razonamiento largo en inglés, el modelo personalizado (`qwen35-4k`) generó un bloque `Thinking...` en inglés antes de responder.
- **Fricción con interfaces externas en terminal:** conectar **Claude Code `v2.1.358`** al modelo local `qwen35-claude` tomó **`11m 15s`** para responder `"hola que tal"` (`Thought for 10m 0s`) y **`3m 43s`** intentando compactar la conversación (`6331% until auto-compact`).

Consulta el análisis completo en **[docs/requisitos-hardware.md](docs/requisitos-hardware.md)**.

## Evidencias

### 1. Peso en disco y consumo real (`ollama list` / `ollama ps`)
![Uso de memoria y CPU en Ollama](screenshots/consumo.jpg)

### 2. Latencia al conectar Claude Code a Ollama
![Latencia de Claude Code v2.1.358 con modelo local](screenshots/claudee.jpg)

### 3. Respuesta del modelo personalizado (`qwen35-4k`)
![Respuesta de qwen35-4k mostrando Thinking en inglés](screenshots/qwen35-4k.jpg)

### 4. Prueba base con ajuste manual (`num_ctx 4096`)
![Prueba base de qwen3.5-abliterated:4b con num_ctx 4096](screenshots/4096.jpg)

## Cómo replicarlo

Con Ollama instalado en PowerShell:

```powershell
ollama create qwen35-4k -f modelfiles/Modelfilecaso1
ollama run qwen35-4k --verbose
```

*(Si prefieres no usar una variante `abliterated`, cambia la línea `FROM` de `Modelfilecaso1` por cualquier modelo base estándar de 4B disponible en Ollama.)*

## Qué aprendí

- Cuándo conviene ejecutar un modelo local (privacidad de datos y aprendizaje offline) y cuándo 8 GB de RAM obligan a apoyarse en la nube.
- Cómo medir consumo real de memoria, CPU y contexto con `ollama list` y `ollama ps` en lugar de guiarse solo por el peso de descarga.
- Por qué las interfaces diseñadas para agentes en la nube exigen contexto y *tool calling* que superan lo que un modelo local de 4B mueve con fluidez en CPU.
