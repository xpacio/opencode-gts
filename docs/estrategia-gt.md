# Estrategia GT — full DeepSeek

Resumen limpio del PDF original [`estrategia-gt.pdf`](estrategia-gt.pdf), con la
implementación equivalente para OpenCode V2.

## Tesis

Un solo modelo: `deepseek/deepseek-flash`. Los roles se diferencian por **variante
de razonamiento** (`#none`, `#low`, `#high`, `#max`), no por proveedor ni modelo.
El PDF reporta para V4.1 Flash 1214:

- Codificación: **76.5 %** vs 70.9 % de Haiku 5.5.
- Sesiones agénticas largas: **68.0 %** vs 66.5 %.
- Ventana de **1M tokens**, salida máxima de 384K.
- KV Cache comprimido a 1/4 del HBM de la generación anterior; acierto de caché
  a **1/47** del precio de entrada sin caché.

Precios oficiales por millón de tokens (valle / pico):

| Concepto | Horario valle | Horario pico |
|---|---|---|
| Entrada con acierto de caché | $0.003 | $0.006 |
| Entrada sin caché | $0.141 | $0.283 |
| Salida | $0.565 | $1.131 |

## Roles

| Rol | Agente | Variante | Uso |
|---|---|---|---|
| Orquestación | `orchestrator` | `#none` | primary por defecto; descompone, enruta y cierra. No lee código; contexto de trabajo <5K |
| Planificación | `planner` | `#high` | subagent solo si el problema es complejo; plan de modificación, sin editar |
| Ejecución | `worker` | `#low` | subagent con fragmento de código + frase de objetivo; contexto de trabajo <3K; salida `COMPLETADO`/`FALLIDO` |
| Auditoría | `auditor` | `#max` | subagent después de bloques de cambios clave, no en cada línea; solo reporta |

Flujo: `Usuario -> orchestrator (none) -> [planner (high) si hace falta] -> workers (low) -> auditor (max)`.

Reglas de ahorro:

- `planner` solo para problemas complejos (causa raíz, diseño, varios archivos con
  riesgo); no en cada ronda.
- Cada `worker` recibe solo el fragmento relevante y una frase de objetivo, con
  contexto de trabajo <3K; devuelve salida corta.
- `auditor` solo al cerrar un bloque de cambios clave; no revisa cada línea.
- El orquestador nunca lee código: recibe descripción del problema, handoff y
  reportes breves. Los límites `<5K`/`<3K` excluyen las instrucciones fijas que
  OpenCode inyecta en cada agente.
- Especialistas por dominio (`impacto`, `seguridad`, `revisor`, `rendimiento`,
  `uxui`, `docs`, `docker`, etc.) solo cuando el riesgo o el dominio lo justifica;
  no se activan por inercia en cada ronda.

## Caché y horario valle

- Mantener estable el prefijo del contexto: system prompt, estructura del
  proyecto y reglas de negocio que no cambian. Cada cambio de prefijo invalida el
  acierto de caché.
- Programar sesiones largas de codificación fuera de los días laborables
  09:00–12:00 y 14:00–18:00 UTC+8. Fin de semana es valle todo el día.

## Costo estimado del PDF

Sesión de codificación de 2 horas (aproximadamente $0.20 en valle):

| Rol | Llamadas | Contexto/llamada | Costo |
|---|---|---|---|
| orchestrator | 200 | 5K (80 % caché) | $0.003 |
| planner | 20 | 30K | $0.085 |
| worker | 200 | 3K | $0.085 |
| auditor | 10 | 20K | $0.028 |
| **Total** | | | **~$0.20** |

## Implementación OpenCode V2

El PDF muestra configuración estilo V1 (`agent` en `opencode.json` y
`options.reasoningEffort`). En OpenCode V2 se usa:

- Agentes Markdown en `~/.config/opencode/agents/` (incluidos en este repo).
- Referencias de modelo con variante: `deepseek/deepseek-flash#none`,
  `#high`, `#low`, `#max` en el frontmatter de cada agente.
- `model`, `default_agent` y `compaction` en `~/.config/opencode/opencode.json`
  (ver `config/opencode.example.json`).
- DCP opcional con umbrales `75 %`/`85 %` (`config/dcp.jsonc`) para no competir
  con la ventana de 1M ni con la caché.
