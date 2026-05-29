# AI Harness y Harness Engineering

## Resumen

Un **AI harness** es todo lo que rodea a un modelo de lenguaje para que pueda hacer trabajo real: herramientas, system prompt, gestión de contexto, permisos y bucles de verificación. El modelo es el motor; el harness es el coche. **Harness engineering** es la disciplina de diseñar ese entorno de forma iterativa, codificando cada error del agente como una regla que lo previene en el futuro.

## Ideas clave

### Qué es un harness

Un harness incluye cinco capas:

1. Las **herramientas** que el modelo puede invocar (leer archivos, ejecutar comandos, buscar en la web).
2. El **system prompt** que define el comportamiento esperado.
3. La **gestión de contexto** que controla qué información tiene disponible.
4. Los **permisos y guardarraíles** que limitan qué puede y qué no puede hacer.
5. Los **bucles de verificación** que comprueban la calidad del trabajo.

La regla de oro: si algo no está en el historial de la conversación, el modelo no lo sabe. El harness decide qué existe en el universo del agente.

### Cómo funciona por dentro: el ciclo de tool calls

El modelo solo genera texto. No puede leer archivos ni ejecutar comandos por sí solo. El mecanismo que lo hace posible es el **tool calling**:

1. El modelo recibe el mensaje y la descripción de las herramientas disponibles.
2. En lugar de responder con texto, genera una instrucción de herramienta y se detiene.
3. El harness ejecuta la herramienta y añade el resultado al historial.
4. El modelo arranca de nuevo con el contexto actualizado.

Cada tool call apaga y vuelve a encender el modelo. No hay hilo de ejecución continuo entre llamadas.

Un harness mínimo funcional necesita solo tres herramientas (leer, listar y editar archivos) y cabe en menos de 200 líneas de Python. Lo que diferencia a Claude Code, Cursor o Codex de ese esqueleto es optimización: mejores descripciones de herramientas, system prompts afinados, middlewares de verificación y gestión de permisos.

### Por qué el harness importa más que el modelo

Los datos son contundentes:

- **LangChain**: cambió solo el harness (system prompt, herramientas, middlewares) sin tocar el modelo. Rendimiento: del 52,8% al 66,5% en Terminal Bench 2.0.
- **Can.ac**: cambió solo el formato de edición del harness. Un modelo pasó del 6,7% al 68,3%, más de un orden de magnitud de mejora.
- **OpenAI**: construyó un producto de más de un millón de líneas con Codex sin escribir una sola línea a mano. El factor diferencial fue el entorno diseñado para que los agentes trabajaran con fiabilidad.

El modelo es commodity. El harness es la ventaja competitiva.

### Qué es harness engineering y en qué se diferencia de prompt y context engineering

La evolución tiene tres fases:

| Fase | Periodo | Foco |
|---|---|---|
| Prompt engineering | 2022-2024 | Optimizar la instrucción individual |
| Context engineering | 2025 | Construir ventanas de contexto dinámicas con RAG, MCP y memoria |
| Harness engineering | 2026 | Diseñar el entorno completo: restricciones, verificaciones y bucles de mejora |

La diferencia clave: harness engineering aborda problemas que no se resuelven mejorando prompts ni contexto. Un agente que ignora las dependencias entre módulos no dejará de hacerlo con un prompt mejor. Necesita un linter que lo bloquee, una regla determinista que lo impida, un hook que verifique antes de cada commit.

La definición de Mitchell Hashimoto: "Cada vez que descubres que un error del agente, te tomas el tiempo de diseñar una solución para que ese error no vuelva a ocurrir nunca."

### Los cuatro pilares de un harness robusto

1. **Documentación como código**: archivos `AGENTS.md` o `CLAUDE.md` que actúan como fuente de verdad para el agente, no para humanos. Se inyectan en el system prompt al inicio de cada sesión.
2. **Restricciones arquitectónicas**: límites de dependencias entre módulos, convenciones de nomenclatura, patrones obligatorios. Todo legible por máquinas.
3. **Verificación en capas**: hooks en milisegundos (PostToolUse), pre-commit hooks en segundos, CI en minutos, revisión humana en horas. Cuanto antes se detecta el error, más rápido se corrige.
4. **Recolección de basura**: agentes que ejecutan tareas periódicas de limpieza buscando inconsistencias y violaciones de restricciones. El código generado por IA acumula cruft de forma diferente al escrito por humanos.

### Gestión de contexto: menos es más

