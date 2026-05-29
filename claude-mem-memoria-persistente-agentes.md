# claude-mem: memoria persistente entre sesiones para agentes

## Resumen

claude-mem es un plugin que añade una capa de memoria persistente a agentes de IA como Claude Code, OpenCode o Gemini CLI. Captura automáticamente las observaciones de herramientas durante cada sesión, las comprime con IA y las inyecta como contexto al inicio de sesiones futuras. El agente no pierde lo que aprendió cuando la sesión termina.

## Ideas clave

- **El problema central**: los agentes de IA son amnésicos por defecto. Cada sesión empieza desde cero. claude-mem resuelve esto con una capa de memoria externa.
- **Mecanismo**: 5 lifecycle hooks interceptan el ciclo de vida del agente (SessionStart, UserPromptSubmit, PostToolUse, Stop, SessionEnd). Los hooks capturan observaciones, las almacenan y las inyectan.
- **Almacenamiento**: SQLite con FTS5 para búsqueda de texto completo. Chroma como vector database para búsqueda semántica. Los datos viven localmente.
- **Búsqueda en 3 capas** (patrón de eficiencia de tokens):
  1. `search` — índice compacto (~50-100 tokens/resultado)
  2. `timeline` — contexto cronológico alrededor de un resultado
  3. `get_observations` — detalles completos solo de los IDs relevantes (~500-1000 tokens/resultado)
  El ahorro declarado es ~10x respecto a recuperar todo de golpe.
- **4 herramientas MCP** expuestas para que el agente consulte su propia memoria durante la sesión.
- **Worker service** en puerto 37777 con API HTTP y UI web para visualizar el stream de memoria en tiempo real.
- **Control de privacidad**: etiquetas `<private>` excluyen contenido del almacenamiento.
- **Instalación**: `npx claude-mem install` o `npx claude-mem install --ide opencode` para OpenCode.
- **Configuración**: `~/.claude-mem/settings.json`. Soporta modos de workflow (`code`, `code--zh`, `code--ja`, etc.) vía `CLAUDE_MEM_MODE`.
- **Licencia**: Apache 2.0. Diseñado para embeberse en herramientas de desarrollo, MCP servers, sistemas enterprise y production agent harnesses.

## Detalles

### Arquitectura resumida

```
Sesión activa
  → PostToolUse hook captura observación
  → Worker service la almacena en SQLite + Chroma
  → SessionEnd hook genera resumen comprimido

Nueva sesión
  → SessionStart hook consulta memoria relevante
  → Inyecta contexto en el prompt inicial
  → El agente "recuerda" sesiones anteriores
```

### Requisitos del sistema

- Node.js 18+
- Bun (se instala automáticamente si falta)
- uv (gestor de paquetes Python, para búsqueda vectorial, se instala automáticamente)
- SQLite 3 (incluido)

### Modo beta: Endless Mode

Arquitectura de memoria biomimética para sesiones extendidas. Disponible desde la UI web en Settings. No hay documentación detallada en el README sobre cómo funciona internamente.

### Nota sobre $CMEM

El README menciona un token Solana ($CMEM) creado por un tercero y adoptado por el autor. No tiene relación técnica con el funcionamiento del plugin.

## Conexiones

- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — claude-mem es un componente de la capa de memoria en un harness de agentes. El propio README lo cita como caso de uso: "production agent harnesses". Entender cómo se integra ayuda a diseñar harnesses con memoria duradera.
- [Web estática con Claude Code](tutorial-web-estatica-con-claude-code.md) — ejemplo de alternativa mínima antes de instalar memoria persistente: un `CLAUDE.md` versionado puede bastar para proyectos web pequeños.
- [Guía Curso IA Mayo 2026](guia-curso-ia-mayo-2026.md) — OpenClaw usa archivos como `MEMORY.md` y `USER.md` para memoria explícita; claude-mem resuelve una pieza complementaria: captura episódica automática entre sesiones.
- Patrón de progressive disclosure aplicado a recuperación de contexto: recuperar primero índices baratos, luego detalles solo cuando son necesarios. Patrón reutilizable más allá de este tool.
- Lifecycle hooks como mecanismo de extensión: el mismo patrón aparece en otros frameworks de agentes.

## Fuentes

- https://github.com/thedotmack/claude-mem
