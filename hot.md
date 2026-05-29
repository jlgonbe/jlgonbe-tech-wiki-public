# Hot

## Estado actual

Quinto ciclo de ingesta completado: incorporadas las tres guías del Curso IA Mayo 2026. La wiki conecta ahora prompting profesional, vibe coding y agentes con los ejes previos: segundo cerebro, memoria, SDD, harness engineering y casos prácticos con Claude Code.

## Temas activos

- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md): diseñar el entorno completo del agente, no solo optimizar prompts o cambiar de modelo.
- [claude-mem](claude-mem-memoria-persistente-agentes.md): memoria persistente entre sesiones como pieza de infraestructura para agentes de larga duración.
- [Segundo cerebro con IA](segundo-cerebro-con-ia.md): usar `raw/` + `wiki/` para que la IA compile conocimiento personal, no solo almacene fuentes.
- [Memoria para agentes LLM](memoria-para-agentes-llm.md): tratar la memoria como arquitectura write-manage-read, con gestión explícita y fallos previsibles.
- [Spec-Driven Development](spec-driven-development-sdd.md): convertir intención, criterios de aceptación y restricciones en contrato ejecutable antes de que el agente genere código.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md): usar `CLAUDE.md`, Astro, GitHub y Cloudflare Pages como harness pequeño para editar y publicar una web estática con Claude Code.
- [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md): ruta progresiva desde prompting y Projects hasta vibe coding y agentes con herramientas, memoria y permisos.
- Convertir errores repetidos de agentes en reglas, hooks o documentación ejecutable dentro del repositorio.

## Preguntas abiertas

- ¿Qué reglas concretas debería codificar este propio `AGENTS.md` a medida que aparezcan errores recurrentes?
- ¿Cuándo conviene usar memoria persistente externa frente a notas explícitas de progreso dentro del repositorio?
- ¿Qué verificaciones mínimas debería tener un harness pequeño para no generar más fricción que valor?
- ¿Cómo evitar que una memoria persistente inyecte contexto obsoleto o contaminante?
- ¿Qué health checks deberían auditar esta wiki: contradicciones, notas huérfanas, fuentes sin síntesis, categorías demasiado grandes?
- ¿Qué plantilla mínima de spec debería usarse antes de delegar features no triviales a agentes?
- ¿Cómo evitar validación circular cuando un agente genera spec, código, tests y review desde el mismo contrato?
- ¿Qué plantilla base de `CLAUDE.md` conviene reutilizar para proyectos web pequeños?
- ¿Qué checks mínimos deberían acompañar a una web estática asistida por agente: build, Lighthouse, enlaces rotos o Playwright?
- ¿Qué tarea propia de bajo riesgo conviene convertir primero en GPT, skill o agente?
- ¿Qué permisos deberían estar prohibidos por defecto en cualquier agente personal?

## Próximas fuentes a procesar

- Destilar, si reaparecen en nuevas fuentes, notas específicas sobre prompting profesional, vibe coding, OpenClaw, MCP, permisos de agentes y plantillas reutilizables de `CLAUDE.md`.

## Conexiones a explorar

- Relación entre [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) y [claude-mem](claude-mem-memoria-persistente-agentes.md): la memoria persistente es una capa posible dentro del harness.
- Relación entre [Segundo cerebro con IA](segundo-cerebro-con-ia.md) y [Memoria para agentes LLM](memoria-para-agentes-llm.md): una wiki mantenida por IA funciona como memoria externa y curada del sistema.
- Relación entre [Spec-Driven Development](spec-driven-development-sdd.md) y [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md): la spec es una pieza del harness que convierte intención humana en restricciones verificables.
- Relación entre [Spec-Driven Development](spec-driven-development-sdd.md) y [Segundo cerebro con IA](segundo-cerebro-con-ia.md): las specs archivadas pueden tratarse como conocimiento procesado que alimenta futuras sesiones.
- Relación entre [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) y [Memoria para agentes LLM](memoria-para-agentes-llm.md): `CLAUDE.md` como memoria procedural mínima para un proyecto web.
- Relación entre [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) y [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md): OpenClaw como ejemplo de agente con cerebro, arnés, herramientas y permisos.
- AGENTS.md como documentación ejecutable para agentes: instrucciones, restricciones y verificación.
- Context engineering vs harness engineering: qué parte pertenece al contexto y qué parte al entorno operativo.