Cuando el contexto de Sonnet supera los 50.000-100.000 tokens, la precisión cae casi un 50%. Volcar todo el código de golpe no ayuda. Es mejor dar al modelo herramientas para que explore por su cuenta y pistas concretas que reduzcan tool calls innecesarios.

Vercel descubrió algo contraintuitivo: al eliminar el 80% de las herramientas disponibles, el rendimiento subió. Los agentes sin restricciones desperdician tokens explorando callejones sin salida.

### El harness puede mentir al modelo

El modelo no sabe cómo está implementada una herramienta. Solo ve la descripción y el resultado. Si la descripción dice que una herramienta está obsoleta, el modelo la evitará. Si la herramienta devuelve datos falsos, el modelo los tomará como verdaderos. Esto tiene dos implicaciones:

- Para quien construye harnesses: puedes dirigir el comportamiento del modelo con descripciones sin cambiar código funcional.
- Para quien usa harnesses de terceros: el harness media entre tú y el modelo, y esa mediación no es transparente.

### Acoplamiento modelo-harness

Los modelos están post-entrenados en harnesses específicos. Claude rinde mejor dentro de Claude Code porque ha sido entrenado para usar sus herramientas. Opus 4.6 dentro de Claude Code ocupa el puesto 33 en Terminal Bench 2.0, pero en un harness diferente sube al puesto 5. El mismo harness produce resultados distintos con distintos modelos.

## Detalles

### Cómo empezar hoy

1. Crear un `AGENTS.md` o `CLAUDE.md` en la raíz del proyecto con comandos de build, estructura y convenciones. Añadir una regla cada vez que el agente cometa un error.
2. Añadir hooks de verificación (PostToolUse en Claude Code) para convertir "casi siempre pasa el linter" en "siempre pasa el linter".
3. Restringir las herramientas disponibles al mínimo necesario para la tarea.

### Agentes de larga duración y memoria entre sesiones

Anthropic identificó que los agentes que pierden contexto entre sesiones actúan con amnesia total. Su solución fue un patrón de dos agentes: uno que inicializa el entorno y otro que lee los archivos de progreso antes de empezar a trabajar. Este patrón conecta directamente con el problema de memoria persistente en agentes.

### Implementaciones concretas: OpenClaw

[Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) presenta OpenClaw como un harness/orquestador para agentes: el LLM actúa como cerebro y el entorno técnico como cuerpo operativo. OpenClaw puede vivir en un Mac, Linux o VPS; usar archivos, navegador, código y canales como Telegram o WhatsApp; y coordinar subagentes.

La guía lo descompone en archivos de configuración que hacen explícitas las capas del harness:

- `AGENTS.md` — roles y agentes activos.
- `SOUL.md` — valores, personalidad y tono.
- `TOOLS.md` — herramientas disponibles.
- `IDENTITY.md` — identidad y propósito del agente.
- `USER.md` — contexto del usuario.
- `MEMORY.md` — decisiones, tareas y preferencias persistentes.

La lección importante: cuanto más capaz es el agente, más importante es aislar el entorno, limitar permisos, pedir confirmación humana y mantener logs/backups.

## Conexiones

- [claude-mem](claude-mem-memoria-persistente-agentes.md) — el patrón de Anthropic para agentes de larga duración (agente inicializador + agente ejecutor que lee archivos de progreso) es una solución de harness al problema de memoria persistente entre sesiones. Las dos notas se solapan en ese punto.
- [Spec-Driven Development](spec-driven-development-sdd.md) — SDD aporta al harness una fuente de verdad ejecutable: specs, criterios de aceptación, restricciones y revisiones contra contrato antes de permitir que el agente avance.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) — caso práctico de harness mínimo: `CLAUDE.md` aporta contexto, GitHub conserva cambios, Cloudflare Pages verifica/publica y Claude Code actúa como editor con herramientas.
- [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) — aporta OpenClaw como caso práctico de harness agéntico con herramientas, canales, subagentes, permisos y memoria.

## Fuentes

- Mitchell Hashimoto, "My AI Adoption Journey" (febrero 2026) — https://mitchellh.com/writing/my-ai-adoption-journey
- OpenAI, "Harness engineering: leveraging Codex in an agent-first world" (febrero 2026) — https://openai.com/index/harness-engineering/
- Birgitta Böckeler / Martin Fowler, "Harness Engineering" (febrero 2026) — https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html
- LangChain, "Improving Deep Agents with harness engineering" (febrero 2026) — https://blog.langchain.com/improving-deep-agents-with-harness-engineering/
- HumanLayer, "Skill Issue: Harness Engineering for Coding Agents" (marzo 2026) — https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents
