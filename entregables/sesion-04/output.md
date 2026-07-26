# Historias de usuario — FlowSync MVP

> Fuente: `docs\PRD.md` (sección 3 — Requisitos funcionales)
> Extraídas mediante prompt estructurado (rol, objetivo, contexto, alcance, formato, AC, agrupación, restricciones, clarificación).

---

## Autenticación y gestión de cuenta (referencia: sección 3.1 del PRD)

### Historia 1: Registro de cuenta
**Como** usuario visitante, **quiero** crear una cuenta con mi email y contraseña, **para** poder empezar a usar FlowSync.

**Criterios de aceptación:**
1. Given soy un visitante sin cuenta y estoy en la pantalla de registro, When ingreso un email válido no registrado y una contraseña de al menos 8 caracteres y confirmo, Then el sistema crea mi cuenta y me autentica.
2. Given estoy en la pantalla de registro, When ingreso una contraseña con menos de 8 caracteres, Then el sistema muestra un error de validación comprensible y no crea la cuenta.
3. Given estoy en la pantalla de registro, When ingreso un email con formato inválido, Then el sistema muestra un error de validación comprensible y no crea la cuenta.
4. Given completo el registro exitosamente, When la cuenta se crea, Then recibo un token de acceso que me mantiene autenticado sin iniciar sesión de nuevo.

### Historia 2: Manejo de email duplicado
**Como** usuario visitante, **quiero** que el sistema me indique si el email ya está registrado, **para** ir directamente a iniciar sesión en lugar de crear una cuenta duplicada.

**Criterios de aceptación:**
1. Given un email ya existe en el sistema, When intento registrarme con ese email, Then el sistema muestra un mensaje indicando que el email ya está registrado.
2. Given se muestra el mensaje de email duplicado, When lo veo, Then se me ofrece una acción para ir a la pantalla de inicio de sesión.
3. Given el email está duplicado, When se muestra el error, Then no se crea una cuenta nueva ni se modifica la existente.

### Historia 3: Inicio de sesión
**Como** usuario registrado, **quiero** iniciar sesión con mi email y contraseña, **para** acceder a mis tareas.

**Criterios de aceptación:**
1. Given tengo una cuenta registrada, When ingreso mi email y contraseña correctos, Then el sistema me autentica y me lleva a mi listado de tareas.
2. Given tengo una cuenta registrada, When ingreso una contraseña incorrecta, Then el sistema muestra un error de validación comprensible y no me autentica.
3. Given ingreso un email no registrado, When intento iniciar sesión, Then el sistema muestra un error indicando que las credenciales son inválidas *(asumido: el PRD no especifica el texto exacto del mensaje)*.
4. Given inicio sesión exitosamente, When la autenticación se completa, Then obtengo un token de acceso válido para mantener la sesión.

### Historia 4: Cierre de sesión
**Como** usuario autenticado, **quiero** cerrar sesión, **para** proteger el acceso a mis tareas cuando termino de usar la aplicación.

**Criterios de aceptación:**
1. Given estoy autenticado, When selecciono cerrar sesión, Then mi token de acceso deja de ser válido para futuras peticiones.
2. Given cerré sesión, When intento acceder a una pantalla que requiere autenticación, Then soy redirigido a la pantalla de inicio de sesión.
3. Given cerré sesión, When vuelvo a abrir la aplicación, Then no veo mis tareas hasta iniciar sesión de nuevo.

### Historia 5: Onboarding tras registro
**Como** usuario recién registrado, **quiero** ver una pantalla de bienvenida que explique qué hace FlowSync, **para** entender rápidamente el valor de la aplicación y saber cómo empezar.

**Criterios de aceptación:**
1. Given completo el registro exitosamente, When llego a la aplicación por primera vez, Then veo una pantalla de bienvenida con una frase que explica qué hace FlowSync.
2. Given estoy en la pantalla de bienvenida, When la reviso, Then veo una invitación explícita a crear mi primera tarea.
3. Given selecciono la invitación a crear tarea *(asumido: existe un elemento de UI para ello; el PRD no detalla cuál)*, When la selecciono, Then soy dirigido al flujo de creación de tarea.

