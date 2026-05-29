# Guía Curso IA Mayo 2026

## Resumen

El curso recorre una progresión clara: primero aprender a pedir mejor y organizar contexto; después crear software conversando con IA; finalmente diseñar agentes que actúan dentro de un entorno con herramientas, memoria, permisos y supervisión.

La idea central es que trabajar con IA de forma profesional no depende de prompts sueltos, sino de sistemas: instrucciones reutilizables, espacios de contexto, herramientas especializadas, flujos iterativos, límites claros y revisión humana.

## Ideas clave

- Día 1: pasar del chat puntual a prompting estructurado, Projects y GPTs personalizados.
- Día 2: entender el vibe coding como dirección de producto asistida por IA, no como magia sin criterio.
- Día 3: distinguir chats, Projects, GPTs y agentes; un agente ejecuta flujos con herramientas, permisos y memoria.
- La secuencia del curso va de menor a mayor autonomía: prompt → project → GPT → app generada → agente operativo.
- La calidad del resultado depende de contexto, criterios de calidad y capacidad de revisar lo generado.
- Los sistemas más útiles son los que convierten tareas repetidas en procedimientos, GPTs, skills o agentes.
- Cuanto más capaz es el agente, más importantes son permisos mínimos, cuentas dedicadas, logs, backups y confirmación humana.

## Detalles

### Arco del curso

| Día | Tema | Resultado práctico |
|---|---|---|
| Día 1 | Uso profesional de IA | Fórmula de prompting, Custom Instructions, Projects y GPTs personalizados. |
| Día 2 | Vibe Coding | Prototipos y apps funcionales desde lenguaje natural, con iteración y criterio de producto. |
| Día 3 | IA agéntica | Agentes con herramientas, memoria, canales, schedules, skills, permisos y casos reales. |

### Día 1: prompting, Projects y GPTs

El primer bloque ordena las tareas según su naturaleza:

- tareas puntuales: requieren buen prompt e iteración;
- tareas temáticas: requieren un Project con documentos e instrucciones estables;
- tareas repetitivas: conviene convertirlas en GPT personalizado o herramienta reutilizable.

La fórmula de prompting —contexto/rol, tarea, especificaciones, criterios de calidad y formato— sirve como base común para chats, Projects y GPTs.

### Día 2: vibe coding

El segundo bloque presenta el desarrollo asistido por IA como conversación iterativa. La persona no desaparece: pasa a dirigir visión, flujos, experiencia, restricciones y validación. La IA actúa como motor técnico.

Esta idea conecta con [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md): una web estática pequeña es un buen caso de uso para practicar dirección de producto, revisión local y publicación automática sin asumir que la IA debe hacerlo todo sin supervisión.

### Día 3: agentes

El tercer bloque diferencia agentes de simples chats o GPTs. Un agente recibe un objetivo, planifica, usa herramientas, consulta memoria, se integra con aplicaciones y puede ejecutar procesos programados o bajo demanda.

La guía presenta OpenClaw como ejemplo de arnés operativo: un entorno donde el modelo puede actuar con archivos, navegador, canales, memoria, herramientas y configuración propia. Esta parte conecta directamente con [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) y [Memoria para agentes LLM](memoria-para-agentes-llm.md).

### Lectura editorial

El curso es útil como mapa de madurez:

1. **Prompting profesional**: pedir bien.
2. **Contexto persistente**: no repetir instrucciones cada vez.
3. **Herramientas reutilizables**: GPTs o skills.
4. **Apps generadas**: prototipar y validar rápido.
5. **Agentes operativos**: delegar procesos con herramientas y límites.

La advertencia transversal: más autonomía exige más diseño de entorno. No basta con que el agente pueda actuar; hay que decidir dónde actúa, con qué permisos, contra qué criterios y bajo qué supervisión.

## Conexiones

- [Segundo cerebro con IA](segundo-cerebro-con-ia.md) — el curso refuerza la idea de convertir conocimiento y outputs en contexto reutilizable.
- [Spec-Driven Development](spec-driven-development-sdd.md) — la disciplina de definir intención, restricciones y criterios antes de construir complementa tanto el vibe coding como los agentes.
- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — el día 3 aterriza el concepto de harness con OpenClaw y archivos de configuración del agente.
- [Memoria para agentes LLM](memoria-para-agentes-llm.md) — Projects, GPTs, `MEMORY.md` y cuentas dedicadas son formas distintas de memoria y gestión de contexto.
- [claude-mem](claude-mem-memoria-persistente-agentes.md) — implementación concreta del problema de memoria persistente, complementaria a los patrones del curso.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) — laboratorio práctico cercano al día 2: crear y mantener una web con un agente guiado por contexto.

## Fuentes

- Guías del Curso IA Mayo 2026, días 1, 2 y 3.
