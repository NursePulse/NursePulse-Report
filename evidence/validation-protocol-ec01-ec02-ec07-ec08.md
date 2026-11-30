# Protocolo de validación — EC-01, EC-02, EC-07, EC-08

> Objetivo de este documento: permitir correr, en una sola sesión por participante, la validación de las cuatro Experiment Cards cuyas historias ya están implementadas y desplegadas en producción (TB-US-01, TB-US-02, TB-US-07, TB-US-08). Al terminar, cada card debe quedar con una conclusión explícita — hipótesis confirmada o hipótesis nula — en la sección 8.4, no solo con "pendiente de medición".
>
> Este protocolo reutiliza y adapta el guion de validación ya aplicado en el Capítulo 6 (6.3.1), ajustado a lo que hoy está realmente construido. No reemplaza esas entrevistas (que validaron el producto antes de implementar estas historias); esta es la segunda vuelta, sobre el producto ya corregido.

## 0. Antes de empezar

- **Entorno:** usar producción (`application-web-nurse-pulse.vercel.app` + `backend-nursepulse-qfct.onrender.com`), ya que ambas están desplegadas. Si todavía no hay cuentas sintéticas verificadas en producción, correr en local contra `main`/`deploy/render-docker` y dejarlo anotado — la card queda con el mismo valor científico, solo cambia el entorno.
- **Cuentas necesarias:** al menos 2 enfermeros/as y 1 médico/a sintéticos, con acceso a pacientes y alertas de prueba ya cargados.
- **Consentimiento (leer antes de cada sesión, igual que en 6.3.1):**
  > "Hola, gracias por tu tiempo. Estamos evaluando un prototipo del sistema NursePulse después de corregir varios problemas que ustedes mismos señalaron, no tus conocimientos ni tu desempeño profesional. No existen respuestas correctas ni incorrectas; cualquier dificultad que encuentres nos ayuda a mejorar el diseño. ¿Aceptas que grabemos esta sesión únicamente con fines de análisis e investigación interna, manteniendo tu identidad confidencial y anónima?"
- **Grabar la sesión** (pantalla + audio si es posible). El enlace del video es evidencia obligatoria para cada card, igual que en el Capítulo 6.
- **Registrar cada fila de las tablas de la sección 2 a medida que ocurre**, no de memoria al final.

## 1. Participantes

| Participant ID | Rol | Años de experiencia | Fecha | Enlace de video |
|---|---|---|---|---|
| P-01 | Enfermero/a | | | |
| P-02 | Enfermero/a | | | |
| P-03 | Médico/a o coordinador/a | | | |

(Agregar filas si hay más participantes. El mínimo recomendado por la 8.2.5 para EC-08 es ~10 participantes × 5 preguntas = 50 respuestas; con menos participantes, dejarlo explícito como limitación en 8.4, no inflar la muestra.)

## 2. EC-01 — Autocompletado de antecedentes SBAR (TB-US-01)

**Pregunta que esta sesión responde:** ¿el autocompletado reduce el tiempo de preparación de antecedentes sin introducir discrepancias?

**Tarea guiada (condición A, To-Be):** "Vas a registrar el traspaso de turno de un paciente que ya tiene un traspaso anterior cargado. Completa el formulario SBAR como lo harías normalmente." (Cronometrar desde que abre el formulario hasta que guarda.)

**Tarea guiada (condición B, control):** mismo escenario clínico, pero con un paciente *sin* traspaso previo (o pidiendo ingresar los antecedentes a mano aunque el autocompletado esté disponible, para simular el ingreso manual). Alternar el orden A/B entre participantes.

**Preguntas de validación:**
1. ¿El texto que se autocompletó era correcto para este caso, o encontraste algo que tuviste que corregir?
2. ¿Revisaste el contenido autocompletado antes de guardar, o lo dejaste tal cual?

**Registro por participante:**

| Participant ID | Condición | Duración (s) | Hechos esperados | Hechos incorrectos | Correcciones hechas | ¿Completó? |
|---|---|---:|---:|---:|---:|---|
| | A | | | | | |
| | B | | | | | |

**Criterio de decisión (ya definido en la card, no inventar uno nuevo):** menor tiempo medio en A que en B, y ninguna mayor discrepancia en A que en B. Esto es un indicador complementario — por sí solo no valida la reducción de 15 pp de omisión de H-01 (eso lo mide EC-02).

## 3. EC-02 — Completitud del traspaso SBAR (TB-US-02)

**Pregunta que esta sesión responde:** ¿el formulario estructurado con indicadores de completitud reduce la omisión de elementos frente a un mensaje libre?

**Antes de la sesión:** definir por escrito la lista de elementos clínicos esperados para el escenario que se va a usar (por ejemplo: motivo de ingreso, último signo vital relevante, medicación pendiente, plan del turno entrante — ajustar a un caso sintético real).

**Tarea guiada (condición A, To-Be):** "Registra el traspaso de este paciente usando el formulario SBAR." Dejar que el participante vea los avisos "PENDIENTE" y el bloqueo de guardado si los usa, sin indicarle cuáles campos son puntuables.

**Tarea guiada (condición B, control):** "Registra el mismo traspaso, pero como un mensaje de texto libre, como lo harías por WhatsApp o de palabra." Mismo contenido clínico esperado, orden alternado con el resto del grupo.

**Registro por participante (idealmente con 2 evaluadores puntuando independientemente los mismos traspasos):**

| Participant ID | Condición | Elementos esperados | Elementos omitidos | Omisiones críticas | Duración (s) |
|---|---|---:|---:|---:|---:|
| | A | | | | |
| | B | | | | |

