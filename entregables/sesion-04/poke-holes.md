# Poke holes — Historia 10: Cambiar estado de tarea

> Historia bajo análisis (referencia: `entregables/sesion-04/output.md`, sección "Gestión de tareas / CRUD")

### Historia 10: Cambiar estado de tarea
**Como** usuario autenticado, **quiero** cambiar el estado de una tarea, **para** reflejar su progreso (por ejemplo, marcarla como completada).

**Criterios de aceptación:**
1. Given tengo una tarea en estado `pending`, When cambio su estado a `completed`, Then la tarea queda marcada como completada.
2. Given tengo una tarea, When cambio su estado a `archived`, Then la tarea queda archivada.
3. Given creo una nueva tarea, When se guarda por primera vez, Then su estado inicial es `pending`.
4. Given cambio el estado de una tarea, When el cambio se guarda, Then el nuevo estado se refleja inmediatamente en el listado.

---

## Análisis crítico

### Edge cases no cubiertos
- **Transiciones "hacia atrás"**: ¿se puede reabrir una tarea `completed` → `pending`, o `archived` → `pending`/`completed`? Ningún AC prueba estas direcciones; solo se cubre `pending → completed` y (implícitamente) `* → archived`.

### Supuestos implícitos no declarados
- Se asume que **todas las transiciones entre los 3 estados están permitidas** sin restricciones (no hay una máquina de estados definida en el PRD ni en la historia).
- Se asume que el cambio de estado **no requiere confirmación** del usuario (a diferencia de Historia 9, donde sí se marcó como asumido un paso de confirmación al borrar).
- AC 3 ("estado inicial es `pending`") en realidad **prueba la creación de la tarea, no un cambio de estado** — es una duplicación del alcance de la Historia 6, no algo propio de esta historia.

### Escenarios faltantes
- **Efecto del cambio de estado sobre la sincronización con Google Calendar**: el PRD (3.5) indica explícitamente que completar o borrar una tarea elimina/marca el evento correspondiente, pero esta historia no menciona ningún AC sobre ese efecto lateral — queda huérfano entre esta historia y la Historia 18.
- **Efecto sobre archivar y el calendario**: tampoco se aclara si archivar dispara el mismo comportamiento de sincronización que completar (mismo vacío ya señalado en Historia 18, pero aquí falta el AC recíproco desde el lado de "cambiar estado").
