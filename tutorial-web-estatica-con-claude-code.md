# Web estática con Claude Code

## Resumen

Una web corporativa sencilla puede construirse como un sistema estático y versionado en lugar de como un CMS tradicional. El patrón del tutorial es: **Astro** genera HTML estático, **GitHub** guarda el código, **Cloudflare Pages** despliega automáticamente y **Claude Code** actúa como editor conversacional que modifica el proyecto leyendo un `CLAUDE.md`.

El valor no está solo en la tecnología. Está en el flujo: convertir una web en un repositorio pequeño, con contexto escrito para el agente y despliegue automático. Para webs corporativas, portfolios, landings o blogs simples, esto reduce mantenimiento, superficie de ataque y dependencia de paneles tipo WordPress.

## Ideas clave

- **Astro encaja bien para webs simples.** Genera HTML estático rápido y evita complejidad innecesaria.
- **GitHub es la fuente de verdad.** Cada cambio queda versionado y puede desplegarse automáticamente.
- **Cloudflare Pages elimina operación.** Conecta el repo, ejecuta `npm run build` y publica `dist`.
- **Claude Code necesita contexto explícito.** Sin `CLAUDE.md`, el agente no sabe tono, marca, estructura ni restricciones.
- **El flujo es conversacional, pero no mágico.** El humano prepara marca/contenido, revisa en local y decide cuándo publicar.
- **No sustituye a WordPress en todos los casos.** Si hay usuarios, pagos, membresías o área privada, un CMS puede seguir siendo más práctico.

## Detalles

### Stack propuesto

| Pieza | Rol |
|---|---|
| Astro | Framework para generar la web estática. |
| Node.js / npm | Runtime y gestor de paquetes para crear y construir el proyecto. |
| Git | Control de versiones local. |
| GitHub + GitHub CLI | Repositorio remoto y autenticación para subir código. |
| Cloudflare Pages | Hosting y despliegue automático desde GitHub. |
| Claude Code | Agente/editor para pedir cambios en lenguaje natural. |
| `CLAUDE.md` | Contexto persistente del proyecto para que Claude trabaje con reglas explícitas. |

### Flujo base

1. Preparar contenido de marca: textos, colores, logo, tono y estructura deseada.
2. Instalar Node.js, Git y GitHub CLI.
3. Crear el proyecto con `npm create astro@latest mi-web`.
4. Arrancar desarrollo local con `npm run dev` y revisar en `http://localhost:4321`.
5. Crear repositorio en GitHub y hacer primer `push`.
6. Conectar GitHub con Cloudflare Pages.
7. Configurar build: framework Astro, comando `npm run build`, output `dist`.
8. Crear `CLAUDE.md` en la raíz del proyecto.
9. Abrir el proyecto con Claude Code y pedirle primero que lea el contexto y formule dudas.
10. Iterar: pedir cambios, revisar en local, hacer commit/push y dejar que Cloudflare publique.

### `CLAUDE.md` como memoria procedural

El tutorial insiste en que `CLAUDE.md` es el archivo más importante del proyecto. No es documentación ornamental: es memoria procedural para el agente.

Debe incluir como mínimo:

- qué es la web y qué no es;
- stack técnico;
- estructura de carpetas;
- tono y voz de la marca;
- colores de marca;
- convenciones de código;
- restricciones explícitas;
- TODOs pendientes.

Ejemplos de reglas útiles:

- commits en español y descriptivos;
- componentes en `PascalCase`;
- no usar colores hardcoded, sino variables CSS;
- no crear JS/CSS separados si la convención es mantenerlo dentro del `.astro`.

Este patrón conecta directamente con [Memoria para agentes LLM](memoria-para-agentes-llm.md): el proyecto no depende de que Claude recuerde la conversación, sino de que lea una memoria versionada dentro del repositorio.

### Prompts operativos

El tutorial propone hablar con Claude Code como con un desarrollador que entiende el negocio. La primera petición debería ser de orientación, no de ejecución:

> Lee el `CLAUDE.md` y revisa la estructura del proyecto. Dime qué tienes claro y qué dudas te quedan antes de empezar a trabajar.

Después, las peticiones pueden ser concretas:

- mejorar el header usando colores definidos en `CLAUDE.md`;
- crear una página `/sobre-mi` a partir de un texto dado;
- añadir una sección de testimonios;
- hacer commit y push con mensaje descriptivo.

La idea es sencilla: cada cambio conversacional debe terminar en código versionado y desplegable, no en una sugerencia suelta.

### Verificación mínima

El tutorial se apoya en revisión manual local, pero este flujo ganaría robustez con verificaciones explícitas:

- `npm run build` antes de publicar;
- revisión visual en `localhost:4321`;
- Lighthouse si importa SEO/performance;
- link checker para detectar enlaces rotos;
- Playwright para flujos críticos si la web deja de ser puramente informativa.

Esta es la conexión con [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md): un agente no debería solo editar archivos; debería trabajar dentro de un entorno con contexto, comandos, límites y comprobaciones.

### Relación con SDD

Para una web pequeña, no hace falta convertir cada cambio en una spec formal. Pero sí conviene adoptar una versión ligera de [Spec-Driven Development](spec-driven-development-sdd.md) cuando el cambio afecta estructura, conversión o SEO.

Mini-spec útil para Claude antes de implementar:

```md
## Cambio
Añadir sección de testimonios en la home.

## Objetivo
Aumentar confianza antes del CTA principal.

## Criterios de aceptación
- Aparece entre hero y footer.
- Tiene 3 testimonios con nombre, cargo, foto y cita.
- Funciona en móvil y desktop.
- Usa colores definidos en `CLAUDE.md`.
- No introduce dependencias nuevas.

## Verificación
- `npm run build` pasa.
- Revisión visual en `localhost:4321`.
```

## Conexiones

- [AI Harness y Harness Engineering](ai-harness-y-harness-engineering.md) — este tutorial es un ejemplo pequeño de harness aplicado: herramientas, contexto, repo, permisos implícitos y deploy.
- [Memoria para agentes LLM](memoria-para-agentes-llm.md) — `CLAUDE.md` funciona como memoria procedural versionada.
- [Spec-Driven Development](spec-driven-development-sdd.md) — los cambios importantes pueden expresarse como mini-specs antes de pedir implementación.
- [claude-mem](claude-mem-memoria-persistente-agentes.md) — si el proyecto crece, una memoria persistente puede complementar `CLAUDE.md`, pero no sustituirlo.