---

## Gestión de tareas / CRUD (referencia: sección 3.2 del PRD)

### Historia 6: Crear tarea
**Como** usuario autenticado, **quiero** crear una tarea indicando al menos un título, **para** registrar un nuevo pendiente en FlowSync.

**Criterios de aceptación:**
1. Given estoy en el formulario de creación de tarea, When ingreso un título y confirmo, Then la tarea se crea con estado `pending`.
2. Given estoy creando una tarea, When no ingreso un título, Then el sistema muestra un error de validación comprensible y no crea la tarea.
3. Given estoy creando una tarea, When dejo la descripción y la fecha límite vacías, Then la tarea se crea correctamente sin esos campos.
4. Given creo una tarea con fecha límite, When confirmo, Then la fecha límite queda asociada a la tarea.

### Historia 7: Ver listado de tareas
**Como** usuario autenticado, **quiero** ver el listado de mis tareas, **para** saber qué pendientes tengo.

**Criterios de aceptación:**
1. Given tengo hasta 200 tareas, When accedo al listado, Then las tareas cargan en menos de 1 segundo.
2. Given tengo tareas con distintos estados, When accedo al listado, Then veo el título y estado de cada tarea.
3. Given otro usuario tiene sus propias tareas, When accedo a mi listado, Then no veo tareas de otros usuarios.
4. Given accedo al listado desde un dispositivo móvil, When se carga la pantalla, Then el listado se muestra de forma usable (responsive).

### Historia 8: Editar tarea
**Como** usuario autenticado, **quiero** editar cualquier campo de una tarea existente, **para** mantener actualizada la información de mis pendientes.

**Criterios de aceptación:**
1. Given tengo una tarea existente, When modifico su título, descripción o fecha límite y guardo, Then los cambios se reflejan en la tarea.
2. Given edito una tarea y dejo el título vacío, When intento guardar, Then el sistema muestra un error de validación y no guarda el cambio.
3. Given edito la fecha límite de una tarea, When guardo el cambio, Then la nueva fecha queda registrada en la tarea.

### Historia 9: Borrar tarea
**Como** usuario autenticado, **quiero** borrar una tarea, **para** eliminar pendientes que ya no necesito.

**Criterios de aceptación:**
1. Given tengo una tarea existente, When la borro, Then la tarea desaparece de mi listado.
2. Given confirmo la eliminación *(asumido: existe un paso de confirmación; el PRD no lo detalla)*, When confirmo, Then la tarea se elimina de forma permanente.
3. Given borro una tarea, When la elimino, Then ya no puedo acceder a ella desde ninguna vista de FlowSync.

### Historia 10: Cambiar estado de tarea
**Como** usuario autenticado, **quiero** cambiar el estado de una tarea, **para** reflejar su progreso (por ejemplo, marcarla como completada).

**Criterios de aceptación:**
1. Given tengo una tarea en estado `pending`, When cambio su estado a `completed`, Then la tarea queda marcada como completada.
2. Given tengo una tarea, When cambio su estado a `archived`, Then la tarea queda archivada.
3. Given creo una nueva tarea, When se guarda por primera vez, Then su estado inicial es `pending`.
4. Given cambio el estado de una tarea, When el cambio se guarda, Then el nuevo estado se refleja inmediatamente en el listado.

---

## Organización y filtrado (referencia: sección 3.3 del PRD)

### Historia 11: Filtrar tareas por estado
**Como** usuario autenticado, **quiero** filtrar mis tareas por estado, **para** encontrar rápidamente las que me interesan.

**Criterios de aceptación:**
1. Given tengo tareas en distintos estados, When selecciono el filtro `pending`, Then solo veo las tareas con ese estado.
2. Given aplico un filtro, When selecciono `completed`, Then solo veo las tareas completadas.
3. Given tengo un filtro activo, When lo quito o selecciono ver todas *(asumido: existe una opción para ver todas las tareas sin filtrar)*, Then veo nuevamente todas mis tareas.

