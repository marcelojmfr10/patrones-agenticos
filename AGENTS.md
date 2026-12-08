# AGENTS.md — agentic-patterns

Patrones de diseño para agentes de IA con AI SDK.

## Stack

- TypeScript 7.0.2
- Zod 4.4.3
- AI SDK 7.0.59

## Comandos

Gestor de paquetes: `npm`.

| Comando | Ejecuta |
|---|---|
| `npm run build` | `tsc` |
| `npm start` | `node --env-file=.env dist/main.js` |
| `npm run dev` | `tsx --env-file=.env src/main.ts` |
| `npm run watch` | `tsx watch --env-file=.env src/main.ts` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/patterns/` | 01–11: tool use, planning, reflection, ReAct, chaining, plan-and-execute, code-act, routing, orchestrator, parallelization, human-in-the-loop |
| `src/actions/` | Llamada al modelo |
| `src/helpers/` | Selección de modelo, tracer, colores |
| `src/main.ts` | Elige qué patrón ejecutar |

## Arquitectura

- Cada patrón exporta una función `main`; `src/main.ts` invoca la deseada.
- Proveedores intercambiables (Anthropic, Google, Groq, OpenAI, Ollama) vía AI SDK.

## Convenciones

- ESM: imports con extensión `.js`.
- Esquemas con Zod.
- Patrón nuevo: carpeta `NN-nombre` en `src/patterns/`.

## Precauciones

- Se ejecuta con `--env-file=.env`: el archivo debe existir.
- Variables de entorno: `RAWG_API_KEY`. No versionar valores reales.

Más detalle en [README.md](./README.md).
