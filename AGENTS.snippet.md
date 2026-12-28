## Estrategia full DeepSeek (PDF)

> Un solo modelo, `deepseek/deepseek-flash`, diferenciando los roles por variante de razonamiento
> (`#none`, `#low`, `#high`, `#max`). Sin segundo proveedor ni modelo. `opencode.json` fija `model`
> y `default_agent: orchestrator`; cada agente declara su variante en su frontmatter.

| rol | agente | variante | uso |
|---|---|---|---|
| Orquestación | `orchestrator` | `#none` | primary por defecto; descompone, enruta y cierra. No lee código; contexto de trabajo <5K (sin contar instrucciones fijas) |
| Planificación | `planner` | `#high` | subagent solo si el problema es complejo; plan de modificación, sin editar |
| Ejecución | `worker` | `#low` | subagent con fragmento de código + frase de objetivo; contexto de trabajo <3K (sin contar instrucciones fijas); salida `COMPLETADO`/`FALLIDO` |
| Auditoría | `auditor` | `#max` | subagent después de cambios clave, no en cada línea; solo reporta |

Flujo: `Usuario -> orchestrator (none) -> [planner (high) si hace falta] -> workers (low) -> auditor (max)`.

- **Ahorro:** `planner` solo para problemas complejos; `auditor` solo al cerrar un bloque de cambios
  clave; el orquestador no lee código ni vuelca salidas crudas. Los especialistas por dominio se
  activan solo cuando el riesgo o el dominio lo justifica, no en cada ronda.
- **Caché:** mantener estable el prefijo del contexto (system prompt, estructura y reglas del
  proyecto) para aprovechar el acierto de caché. No reescribir instrucciones que no cambian.
- **Horario valle:** las sesiones largas de codificación van fuera de los días laborables
  9:00-12:00 y 14:00-18:00 UTC+8; fin de semana es valle todo el día.
- **Ventana:** `deepseek/deepseek-flash` tiene 1M de contexto; no cortar a los 90k. El runtime
  compacta cerca del límite (`compaction.buffer: "15%"`) y DCP poda/comprime solo al 75–85 %.

### Disparadores de especialistas (según GT, no por ronda)

| situación | agente |
|---|---|
| **Antes** de un cambio complejo o de riesgo | `planner` si hace falta plan; y solo el especialista del dominio tocado (`impacto`, `seguridad`, `rendimiento`, `uxui` o `docker`) |
| **Después** de un bloque de cambios clave | `auditor`; `revisor` o el especialista solo si el auditor o el riesgo lo justifica |
| datos, consultas o UI pesada | `rendimiento`, con número medido |
| auth, permisos, exposición o secretos | `seguridad` |
| UI/UX | `uxui` |
| documentación a redactar o desincronizada | `docs` |
| comportamiento de los agentes | `agentes` |
| falta contexto de código | `explore`; varios pasos independientes → `general` |
| contenedores, Dockerfile, Compose o diagnosticar un stack | `docker` |
| código Go (concurrencia, errores, interfaces, tests) en un repo Go | `golang` |

**Presupuesto:** `opencode-free-budget` solo cuenta modelos `opencode/*-free`; `deepseek/deepseek-flash` es de paga y no lo vigila. Para acotar gasto de paga hace falta otro guard o usar el modelo free con variantes `#low/#high/#max` (sin `#none`).