### Historia 12: Orden por defecto del listado
**Como** usuario autenticado, **quiero** ver mi listado de tareas ordenado con las más relevantes para hoy primero, **para** priorizar rápidamente qué hacer.

**Criterios de aceptación:**
1. Given tengo tareas con distintas fechas límite, When accedo al listado sin filtros, Then las tareas se muestran priorizando las relevantes para hoy *(el criterio exacto de ordenación no está definido en el PRD — ver ambigüedades)*.
2. Given no he aplicado ningún orden manual, When accedo al listado, Then el orden por defecto se aplica automáticamente sin acción del usuario.

### Historia 13: Estado vacío
**Como** usuario autenticado, **quiero** ver un estado vacío con invitación a crear mi primera tarea cuando no tengo ninguna, **para** saber cómo empezar a usar FlowSync.

**Criterios de aceptación:**
1. Given soy un usuario nuevo sin tareas creadas, When accedo al listado, Then veo un estado vacío con un mensaje y una invitación a crear la primera tarea.
2. Given todas mis tareas están archivadas, When accedo al listado, Then veo el mismo estado vacío con invitación a crear una tarea.
3. Given estoy en el estado vacío, When creo mi primera tarea, Then el estado vacío desaparece y la tarea aparece en el listado.

---

## Exportación (referencia: sección 3.4 del PRD)

### Historia 14: Exportar tareas a CSV
**Como** usuario autenticado, **quiero** exportar mis tareas a un archivo CSV, **para** conservar o llevarme mis datos fuera de FlowSync.

**Criterios de aceptación:**
1. Given tengo tareas creadas, When solicito la exportación, Then se genera un archivo CSV descargable.
2. Given se genera el CSV, When lo abro, Then contiene como mínimo las columnas título, descripción, estado y fecha límite de cada tarea.
3. Given exporto mis tareas, When se genera el archivo, Then solo incluye mis propias tareas, nunca las de otro usuario.
4. Given no tengo ninguna tarea, When solicito la exportación, Then obtengo un CSV válido sin filas de datos *(asumido: comportamiento ante lista vacía no especificado en el PRD)*.

---

## Sincronización con Google Calendar (referencia: sección 3.5 del PRD)

### Historia 15: Conectar cuenta de Google
**Como** usuario autenticado, **quiero** conectar mi cuenta de Google a FlowSync, **para** que mis tareas con fecha se sincronicen con mi Google Calendar.

**Criterios de aceptación:**
1. Given estoy autenticado en FlowSync, When inicio el flujo de conexión con Google, Then soy redirigido al proceso de autorización OAuth de Google.
2. Given autorizo el acceso en Google, When el proceso OAuth se completa, Then FlowSync queda conectado a mi cuenta y lo indica en la interfaz.
3. Given cancelo o rechazo la autorización en Google, When vuelvo a FlowSync, Then mi cuenta de Google no queda conectada y no se produce ningún error no controlado.
4. Given mi cuenta de Google está conectada, When se almacenan mis tokens de acceso, Then se guardan de forma segura y no accesible por otros usuarios.

### Historia 16: Creación automática de evento
**Como** usuario con Google Calendar conectado, **quiero** que mis tareas con fecha límite aparezcan como eventos en mi calendario, **para** ver mis pendientes junto con el resto de mi agenda.

**Criterios de aceptación:**
1. Given tengo mi cuenta de Google conectada, When creo una tarea con fecha límite, Then se crea un evento correspondiente en Google Calendar.
2. Given creo una tarea sin fecha límite, When la guardo, Then no se crea ningún evento en Google Calendar.
3. Given asigno una fecha límite a una tarea que antes no la tenía, When guardo el cambio, Then se crea el evento correspondiente.