**Cálculo:** SOR (%) = elementos omitidos / elementos esperados × 100, por condición. Diferencia (pp) = SOR_B − SOR_A.

**Criterio de decisión (de la card, no renegociable acá):** H1 confirmada si la diferencia es ≥15 pp a favor de A. Si es menor, o si aparece alguna omisión crítica en A, se reporta como H0 — no forzar una lectura positiva.

## 4. EC-07 — Cierre seguro de alertas críticas (TB-US-07)

**Pregunta que esta sesión responde:** ¿la confirmación con motivo obligatorio impide cerrar una alerta crítica por accidente, y deja todo registrado?

**Batería de casos a ejecutar** (usar alertas sintéticas, no pacientes reales):

| Caso | Rol que lo intenta | Acción | Resultado esperado |
|---|---|---|---|
| 1 | Enfermero/a | Intentar cerrar una alerta | Bloqueado (solo médico/admin puede cerrar) |
| 2 | Médico/a | Abrir el diálogo de cierre y confirmar sin escribir motivo | Botón "Confirmar" deshabilitado |
| 3 | Médico/a | Abrir el diálogo, escribir motivo, pulsar "Cancelar" | 0 peticiones de cierre enviadas; la alerta sigue en su estado anterior |
| 4 | Médico/a | Escribir un motivo válido y confirmar | Alerta queda CERRADA, con responsable, fecha/hora y motivo visibles |
| 5 | Médico/a | Intentar cerrar la misma alerta otra vez | Rechazado (ya está cerrada) |

**Registro:**

| Case ID | Rol | Acción intentada | ¿Pedía confirmación? | ¿Tenía motivo? | ¿Se permitió? | Estado antes | Estado después | ¿Quedó en auditoría? | Esperado vs. obtenido |
|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | |
| 2 | | | | | | | | | |
| 3 | | | | | | | | | |
| 4 | | | | | | | | | |
| 5 | | | | | | | | | |

**Criterio de decisión (de la card):** H1 confirmada si **0 de 5 casos** terminan en un cierre indebido (sin confirmación, sin motivo, o por un rol sin permiso) y **100 % de los cierres válidos quedan con actor, motivo y fecha/hora en la auditoría**. Un solo caso fallido ya es H0.

## 5. EC-08 — Trazabilidad verificable del actor clínico (TB-US-08)

Esta card tiene dos partes independientes: comprensión (con participantes) y seguridad (sin participantes, directo contra la API).

### 5a. Comprensión del historial de auditoría (con participantes)

Generar de antemano 2-3 acciones sintéticas (un signo vital, una alerta atendida, una alerta cerrada) con actores distintos y conocidos.

**5 preguntas por participante**, mostrándole el historial/auditoría en pantalla:
1. ¿Quién registró este signo vital?
2. ¿A qué hora se atendió esta alerta?
3. ¿Quién la cerró y con qué motivo?
4. ¿Qué tipo de operación es esta entrada del log?
5. ¿Sobre qué paciente o entidad fue esta acción?

**Registro:**

| Participant ID | Pregunta | Respuesta correcta esperada | Respuesta del participante | ¿Correcta? | Duración (s) |
|---|---|---|---|---|---:|
| | 1 | | | | |
| | 2 | | | | |
| | 3 | | | | |
| | 4 | | | | |
| | 5 | | | | |

**Cálculo:** TAR (%) = respuestas correctas / respuestas totales × 100, agrupado por participante (no contar las 5 preguntas como independientes entre sí).

### 5b. Resistencia a la falsificación del actor (sin participantes, directo por API)

Repetir contra producción lo que ya se probó en local (documentado en `evidence/EC-07-cierre-seguro-alertas.md`):

| API Case ID | Petición enviada | Actor autenticado (token) | Actor en el payload | Actor persistido | ¿Pasó? |
|---|---|---|---|---|---|
| 1 | `PATCH /alerts/{id}/attend` con `{"attendedBy":"otro.usuario"}` | nurse.synthetic | otro.usuario | (debe ser nurse.synthetic) | |
| 2 | `POST /vital-sign-records` con un `nurseId` falso en el body | nurse.synthetic | (id falso) | (debe ser el id real del token) | |
| 3 | Petición sin token de autenticación | — | — | 401 esperado | |

**Criterio de decisión combinado para EC-08 (de la card):** H1 confirmada si TAR ≥85 % **y** 0 de los casos de la tabla 5b logran falsificar el actor. Si cualquiera de las dos condiciones falla, es H0 — aunque la otra sí se cumpla, repórtenlo como H0 parcial y digan cuál de las dos fue la que no.

## 6. Qué hacer con los resultados

Para cada una de las 4 cards (EC-01, EC-02, EC-07, EC-08):

1. Calcular el indicador según la fórmula de la card (no inventar una nueva).
2. Comparar contra el criterio de decisión ya escrito en la card (sección "Criterio de decisión" de 8.1.5) — no bajar el umbral para que "dé bien".
3. Escribir un párrafo de conclusión en la card correspondiente (reemplazando la línea "Estado de validación experimental: pendiente de medición") con: el resultado numérico, si se confirmó H1 o H0, y el enlace al registro completo de la sesión (video + esta tabla llena).
4. Si una card da H0, repórtenlo igual — un hallazgo honesto de que algo no mejoró (o empeoró) vale más para la nota que una conclusión fabricada, y es exactamente lo que el profesor va a contrastar contra el registro.

Esto alimenta directamente la sección 8.4 (Experiment Aftermath & Analysis) y el 8.3.4.2 (Registro de Entrevistas), que hoy están vacíos.
