# Requisitos de hardware y pruebas reales en 8 GB de RAM

Cuando empecé a montar IA local con Ollama, la idea era ver hasta dónde llega un portátil normal sin tarjeta gráfica dedicada. La conclusión real después de probar varios modelos y configuraciones es clara: **8 GB de RAM son muy pocos para IA local**, incluso usando modelos livianos. Sirve para aprender cómo funciona el despliegue offline, la cuantización y el manejo de memoria, pero no ofrece buena experiencia de velocidad en el día a día.

## Mi equipo de pruebas

- **Equipo:** ASUS Vivobook Go 15 (E1504FA)
- **Sistema operativo:** Windows
- **RAM:** 8 GB
- **Herramienta:** Ollama (ejecutado desde PowerShell)

## Lo que pasa realmente según el tamaño del modelo

Ollama descarga por defecto modelos **cuantizados** (comprimidos para pesar menos). Aun así, como Windows ya ocupa buena parte de los 8 GB de RAM solo con estar abierto, el margen real para correr el modelo es muy reducido:

| Tamaño del modelo | Memoria RAM aprox. (con contexto moderado) | Comportamiento real en 8 GB de RAM |
| :--- | :--- | :--- |
| **1.5B – 3B** | ~2 a 3 GB | Son los únicos que no saturan el equipo, pero igual se sienten lentos y pierden bastante calidad en respuestas técnicas. |
| **4B** | ~3 a 4.5 GB | Corren cerrando programas pesados, pero dejan la RAM al límite y las respuestas siguen tardando demasiado. |
| **7B – 8B** | ~5.5 a 7 GB | Prácticamente inviables para trabajar: el equipo se ralentiza y los tiempos de espera se disparan. |
| **13B o más** | Más de 8 GB | No caben en memoria en este tipo de equipo. |

*Nota: los valores de RAM son aproximados y cambian según el modelo, la cuantización y el tamaño de contexto configurado.*

## Por qué ni el prompt ni las automatizaciones arreglan la velocidad

Al principio intenté optimizar los tiempos con prompts cortos en el `Modelfile`, límites de respuesta (`num_predict`) y automatizaciones. Lo que comprobé es que **la mayoría de los modelos siguen siendo lentos sin importar el prompt que se use**:

- **`SYSTEM` corto y `num_predict 512`:** reducen el relleno y obligan al modelo a responder menos texto, lo que acorta el tiempo total de espera, pero **no aceleran la velocidad real de generación** (tokens por segundo), porque eso depende de la CPU, el ancho de banda de la RAM y si hay o no GPU dedicada.
- **`num_ctx 4096` (o `2048`):** ayuda a no ahogar la memoria al pegar código o logs, pero tampoco hace que un equipo de 8 GB responda rápido en conversaciones largas.
- **`temperature 0.2` y `repeat_penalty 1.1`:** mejoran la precisión y evitan bucles de texto repetido, pero el cuello de botella sigue siendo el hardware.

En resumen, estos ajustes sirven para hacer más tolerable la espera y mantener estable el equipo, no para volver rápido un modelo en 8 GB de RAM.

## Incompatibilidades en la terminal (herramientas como Claude Code)

Otro límite importante apareció al intentar usar modelos locales dentro de herramientas de terminal pensadas para modelos en la nube, como **Claude Code** (aclaración: los modelos Claude como tal son de Anthropic y no se ejecutan localmente en Ollama; lo que se prueba es conectar el agente de terminal a un modelo local servido por Ollama):

- **Prompts de sistema y contexto muy grandes:** estas herramientas envían instrucciones internas extensas en cada petición, lo que dispara el consumo de RAM y el tiempo de procesamiento en modelos locales.
- **Llamadas a herramientas (*tool calling*) e incompatibilidades:** muchos modelos pequeños (3B–4B) no siguen de forma confiable el formato que espera el agente de terminal, generando errores, respuestas cortadas o bucles.
- **Tiempos de espera (*timeouts*):** como el modelo tarda en responder en hardware limitado, el flujo en terminal se siente trabado o directamente falla antes de terminar la tarea.

## Requisitos recomendados si quieres una experiencia real

- **Mínimo para probar (solo aprendizaje):** 8 GB de RAM y SSD, sabiendo que la velocidad va a ser baja y que se limita a modelos muy pequeños ejecutados directo con Ollama.
- **Recomendado para uso cómodo:** 16 GB a 32 GB de RAM, idealmente con tarjeta gráfica dedicada (GPU con buena VRAM).
- **Alternativa práctica en equipos de 8 GB:** usar modelos en la nube para velocidad y tareas complejas con agentes de terminal, y dejar Ollama local únicamente para pruebas puntuales de aprendizaje o datos que no deban salir del equipo.

## Cómo medir el rendimiento en tu propio PC

Para no guiarte solo por sensación, puedes comprobar cuánto exige el modelo así:

1. Abrir el **Administrador de tareas** (`Ctrl + Shift + Esc`) → pestaña **Rendimiento** y observar el uso de RAM y CPU mientras responde.
2. Ejecutar el modelo en PowerShell con la bandera `--verbose`:

```powershell
ollama run <qwen2.5-coder:7b> --verbose
