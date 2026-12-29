# Requisitos de hardware y pruebas reales en 8 GB de RAM

Cuando monté IA local con Ollama en mi portátil quería ver hasta dónde llega un equipo normal sin tarjeta gráfica dedicada. La conclusión después de probarlo en la práctica es directa: **8 GB de RAM son muy pocos para IA local**, incluso con modelos livianos. Sirve para aprender cómo funciona el despliegue offline, la cuantización y el consumo de memoria, pero no da buena velocidad para trabajar en el día a día.

## Mi equipo de pruebas

- **Equipo:** ASUS Vivobook Go 15 (E1504FA)
- **Sistema operativo:** Windows
- **RAM:** 8 GB
- **Herramienta:** Ollama (desde PowerShell)
- **Modelos probados:** `huihui_ai/qwen3.5-abliterated:4b` (base), `qwen35-claude:latest` y `qwen35-4k` (personalizado con `Modelfile`)

*Nota: la variante `abliterated` se usó únicamente para pruebas técnicas dentro de un laboratorio local controlado.*

## Resultados reales que medí

En las pruebas registradas en este equipo (ver carpeta `screenshots/`):

- **Peso en disco (`ollama list`):** tanto `huihui_ai/qwen3.5-abliterated:4b` como `qwen35-claude:latest` ocupan **`3.3 GB`**.
- **Consumo en ejecución (`ollama ps`):** al cargar `qwen35-claude:latest`, el uso sube a **`4.2 GB`**, ejecutándose a **`100% CPU`** con **`CONTEXT 32768`** mediante el runner **`llamacpp`**.
- **Margen real en 8 GB:** más de la mitad de la memoria total se va solo en el modelo antes de sumar Windows y cualquier otro programa abierto.

| Tamaño del modelo | RAM aproximada (contexto moderado) | Comportamiento real en 8 GB de RAM |
| :--- | :--- | :--- |
| **1.5B – 3B** | ~2 a 3 GB | Son los únicos que no saturan el equipo, pero igual se sienten lentos y pierden calidad técnica. |
| **4B** | ~3.5 a 4.5 GB (medido: `4.2 GB`) | Corren cerrando programas pesados, pero dejan la RAM al límite y siguen tardando demasiado. |
| **7B – 8B** | ~5.5 a 7 GB | Prácticamente inviables: el equipo se vuelve lento y los tiempos de espera se disparan. |
| **13B o más** | Más de 8 GB | No caben en memoria en este tipo de equipo. |

*Los rangos de la tabla son aproximados y varían según cuantización y tamaño de contexto.*

## Por qué ni el prompt ni las automatizaciones arreglan la velocidad

Probé ajustar las instrucciones del `Modelfile` (`SYSTEM` corto y `num_ctx 4096`) buscando respuestas más rápidas, pero confirmé dos cosas:

1. **La velocidad depende del hardware, no del prompt:** un `SYSTEM` corto y parámetros como `num_predict` recortan el relleno para esperar menos tiempo total, pero no aumentan los tokens por segundo en un equipo sin GPU dedicada y con 8 GB de RAM.
2. **El modelo igual puede ignorar restricciones de razonamiento:** en la prueba con `qwen35-4k`, aunque el `Modelfile` indicaba explícitamente *"No muestres razonamiento largo ni repitas el idioma de la pregunta en inglés"*, el modelo igualmente imprimió un bloque `Thinking...` en inglés antes de saludar en español.

## Incompatibilidades al conectar interfaces externas (Claude Code)

También probé conectar la **interfaz de terminal de Claude Code (`v2.1.358`)** a un modelo local corriendo en Ollama (`qwen35-claude`), en vez de usar los modelos propietarios de Anthropic en la nube. En la práctica surgieron varios problemas:

- **Latencia extrema:** responder un simple `"hola que tal"` tomó **`11m 15s`** en total (`Thought for 10m 0s`).
- **Saturación de contexto:** en el siguiente mensaje apareció `Compacting conversation... (3m 43s)` junto con el indicador `6331% until auto-compact` y `Auto-update failed · Run claude doctor`.
- **Etiqueta de interfaz:** en pantalla aparece `qwen35-claude · API Usage Billing`, que es solo el texto por defecto de la interfaz al conectarse a un endpoint alterno (no un cobro de Anthropic).
- **Causa principal:** estas interfaces están pensadas para modelos grandes en la nube y envían instrucciones de sistema extensas en cada petición, además de depender de *tool calling* que muchos modelos de 4B no manejan bien.

## Requisitos recomendados si quieres fluidez real

- **Mínimo (solo aprendizaje):** 8 GB de RAM y SSD, asumiendo baja velocidad y usándolo directo por PowerShell con Ollama.
- **Uso cómodo:** 16 GB a 32 GB de RAM, idealmente con tarjeta gráfica dedicada (GPU con VRAM).
- **Alternativa práctica en 8 GB:** usar modelos en la nube para velocidad y agentes de terminal, y dejar Ollama local solo para aprender despliegue offline o pruebas puntuales de privacidad.

## Cómo comprobarlo en tu equipo

1. Abre el **Administrador de tareas** (`Ctrl + Shift + Esc`) → **Rendimiento** mientras el modelo responde.
2. Usa estos comandos en PowerShell para ver peso, carga real y velocidad:

```powershell
ollama list
ollama ps
ollama run qwen35-4k --verbose
```

La bandera `--verbose` muestra al final de cada respuesta cuánto tardó en cargar (`load duration`) y la velocidad de generación (`eval rate`).
