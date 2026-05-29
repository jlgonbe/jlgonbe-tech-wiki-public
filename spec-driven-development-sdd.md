# Spec-Driven Development (SDD)

## Resumen

**Spec-Driven Development (SDD)** es una forma de trabajar con agentes de IA donde la especificación escrita se convierte en la fuente de verdad del desarrollo. La spec no es documentación posterior ni burocracia: es el contrato que define qué se quiere construir, por qué, con qué restricciones, cómo se verificará y qué decisiones técnicas ya están tomadas.

El cambio importante es de control. Con IA, escribir código se vuelve barato; corregir una intención mal definida sigue siendo caro. SDD intenta mover el esfuerzo hacia el momento donde el error cuesta menos: antes de que el agente genere código.

## Ideas clave

- **La velocidad sin método desplaza el coste.** La IA acelera la implementación, pero si la entrada es vaga el rework aparece en code review, QA o producción.
- **La spec es el artefacto primario.** Código, tests, documentación y PR son derivados de una definición explícita.
- **SDD no es escribir más documentación.** Es usar la escritura de la spec como herramienta de pensamiento para descubrir edge cases, restricciones y criterios de aceptación antes de implementar.
- **El contexto importa más que el prompt aislado.** El agente necesita tanto spec de sistema como spec de feature: una le dice cómo funciona el mundo del proyecto; la otra, qué cambio debe ejecutar ahora.
- **No hay código sin spec.** Si cambia el requisito, se actualiza la spec antes de seguir. Si una spec ya fue archivada, los cambios futuros se documentan en una nueva spec.
- **La revisión automática no basta.** Un agente puede comprobar que el código cumple la spec, pero no puede garantizar por sí solo que la spec capturaba bien el problema de negocio.

## Detalles

### El problema que resuelve

La adopción ingenua de IA suele crear una paradoja: el developer obtiene código en minutos, pero el equipo paga el coste después. PRs más grandes, revisiones más largas, criterios de aceptación implícitos, edge cases ignorados y discusiones de "esto no era lo que pedí".

El problema no es que la IA no sepa programar. El problema es que ejecuta demasiado rápido instrucciones incompletas. Antes de la IA, la lentitud humana actuaba como freno natural: al implementar, el developer descubría ambigüedades y volvía a preguntar. Con IA, ese freno desaparece.

SDD introduce un freno deliberado antes de la ejecución: definir el contrato.

### Los tres pilares: Tool, Prompt y Context

El ebook de LIDR organiza el uso efectivo de IA en tres pilares:

1. **Tool.** La herramienta y su configuración: modelo, reglas del proyecto, MCPs, memoria, privacidad, integración con sistemas como Jira, GitHub, Sentry, Snyk, Figma o Context7.
2. **Prompt.** La forma de dar instrucciones: objetivo claro, restricciones, formato de salida, rol y estructura reproducible.
3. **Context.** La información que la IA tiene sobre el proyecto: arquitectura, stack, modelo de datos, convenciones, flujo de trabajo, criterios de calidad y decisiones previas.

La tesis fuerte es que el tercer pilar es el más descuidado. Un mal prompt se nota pronto; un contexto pobre parece funcionar hasta que el output llega a revisión.

### Context engineering

Context engineering no consiste en hacer prompts enormes. Consiste en mantener un sistema vivo de contexto compartido y actualizado:

- especificaciones técnicas del sistema;
- arquitectura, módulos y responsabilidades;
- modelo de datos y contratos de API;
- convenciones de código, tests, errores y logging;
- reglas de seguridad;
- flujo de trabajo desde ticket hasta producción;
- criterios de revisión y aceptación.

