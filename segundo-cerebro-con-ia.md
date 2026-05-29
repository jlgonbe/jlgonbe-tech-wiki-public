# Segundo cerebro con IA

## Resumen

Un segundo cerebro mantenido por IA no es un buscador ni un almacén de capturas. Es un sistema donde el LLM actúa como compilador de conocimiento: lee fuentes brutas, extrae lo relevante, escribe notas curadas y mantiene la coherencia del conjunto. El humano captura y decide; la IA sintetiza y organiza. Lo que diferencia este enfoque de una carpeta de bookmarks es que cada pieza de información llega con contexto, y ese contexto se acumula con el tiempo.

## Ideas clave

- **La arquitectura de dos capas es la clave.** `raw/` recibe todo sin filtro: artículos, transcripciones, notas de voz, dumps de bookmarks. `wiki/` contiene solo lo que el LLM ha procesado y sintetizado. La separación no es cosmética: protege la fuente original y mantiene la wiki limpia y navegable.
- **El LLM es el compilador, no el buscador.** No se trata de hacer RAG sobre un montón de PDFs. El LLM lee las fuentes, extrae ideas, las conecta con lo que ya existe en la wiki y escribe o actualiza notas. A escala pequeña (cientos de artículos), no hace falta infraestructura sofisticada: índices y resúmenes mantenidos por el propio LLM son suficientes.
- **La fricción de ingesta determina si el sistema se usa.** Si guardar algo requiere más de un paso, no se hace. Los canales de entrada deben ser automáticos o casi automáticos: scripts que sincronizan bookmarks, transcripción local de notas de voz, scraping periódico de fuentes recurrentes.
- **Los outputs se propagan de vuelta.** Cada respuesta generada, cada exploración, cada slide o resumen producido a partir de la wiki debe archivarse en ella. Así cada consulta acumula valor en lugar de evaporarse. Azaustre lo convierte en regla explícita: si no puedes responder "¿qué artículos de la wiki se actualizaron con esto?", el output no está completo.
- **La síntesis importa más que el almacenamiento.** Un bookmark sin contexto vale poco. Con contexto, con la explicación de por qué ese recurso es relevante y cómo encaja con lo que ya sabes, se vuelve útil. Esa es la diferencia entre un sistema de captura y un sistema de aprendizaje.
- **El mantenimiento no puede ser manual.** Sin mecanismos automáticos de auditoría, la wiki se degrada: aparecen contradicciones, afirmaciones sin fuente, categorías que crecen hasta volverse inmanejables. Los health checks y el linting periódico detectan estos problemas antes de que se acumulen.

## Detalles

### La arquitectura raw/ + wiki/

`raw/` es intocable por defecto. Puede ser desordenado, incompleto, redundante. Es la fuente original. `wiki/` es el destilado: notas limpias, navegables, conectadas entre sí. Entre las dos puede existir una capa de resúmenes fuente a fuente, que actúa como puente trazable y documenta qué se extrajo y por qué.

El flujo es unidireccional en la ingesta: todo entra por `raw/`, el LLM procesa y escribe en `wiki/`. Pero es bidireccional en el uso: las salidas generadas a partir de `wiki/` vuelven a ella, enriqueciendo las notas existentes o creando nuevas.

### El LLM como compilador

Karpathy describe el rol del LLM con precisión: "La LLM escribe y mantiene todos los datos de la wiki, rara vez la toco directamente." No es un asistente que responde preguntas sobre documentos. Es el agente que construye y mantiene la base de conocimiento. El humano define qué entra y toma las decisiones editoriales importantes; el LLM hace el trabajo de síntesis, conexión y escritura.

Esto cambia la relación con el conocimiento. En lugar de acumular fuentes con la esperanza de leerlas algún día, el sistema las procesa en el momento de ingesta y produce algo inmediatamente útil.

### Ingesta con fricción mínima

Azaustre identifica tres canales de ingesta diseñados para que el coste de capturar algo sea casi cero:

- Bookmarks de X sincronizados automáticamente cada pocas horas.
- Posts guardados de LinkedIn extraídos semanalmente con automatización de navegador.
- Notas de voz enviadas por Telegram y transcritas localmente.

El principio es que si guardar algo requiere esfuerzo consciente, el sistema se abandona. La ingesta debe ser tan fácil que ocurra casi sin pensar.

### Health checks y linting

Dos mecanismos evitan que la wiki se degrade con el tiempo:

**Health checks** (mensuales o periódicos): el LLM revisa la wiki buscando contradicciones entre artículos, afirmaciones sin fuente, temas recurrentes que merecerían su propio artículo. No corrige automáticamente: genera un informe que el autor revisa. La IA sugiere, el humano decide.

**Linting** (semanal o frecuente): detecta duplicados entre artículos, categorías que han crecido demasiado, notas huérfanas sin conexiones. Mantiene la granularidad adecuada: ni tan amplia que los documentos sean inmanejables, ni tan específica que proliferen los duplicados.

Este patrón conecta directamente con [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md): los health checks son la "recolección de basura" del sistema de conocimiento, el mecanismo que detecta el cruft acumulado por la generación automática.

### Obsidian como frontend

Karpathy usa Obsidian como interfaz visual del sistema: el humano navega y lee, el LLM escribe. Obsidian no es imprescindible, pero ilustra una separación de roles clara. Cualquier editor que renderice Markdown y soporte enlaces entre notas cumple la misma función. Lo importante es que el frontend sea para el humano; el LLM trabaja directamente sobre los archivos.

### La dirección futura: conocimiento en los pesos

Karpathy apunta hacia algo más ambicioso: usar la wiki como datos de entrenamiento para finetuning, de forma que el LLM no solo tenga acceso al conocimiento en contexto sino que lo "conozca" en sus propios pesos. Es una evolución natural del sistema: de base de conocimiento consultable a modelo personalizado. Por ahora es una dirección, no una práctica establecida.

## Conexiones

- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — el sistema raw/ + wiki/ es en sí un harness: el LLM opera dentro de un entorno definido con convenciones claras, herramientas específicas y restricciones explícitas. Los health checks son la capa de verificación del harness aplicada al conocimiento.
- [claude-mem](claude-mem-memoria-persistente-agentes.md) — la wiki actúa como memoria persistente entre sesiones. Las salidas archivadas de vuelta en ella son una forma de memoria acumulativa externa, análoga a lo que claude-mem hace con observaciones de herramientas. La diferencia es que la wiki es legible y editable por humanos.
- [Memoria para agentes LLM](memoria-para-agentes-llm.md) — el problema de fondo es el mismo: los LLMs son amnésicos por defecto. La wiki como memoria externa es una solución de nivel sistema, no de nivel herramienta.
- [Spec-Driven Development](spec-driven-development-sdd.md) — las specs archivadas cumplen una función parecida a una capa de resúmenes fuente a fuente: preservan intención, decisiones y criterios de verificación para que el sistema no dependa de prompts efímeros.

## Fuentes

- https://x.com/karpathy/status/2039805659525644595
- https://carlosazaustre.es/blog/mi-segundo-cerebro-wiki-ia
