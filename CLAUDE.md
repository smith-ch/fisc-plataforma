# Plataforma F.I.S.C.

## Trabajo con agentes (plugin `fisc`)

Este producto es **la plataforma F.I.S.C.**, **Powered by F.I.S.C.** Su norte: landing, panel administrativo, gestor de órdenes y portal del cliente, integrado con Concrebill.

- Plugin: `fisc@fisc-agentes` (repo privado `smith-ch/fisc-agentes`). Guía: `/fisc:ayuda`.
- Flujo: `/fisc:iniciar-tarea <issue o HU>` → implementar → `/fisc:revisar-cambios` → `/fisc:abrir-pr`.
- Los agentes abren PR **en borrador**. El merge, la aprobación y el despliegue a producción son del dueño (@smith-ch). La guardia del plugin bloquea esas acciones.
- Antes de escribir código de Next.js, lee la guía de `node_modules/next/dist/docs/`.
- Verificación antes del PR: `npm run build` · `npm --prefix backend run typecheck` · `npm --prefix frontend run typecheck`.
- Nunca leas ni escribas `.env*` (usa `.env.example`) ni pongas claves `service_role` en el código.
- Migraciones: archivo nuevo, nunca editar una versionada.

## Grafo de código (graphify)

Este repo usa [graphify](https://github.com/Graphify-Labs/graphify) para consultar el código sin leerlo entero y ahorrar tokens.

- Si existe `graphify-out/graph.json`, antes del primer `grep` o lectura de código para responder una pregunta sobre el código, consulta el grafo con identificadores reales: `graphify query "<nombre>"`, `graphify path "<A>" "<B>"`, `graphify explain "<concepto>"` o `graphify affected "<nodo>"`. Lee archivos solo en las líneas que el grafo ya ubicó. Incluye esta regla en el prompt de cada subagente que explore código.
- `graphify-out/GRAPH_REPORT.md` solo para revisar la arquitectura completa.
- Antes de confiar en un resultado, compara `git rev-parse --short HEAD` con «Built from commit» del reporte; si no coinciden, corre `graphify update .` (local, sin costo).
- El comando es `graphify`, nunca `python -m graphify`.

Instalación (una vez por persona): `uv tool install "graphifyy[sql]"`, luego en el repo `graphify update .` (construye el grafo) y `graphify hook install` (lo reconstruye tras cada commit o cambio de rama). Los hooks de Claude Code de graphify (`graphify claude install`) llevan la ruta de tu máquina: muévelos a `.claude/settings.local.json`, no al `settings.json` del repo. El grafo es local y no se versiona.