Para agentes, este contexto debe vivir en ficheros que puedan leer directamente: `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, estándares de testing, estándares de frontend, ADRs o documentos equivalentes. El objetivo es que cada sesión empiece desde donde lo dejó el equipo, no desde cero.

[Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) muestra una versión ligera de esta idea: `CLAUDE.md` no es una spec formal completa, pero sí actúa como contrato mínimo de proyecto para que Claude Code respete stack, tono, estructura y convenciones.

### Spec de sistema y spec de feature

SDD necesita dos niveles de especificación:

| Tipo | Propósito | Cuándo se mantiene |
|---|---|---|
| Spec de sistema | Define arquitectura, convenciones globales, modelo de datos, patrones y decisiones técnicas permanentes. | Al inicio del proyecto y cada vez que cambia una decisión estructural. |
| Spec de feature | Define un cambio concreto: comportamiento esperado, criterios de aceptación, restricciones, decisiones técnicas y tareas. | Antes de cada ciclo de desarrollo. |

Si solo existe la spec de feature, el agente puede cumplir la funcionalidad pero romper patrones del equipo. Si solo existe la spec de sistema, el agente no sabe qué construir ahora. Las dos deben estar disponibles.

### Qué incluye una buena spec de feature

Una buena spec no tiene que ser larga; tiene que ser precisa. Debe responder al menos:

- **Por qué lo hacemos:** objetivo, usuario afectado y valor esperado.
- **Qué debe hacer el sistema:** comportamiento funcional observable.
- **Cómo sabemos que está bien:** criterios de aceptación, idealmente en ejemplos concretos.
- **Qué no puede hacer:** restricciones, módulos que no se deben tocar, límites de rendimiento, compatibilidad o seguridad.
- **Cómo lo hacemos:** decisiones técnicas relevantes, sin convertir la spec en una novela de implementación.
- **Qué pasa cuando falla:** errores, estados vacíos, límites, recuperación y UX de fallo.
- **Qué pasos de implementación hay:** tareas pequeñas con criterios de éxito verificables.

La regla práctica de granularidad: una tarea está bien definida si su criterio de éxito cabe en una frase. Si necesita varios "y además", probablemente debe dividirse.

### Gestión del cambio

El cambio no es una excepción en SDD; es parte del protocolo.

- Si el requisito cambia antes de ejecutar, se vuelve a la propuesta y se actualiza antes de generar código.
- Si cambia mientras el agente está ejecutando, se pausa, se actualiza la spec y se relanza desde el punto de cambio.
- Si una decisión técnica era incorrecta, se documenta la decisión revisada y, si afecta al sistema, se actualiza la spec de sistema.
- Si el cambio afecta a features ya archivadas, se abre una nueva spec. No se edita la spec archivada.

Esta regla conserva trazabilidad: meses después, cada commit debería poder conectarse con el requisito que lo originó.

### Implementaciones concretas

El ebook usa **OpenSpec** como implementación práctica de SDD. Su ciclo base es:

1. **Proposal:** convertir una user story en una spec detallada con objetivos, diseño, criterios de aceptación y tareas.
2. **Apply:** el agente ejecuta la spec sin improvisar; genera rama, tests, código, documentación y reporte de testing.
3. **Archive:** la spec verificada se archiva como fuente de verdad y se convierte en contexto para la siguiente feature.

El flujo LIDR añade pasos más granulares: enriquecer la historia de usuario, generar proposal artifacts, ejecutar el contrato, revisar contra spec, generar commit estructurado, verificar y archivar.

La estructura de OpenSpec separa `specs/`, que contiene el comportamiento actual del sistema, de `changes/`, donde vive cada cambio propuesto con `proposal.md`, `design.md`, `tasks.md` y delta specs. Esa separación evita mezclar estado estable con trabajo en curso.

### Validación circular

El riesgo principal aparece cuando la IA genera spec, código y tests desde el mismo origen. Si la spec estaba mal, todo puede ser internamente consistente y aun así incorrecto respecto al negocio.

Mitigación: los criterios de aceptación deben venir de quien entiende la necesidad real —producto, negocio, usuario o técnico responsable— y revisarse antes de ejecutar. El code review del agente es una primera defensa técnica, no la última palabra.

## Conexiones

- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — SDD es una pieza de harness: transforma intención, restricciones y criterios de calidad en reglas y artefactos que el agente puede seguir.
- [Segundo cerebro con IA](segundo-cerebro-con-ia.md) — el archivo de specs es una forma de conocimiento operativo. Igual que la wiki, debe separar fuentes, síntesis y contexto reutilizable.
- [Memoria para agentes LLM](memoria-para-agentes-llm.md) — las specs archivadas funcionan como memoria procedural y semántica; necesitan gestión explícita para no volverse obsoletas o contradictorias.
- [claude-mem](claude-mem-memoria-persistente-agentes.md) — una memoria automática puede recordar lo ocurrido, pero SDD define qué debería ocurrir y contra qué se valida.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) — ejemplo práctico de `CLAUDE.md` como contrato ligero antes de pedir cambios a un agente.
- [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) — muestra la progresión desde prompting estructurado y vibe coding hasta agentes; SDD aporta el contrato explícito cuando esas prácticas deben volverse mantenibles.