### Historia 17: Actualización de evento al cambiar fecha
**Como** usuario con Google Calendar conectado, **quiero** que el evento en mi calendario se actualice al cambiar la fecha de una tarea, **para** que mi calendario refleje siempre mis fechas límite reales.

**Criterios de aceptación:**
1. Given una tarea tiene un evento asociado, When cambio su fecha límite en FlowSync, Then el evento en Google Calendar se actualiza a la nueva fecha.
2. Given cambio la fecha de una tarea, When la sincronización se completa, Then el evento conserva el resto de su información *(asumido: título/descripción del evento; el PRD no detalla qué otros campos se sincronizan)*.

### Historia 18: Eliminación o marcado de evento al completar/borrar tarea
**Como** usuario con Google Calendar conectado, **quiero** que el evento se elimine o marque al completar o borrar una tarea, **para** que mi calendario no muestre pendientes que ya no aplican.

**Criterios de aceptación:**
1. Given una tarea tiene un evento asociado, When borro la tarea en FlowSync, Then el evento correspondiente se elimina de Google Calendar.
2. Given una tarea tiene un evento asociado, When marco la tarea como `completed`, Then el evento se elimina o se marca según corresponda *(el PRD no especifica cuál de las dos opciones — ver ambigüedades)*.
3. Given archivo una tarea con evento asociado *(asumido: `archived` se trata igual que completar/borrar a efectos de sincronización; el PRD no lo distingue)*, When la archivo, Then el evento se actualiza de forma consistente con ese comportamiento.

### Historia 19: Desconexión de cuenta de Google
**Como** usuario con Google Calendar conectado, **quiero** poder desconectar mi cuenta de Google en cualquier momento, **para** dejar de compartir mi calendario con FlowSync cuando lo desee.

**Criterios de aceptación:**
1. Given tengo mi cuenta de Google conectada, When selecciono desconectar, Then FlowSync deja de sincronizar tareas con Google Calendar.
2. Given desconecto mi cuenta de Google, When reviso mis tareas en FlowSync, Then todas mis tareas ya creadas permanecen intactas.
3. Given desconecté mi cuenta, When quiero volver a sincronizar, Then puedo reconectar siguiendo el flujo de conexión OAuth nuevamente *(asumido: reutiliza el mismo flujo inicial)*.

### Historia 20: Manejo de errores de sincronización
**Como** usuario con Google Calendar conectado, **quiero** que mis tareas se guarden en FlowSync aunque la sincronización con Google falle, **para** no perder información cuando Google Calendar no está disponible.

**Criterios de aceptación:**
1. Given la API de Google Calendar no está disponible o devuelve error, When creo o edito una tarea con fecha límite, Then la tarea se guarda correctamente en FlowSync aunque el evento no se sincronice de inmediato.
2. Given una sincronización falló, When el sistema lo detecta, Then se reintenta más tarde.
3. Given ocurre un error o reintento de sincronización, When se ejecuta la operación, Then queda registrado en logs para diagnóstico.

---

## Notas / ambigüedades abiertas

- **Orden por defecto del listado (3.3):** el PRD delega el criterio exacto de "relevancia para hoy" al equipo durante el refinamiento; no se incluyó como AC verificable en Historia 12.
- **Sincronización inversa Google → FlowSync (3.5):** el PRD marca este alcance como deseable pero pendiente de un spike técnico; no se generaron historias para editar un evento en Google y reflejarlo en FlowSync.
- **Comportamiento exacto al completar una tarea (3.5):** el PRD dice "se elimina o se marca según corresponda" sin definir cuál de las dos opciones aplica — Historia 18, AC 2.
- **Tratamiento de tareas archivadas frente a sincronización (3.5):** no distinguido explícitamente de completar/borrar — Historia 18, AC 3.
- Varios elementos de UI (confirmación antes de borrar, opción "ver todas" en filtros, botón de invitación en onboarding) se marcaron como `(asumido)` por no estar detallados en el PRD a nivel de interfaz.

**Total: 20 historias en 5 módulos**, todas trazables a la sección 3 del PRD.
