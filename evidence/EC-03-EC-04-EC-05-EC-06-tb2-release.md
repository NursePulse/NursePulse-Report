# Evidencia — EC-03, EC-04, EC-05, EC-06 (entrega TB2)

> Estado al 30/11/2026. Ninguno de los cuatro cambios está todavía fusionado en rama protegida ni desplegado en producción. Este documento registra lo que realmente se implementó, se probó y en qué rama/PR está — no se reporta como "hecho" nada que no tenga ese respaldo.

## EC-03 — TB-US-03: Observaciones clínicas en signos vitales

**Implementación.** Campo `observations` (texto opcional, máx. 1000 caracteres) agregado de extremo a extremo:

- **Backend** — [`BackendNursePulse` PR #19](https://github.com/NursePulse/Backend-NursePulse/pull/19), rama `feature/vital-sign-observations-ec03` → `deploy/render-docker`. Columna nueva nullable en `vital_sign_records` (sin migración de datos, compatible con registros existentes); validado en el agregado `VitalSignRecord`, el comando, los recursos REST de entrada/salida y el assembler de persistencia.
- **Web** — [`Application-Web-Nurse-Pulse` PR #8](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/8) (apilado sobre PR #7). Campo de texto multilínea "Observaciones clínicas (opcional)" en el formulario de registro y columna nueva en la tabla de historial.
- **Móvil** — rama `feature/ec03-ec04-vitals-observations-idempotency` (sin PR todavía, por regla propia del repo — ver más abajo). Campo de texto en la hoja de registro y texto visible en cada tarjeta del historial.

**Criterios de aceptación verificados:**

| # | Criterio | Evidencia |
|---|---|---|
| 1 | Registrar signos vitales con observaciones | Prueba `savesAndReturnsOptionalObservations` (backend) |
| 2 | Registrar signos vitales sin observaciones | Mismo test: segunda rama sin observaciones devuelve `null` |
| 3 | Recuperar las observaciones tras recargar | Cubierto por el assembler de persistencia (`toDomainFromPersistence`) y el response DTO; no probado todavía contra producción (depende del merge) |
| 4 | Rechazar mediciones inválidas sin perder los demás datos | Prueba `rejectsObservationsLongerThan1000Characters`; el resto de validaciones de signos vitales no se tocó |

**Pruebas automatizadas reales:**
- Backend: `mvn test` → 142/142, 0 fallos (140 base + 2 nuevas). `mvn clean package` → éxito.
- Web: `npm test` → 138/138, 0 fallos. `npm run build` → éxito.
- Móvil: `flutter analyze` → sin incidencias. `flutter test` → 965/965, 0 fallos. `flutter build apk --release` → éxito (APK de 59.2 MB).

**Umbral experimental original (card EC-03):** ≥90 % de registros correctos al primer intento y ≤5 % de omisiones esenciales. **No medido todavía** — requiere sesiones con participantes sobre el entorno desplegado (ver protocolo en [`validation-protocol-ec01-ec02-ec07-ec08.md`](validation-protocol-ec01-ec02-ec07-ec08.md); este protocolo debería extenderse a EC-03/EC-04/EC-05/EC-06 en la siguiente ronda).

## EC-04 — TB-US-04: Confirmación de guardado en móvil

**Estado de partida.** La hoja de registro móvil ya tenía guardia contra pulsaciones repetidas (`_busy`, y `state.saving` a nivel de notifier), SnackBar de éxito solo tras respuesta del backend, y conservación del formulario ante error. Eso se reutilizó sin tocar.

**Completado en esta entrega** (rama `feature/ec03-ec04-vitals-observations-idempotency`):
- Indicador visible de procesamiento: `CircularProgressIndicator` junto al texto "Guardando…" en el botón (antes solo cambiaba el texto).
- Prevención de duplicados ante timeout/reintento: cuando el guardado falla por `receiveTimeout` o `connectionError` de Dio —casos en los que la petición pudo haber llegado al servidor—, el notifier bloquea un reintento inmediato con el mismo contenido durante 15 segundos y pide explícitamente revisar el historial antes de reintentar, en vez de reenviar la misma petición en silencio.

**Lo que esto NO es:** no es idempotencia real del lado del servidor (el backend no expone una clave de idempotencia y el alcance de esta fase excluye modificar el backend desde el móvil, por instrucción propia del repo). Es una mitigación del lado del cliente: reduce el riesgo del caso más común (reintento inmediato tras timeout) sin poder garantizarlo matemáticamente. Debe quedar explícito en la sustentación.

**Pruebas:** incluidas en la misma corrida de `flutter test` (965/965) — no se agregó un test unitario dedicado al guard de ambigüedad por restricción de tiempo; queda como pendiente de pulido si el profesor lo pide.

**Umbral experimental original (card EC-04):** ≥20 % de reducción de tiempo respecto a web, no inferioridad de finalización de 10 pp, sin aumento de errores. **No medido** — requiere sesiones comparativas móvil/web con participantes.

## EC-05 — TB-US-05: Evolución clínica integrada

**Hallazgo al revisar antes de implementar:** la vista `patient-monitoring` ya inyectaba `ClinicalEventStore` y tenía un `computed` `patientEvents()`, pero **nunca llamaba a `loadEvents()`** — el panel de eventos clínicos estaba cableado pero mostraba vacío siempre. Corregido como parte de esta entrega ([`Application-Web-Nurse-Pulse` PR #8](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/8)).

**Completado:**
- Panel "Eventos clínicos" ahora poblado, con estado vacío explícito si no hay eventos.
- Gráfico de tendencias (SVG inline, sin dependencia nueva) para los 6 parámetros registrados (FC, FR, TA sistólica, TA diastólica, SpO₂, temperatura), con selector de parámetro y filtro temporal (24 h / 7 días / 30 días / todo), orden cronológico y estado vacío cuando no hay mediciones en el rango — **no se generan mediciones ficticias**.
- Historial tabular existente, permisos de acceso y layout de la pantalla se conservaron sin reconstrucción.

**Pruebas:** `npm test` 138/138, `npm run build` éxito (mismos resultados reportados en EC-03/EC-06, es el mismo PR).

**Umbral experimental original (card EC-05):** ≥30 % de reducción del tiempo de consulta, sin incrementar respuestas incorrectas. **No medido** — requiere tareas cronometradas con participantes sobre el entorno desplegado.

## EC-06 — TB-US-06: Priorización de alertas

**Base reutilizada:** [`Application-Web-Nurse-Pulse` PR #7](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/7) (verde, mergeable, no fusionado todavía) ya agregó filtros por los 4 niveles de severidad (Críticas/Altas/Moderadas/Bajas) más Cerradas, y un estado vacío por filtro. El PR #8 de esta entrega se apiló sobre esa rama para no duplicar ese trabajo.

**Completado en PR #8:**
- Filtros adicionales por estado: "Activas" (solo `OPEN`) y "Atendidas" (solo `ATTENDED`), junto a los de severidad y "Cerradas" ya existentes.
- Orden de las alertas pendientes por severidad (Crítica > Alta > Moderada > Baja) y luego por fecha descendente — antes solo se ordenaba por fecha.
- Distinción visual de los 4 niveles de severidad (icono, etiqueta y borde de tarjeta con color propio para cada uno) — antes solo había una distinción binaria crítica/no-crítica.
- Se conservaron sin modificar: el detalle en línea de cada alerta (paciente, tipo, estado, trazabilidad de quién atendió/cerró), el diálogo de confirmación con motivo obligatorio de EC-07, y las restricciones de rol para cerrar alertas.

**Decisión de alcance:** no se construyó una vista de detalle separada (pantalla/modal dedicado) — la card de la especificación pide "permitir consultar el detalle", y la información de detalle ya está visible en línea en cada tarjeta de alerta. Si el profesor exige una vista de detalle dedicada, queda pendiente.

**Pruebas:** `npm test` 138/138, `npm run build` éxito.

**Umbral experimental original (card EC-06):** ≥30 % de reducción del tiempo de reconocimiento y ≥90 % de acierto. **No medido** — requiere tareas cronometradas con participantes.

## Resumen de ramas y PRs de esta entrega

| Repositorio | Rama | PR | Base | Estado CI | Bloqueo real |
|---|---|---|---|---|---|
| Backend | `feature/vital-sign-observations-ec03` | [#19](https://github.com/NursePulse/Backend-NursePulse/pull/19) | `deploy/render-docker` | ✅ `build-and-test` verde | Falta aprobación de 1 revisor (rama protegida) |
| Web | `feature/ec03-ec05-ec06-vitals-monitoring-alerts` | [#8](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/8) | `fix/audit-high-severity-defects` (PR #7, sin fusionar) | ✅ verde | Depende de que PR #7 se fusione primero; después, de este propio PR |
| Móvil | `feature/ec03-ec04-vitals-observations-idempotency` | *(sin abrir)* | `fix/audit-high-severity-defects` (PR #23) | `flutter test`/`analyze` verdes localmente | El `AGENTS.md` del repo prohíbe abrir PR sin indicación explícita del usuario; rama publicada y lista |

**Nada de esto está desplegado en producción todavía.** La prueba en producción, la medición de los umbrales experimentales originales de cada card y la actualización de 8.3.3/8.4 con resultados reales quedan pendientes del merge y de sesiones con participantes — exactamente como se documentó para EC-07/EC-08 en el ciclo anterior.
