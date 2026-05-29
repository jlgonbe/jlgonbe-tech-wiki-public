# Memoria para agentes LLM

## Resumen

La arquitectura de memoria de un agente importa más que el modelo que usa. La brecha entre un agente con memoria bien diseñada y uno sin ella supera a la brecha entre distintos modelos base. El ciclo correcto no es "guardar y recuperar" sino **write-manage-read**: escribir, gestionar y leer. La fase de gestión es la más descuidada y la que más falla en producción.

## Ideas clave

- **La memoria gana al modelo.** Cambiar la arquitectura de memoria produce mejoras mayores que cambiar el LLM subyacente. El modelo es commodity; la memoria es la ventaja diferencial.
- **Write-manage-read, no solo store-retrieve.** La mayoría de implementaciones clavan la escritura y la lectura pero ignoran la gestión. Sin curaduría activa, la memoria acumula ruido, contradicciones y contexto inflado.
- **Cuatro ámbitos temporales con propósitos distintos.** Working, episódica, semántica y procedural no son intercambiables. Construir "memoria genérica" es el error más común.
- **La gestión es el trabajo duro.** Decidir qué entra, qué se comprime, qué se descarta y cómo se resuelven contradicciones requiere diseño explícito, no defaults.
- **Los modos de fallo son predecibles.** Conocerlos permite diseñar defensas antes de que ocurran.
- **La memoria procedural es código.** Los archivos de configuración de comportamiento (`AGENTS.md`, `MEMORY.md`) son parte de la arquitectura de memoria y deben estar bajo control de versiones.

## Detalles

### Los cuatro ámbitos temporales

**Working memory (memoria de trabajo)**
La ventana de contexto activa. Efímera, de alto ancho de banda y limitada. El modo de fallo principal es la dilución atencional: el modelo tiene la información pero no la usa porque la ventana está saturada. El efecto "lost in the middle" aparece incluso con ventanas de un millón de tokens. Crear hilos separados para distintos bloques de trabajo es la mitigación más común.

**Episodic memory (memoria episódica)**
Captura experiencias concretas: qué ocurrió, cuándo y en qué secuencia. Permite mirar atrás, detectar patrones y evitar repetir fallos. En la práctica se implementa como logs de sesión o standups diarios por agente. Claude Code no lo hace por defecto salvo configuración explícita; claude-mem resuelve exactamente este problema con hooks de ciclo de vida.

**Semantic memory (memoria semántica)**
Conocimiento abstracto y destilado: hechos, heurísticas, conclusiones aprendidas. No todo entra. Sin curaduría, se convierte en un cajón de sastre. En sistemas reales suele ser un archivo `MEMORY.md` curado por agente.

**Procedural memory (memoria procedural)**
Habilidades ejecutables y patrones de comportamiento codificados. Se mapea a archivos como `AGENTS.md` y `SOUL.md`: instrucciones de persona, restricciones de comportamiento, reglas de escalado. Son parte de la arquitectura de memoria, no solo documentación. Los mecanismos de retroalimentación que actualizan esta memoria suelen quedar fuera del diseño inicial.

### El ciclo write-manage-read

```
Write   → nueva información entra (observaciones, resultados, reflexiones)
Manage  → la memoria se mantiene, poda, comprime y consolida
Read    → la memoria relevante se recupera e inyecta en contexto
```

La fase de gestión es donde la mayoría de sistemas fracasan. Acumular sin curar produce ruido, contradicciones y contextos inflados que degradan la calidad de cada decisión posterior.

### Modos de fallo comunes

**Summarization drift.** Cada compresión descarta detalles. Con suficientes ciclos, la memoria ya no refleja lo que ocurrió. Mitigación: mantener registros episódicos crudos enlazados a los resúmenes, no solo los resúmenes.

**Attention dilution.** Incluso con ventanas grandes, los prompts saturados "pierden" información en el medio. El modelo técnicamente tiene el dato pero no lo usa.

**Semantic vs. causal mismatch.** Los embeddings detectan similitud textual, no causalidad. En debugging produce thrashing: muchos cambios, ninguno resuelve el problema real porque el retrieval trae contexto parecido pero no el causalmente relevante.

**Memory blindness.** Datos importantes que nunca resurgen porque el sistema recupera los N primeros resultados y el dato relevante queda en la posición N+1.

**Staleness.** El mundo cambia, la memoria no. Agentes de larga duración actúan sobre datos obsoletos sin saberlo.

**Self-reinforcing errors.** Una memoria incorrecta se trata como verdad y sesga todas las decisiones posteriores. El agente no puede corregirse porque su punto de referencia está contaminado.

### Recomendaciones para builders

1. **Empezar con ámbitos explícitos.** No construir "memoria" genérica. Construir episódica cuando se necesite episódica, semántica cuando se necesite semántica.
2. **Diseñar la fase de gestión desde el principio.** Decidir qué va a memoria semántica vs. RAG, cómo se manejan actualizaciones y contradicciones.
3. **Conservar registros episódicos crudos.** No depender solo de resúmenes. Los registros crudos permiten volver a lo que realmente ocurrió.
4. **Versionar la memoria reflexiva.** Añadir timestamps o versiones a memorias de largo plazo. Ayuda al agente a determinar qué es más reciente y más preciso.
5. **Tratar la memoria procedural como código.** Mantener `AGENTS.md`, `MEMORY.md` y configs bajo control de versiones. Especialmente crítico si el sistema puede modificarlos de forma autónoma.

### Tensiones de diseño inevitables

| Tensión | Descripción |
|---|---|
| Utilidad vs. eficiencia | Más memoria implica más tokens, más latencia, más sistemas. |
| Adaptabilidad vs. fidelidad | Cuanto más se actualiza y comprime, más se distorsiona lo que ocurrió. |
| Fidelidad vs. gobernanza | La memoria precisa puede contener datos que hay que borrar u ofuscar (GDPR, HIPAA). |

### Canales, schedules y memoria operativa

[Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) añade una dimensión práctica: la memoria de un agente no vive solo en una base de datos o vector store. También depende de dónde opera y cada cuánto se activa.

- **Canales:** Slack, Gmail, Telegram, WhatsApp, Drive o carpetas compartidas definen qué información entra y qué acciones puede tomar el agente.
- **Schedules:** un agente puede revisar correos cada mañana, analizar documentos nuevos cada hora o generar informes diarios. La periodicidad forma parte del diseño de memoria porque determina qué contexto se vuelve recurrente.
- **Cuentas dedicadas:** separar Gmail, números de mensajería y carpetas reduce el riesgo de contaminar memoria personal o tocar datos críticos.
- **Logs y backups:** sin registro de acciones y copias recuperables, la memoria episódica del agente no es auditable.

En OpenClaw, archivos como `USER.md` y `MEMORY.md` representan memoria explícita; `AGENTS.md`, `SOUL.md` y `TOOLS.md` representan memoria procedural sobre cómo debe actuar.

### Implementaciones concretas

[claude-mem](claude-mem-memoria-persistente-agentes.md) es un caso práctico de esta arquitectura. No sustituye al marco general, pero muestra cómo aterrizarlo en una herramienta real:

- **Write:** hooks como `PostToolUse` capturan observaciones durante la sesión.
- **Manage:** el sistema comprime, resume y almacena esas observaciones en SQLite y Chroma.
- **Read:** al iniciar sesiones futuras, recupera contexto relevante y lo inyecta al agente.

Visto desde los ámbitos temporales, claude-mem cubre sobre todo memoria **episódica** persistente —qué ocurrió en sesiones anteriores— y parte de memoria **semántica** cuando convierte observaciones en resúmenes reutilizables. No resuelve por sí solo toda la arquitectura de memoria: siguen haciendo falta criterios de curaduría, versionado, eliminación de información obsoleta y reglas procedurales bajo control de versiones.

## Conexiones

- [claude-mem](claude-mem-memoria-persistente-agentes.md) — implementación concreta de memoria episódica persistente para agentes. Resuelve el problema de amnesia entre sesiones con hooks de ciclo de vida, SQLite y búsqueda vectorial. Es un ejemplo directo de write-manage-read aplicado a producción.
- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — la memoria es una de las cinco capas de un harness. La gestión de contexto que describe harness engineering es la cara operativa de lo que este artículo llama "manage". El patrón de Anthropic para agentes de larga duración (agente inicializador + agente ejecutor que lee archivos de progreso) es una solución de harness al problema de memoria episódica.
- [Spec-Driven Development](spec-driven-development-sdd.md) — una spec archivada es memoria procedural y semántica versionada: define qué debe hacer el sistema, qué restricciones siguen vigentes y contra qué se verifica el trabajo del agente.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) — muestra una memoria procedural mínima para Claude Code: `CLAUDE.md` conserva stack, estructura, tono, colores y convenciones del proyecto.
- [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) — añade la capa operativa de memoria en agentes: canales, schedules, cuentas dedicadas, logs, backups y permisos.

## Fuentes

- Nick Lawson, "A Practical Guide to Memory for Autonomous LLM Agents" (2026-04-17) — https://towardsdatascience.com/a-practical-guide-to-memory-for-autonomous-llm-agents/
- Paper: "Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers" — arxiv 2603.07670
