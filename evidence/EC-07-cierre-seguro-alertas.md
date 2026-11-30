# Evidencia EC-07 · TB-US-07 · TB-US-08: Attend y cierre seguro de alertas clínicas

> Documento de evidencia técnica (30/11/2026). **Todos los datos son sintéticos**: los usuarios `nurse.synthetic` y `doctor.synthetic`, el "Paciente Sintetico" y las alertas se crearon en una base H2 local, no en producción.
> Las capturas de la sección 4 se tomaron con las aplicaciones ejecutándose **en local**. **Actualización (30/11/2026):** los PR #16, #17 (Backend) y #6 (Frontend) ya se fusionaron y desplegaron en producción (Render y Vercel), verificado contra el contrato real de la API y el bundle publicado. Falta repetir el procedimiento funcional en producción con cuentas sintéticas verificadas por correo (Brevo); las capturas de esta sección siguen siendo de local.

## 1. Versiones analizadas

| Componente | Desplegado al iniciar el análisis | Cómo se comprobó |
|---|---|---|
| Frontend (Vercel, `application-web-nurse-pulse.vercel.app`) | `main` @ `43ac3b7` | El bundle publicado (`main-UVWUEWRS.js`) contiene `acknowledge(n){return this.http.patch(`${this.baseUrl}/${n}/attend`,null)}` y las rutas `forgot-password`/`reset-password`, que solo existen en `43ac3b7`. |
| Backend (Render, `backend-nursepulse-qfct.onrender.com`) | `deploy/render-docker` @ `2a73581` | `/v3/api-docs` publica `AttendAlertResource{attendedBy*}`, `CloseAlertResource{closedBy*, resolutionNotes*}`, `verify-email` y no tiene `forgot-password`. Esto coincide con `deploy/render-docker` y no con `main` ni con el PR #16. |

> Esta tabla describe lo que estaba desplegado **al iniciar este análisis**. Desde el 30/11/2026, Render y Vercel ya sirven la versión corregida (ver la nota de actualización al inicio de este documento); se deja esta tabla sin modificar porque documenta la causa raíz original.

## 2. Error original y causa raíz

**Síntoma:** al pulsar *Atender* aparece "No se pudo actualizar la alerta. Inténtalo nuevamente." (`alerts.actionFailed`).

![Error original](../assets/chapter-8/ec-07/02b-before-attend-error.jpg)

**Petición capturada en el navegador** (versiones desplegadas ejecutándose en local):

```
PATCH /api/v1/alerts/2/attend -> 500 | request body: null | content-type: (none)
response: {"detail":"Unexpected error","status":500,"title":"Internal Server Error"}
backend log: org.springframework.web.HttpMediaTypeNotSupportedException: Content-Type is not supported
```

**Causa raíz:** el commit `43ac3b7` del frontend quitó `attendedBy`, `closedBy` y `triggeredBy` de las peticiones porque esperaba el backend del PR #16, que nunca se fusionó en `deploy/render-docker`. El backend desplegado:

| Petición del frontend desplegado | Resultado en el backend desplegado |
|---|---|
| `PATCH /attend` sin cuerpo | **500** (`consumes=application/json` + `@RequestBody AttendAlertResource`; el handler genérico responde 500) |
| `PATCH /close` `{resolutionNotes}` | **400** (`closedBy` obligatorio) |
| `POST /alerts` sin `triggeredBy` | **400** |
| `PATCH /attend` `{"attendedBy":"someone.else"}` | **200** y se guarda `someone.else`: **el actor se podía falsificar** |

## 3. Corrección

- **Backend** ([PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) → `deploy/render-docker`; se relaciona con [PR #16](https://github.com/NursePulse/Backend-NursePulse/pull/16)): el actor se obtiene del usuario autenticado y se verifica contra IAM; `attend` no lleva cuerpo; el cierre exige un motivo de entre 1 y 255 caracteres (tras recortar espacios); se mantienen los permisos NURSE / DOCTOR / ADMIN. La auditoría se escribe en backend, en la misma transacción, con el ID real de la alerta.
- **Frontend** ([PR #6](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/6) → `main`): `attend` envía `{}`. Se añade un diálogo de confirmación con motivo obligatorio y se elimina la auditoría duplicada desde el cliente. Se añade el filtro *Cerradas* y se muestran el responsable y la fecha en las tarjetas.

## 4. Evidencia funcional (local, versiones corregidas)

| Paso | Captura |
|---|---|
| Atención exitosa (OPEN → ATTENDED, `attendedBy` = usuario autenticado) | ![](../assets/chapter-8/ec-07/03-after-attend-success.jpg) |
| Diálogo de cierre: identificación, mensaje y motivo vacío con *Confirmar* deshabilitado | ![](../assets/chapter-8/ec-07/04a-close-dialog-empty-reason.jpg) |
| Diálogo con motivo válido | ![](../assets/chapter-8/ec-07/04b-close-dialog-with-reason.jpg) |
| Cancelación: 0 peticiones `/close`, la alerta sigue ATTENDED | ![](../assets/chapter-8/ec-07/05-after-cancel-no-change.jpg) |
| Cierre exitoso: estado CLOSED, responsable, fecha y motivo | ![](../assets/chapter-8/ec-07/06-after-close-success-closed-filter.jpg) |
| Auditoría: responsable, fecha, hora y motivo | ![](../assets/chapter-8/ec-07/07-audit-log-ui.jpg) |

Registro de auditoría devuelto por `GET /api/v1/audit-logs/entities/ALERT/1` (extracto):

```json
{ "entityType": "ALERT", "entityId": "1", "eventCount": 2, "events": [
  { "actionType": "ALERT_ACKNOWLEDGED", "performedBy": "nurse.synthetic", "performedAt": "2026-11-30T20:41:00.576157Z",
    "metadata": { "event": "ALERT_ATTENDED", "previousStatus": "OPEN", "newStatus": "ATTENDED", "actorUserId": 2 } },
  { "actionType": "UPDATE", "performedBy": "doctor.synthetic", "performedAt": "2026-11-30T20:41:02.911855Z",
    "metadata": { "event": "ALERT_CLOSED", "previousStatus": "ATTENDED", "newStatus": "CLOSED",
                  "closedBy": "doctor.synthetic", "resolutionNotes": "Ritmo sinusal recuperado tras tratamiento (dato sintetico)",
                  "actorUserId": 3 } } ] }
```

Comprobaciones negativas por API (local): una enfermera que intenta cerrar recibe **403**; un motivo con solo espacios, **400**; una petición sin token, **401**; `{"attendedBy":"someone.else"}` se ignora y se guarda `nurse.synthetic`.

## 5. Pruebas automatizadas ejecutadas

| Suite | Comando | Resultado |
|---|---|---|
| Backend (JDK 26, Maven) | `mvn test` | **140 tests, 0 fallos** (antes: 121 en `2a73581`) |
| Backend | `mvn package` | BUILD SUCCESS |
| Frontend (Node 22) | `npm test` | **74 tests, 0 fallos** |
| Frontend | `npm run build` | OK |

## 6. Casos de prueba

Niveles de evidencia, que se documentan por separado:
- **Auto:** prueba automatizada ejecutada (`mvn test` / `npm test`).
- **Local:** E2E en navegador o API contra las aplicaciones corregidas en local, con datos sintéticos.
- **Producción:** pendiente en todos los casos hasta el merge y el despliegue.
- **Participantes:** no aplica a estos casos funcionales. La validación con usuarios (EC-07) y el TAR (EC-08) siguen pendientes.

Ninguna prueba local se presenta como prueba de producción.

| Caso | Descripción | Pruebas automatizadas | Auto | Local | Producción |
|---|---|---|---|---|---|
| TC-07-01 | Cierre sin motivo o solo con espacios: no se puede confirmar y el estado no cambia | `AlertEndpointsIntegrationTest.invalidReasonsAreRejected`; `alert-list.spec` (Resolve opens… Confirm disabled…); `notification.store.spec` (rejects an empty reason…) | PASS | PASS (captura 04a; *Confirmar* deshabilitado con motivo vacío y con espacios) | Pendiente |
| TC-07-02 | Cancelar el cierre: no se envía `PATCH /close` y la alerta conserva su estado | `alert-list.spec` (Cancel closes the dialog without any request…) | PASS | PASS (captura 05; 0 peticiones `/close`, sigue ATTENDED) | Pendiente |
| TC-07-03 | Confirmar el cierre con motivo válido: CLOSED con quién cerró, fecha, hora y motivo; una sola entrada de auditoría | `doctorClosesAlertWithValidReason`, `adminClosesAlertWithValidReason`, `alertCannotBeClosedTwice`, `dataPersistsAndAuditTrailIsComplete`; `alert-list.spec` (Confirm sends only the trimmed reason…) | PASS | PASS (capturas 04b, 06, 07; `eventCount` 2 = 1 atender + 1 cerrar) | Pendiente |
| TC-08-01 | Usuario autenticado: NURSE atiende, DOCTOR cierra y los actores registrados coinciden con las cuentas autenticadas | `nurseAttendsOpenAlertWithJwtAndNoBody`, `dataPersistsAndAuditTrailIsComplete`; `AlertCommandServiceImplTest` (audit entries) | PASS | PASS (`attendedBy=nurse.synthetic`, `closedBy=doctor.synthetic`, auditoría con los mismos actores) | Pendiente |
| TC-08-02 | Permisos: NURSE cierra → 403; sin autenticación → 401; la alerta no se modifica | `nurseCannotCloseAlerts`, `unauthenticatedRequestsAnswer401`, `tokenForUnknownUserIsRejected`; `alert-list.spec` (a nurse does not see the closure action…) | PASS | PASS (API: 403 y 401; la alerta sigue ATTENDED) | Pendiente |
| TC-08-03 | Falsificación de actor: el backend ignora `attendedBy`/`closedBy`/`triggeredBy` del payload y la auditoría usa la identidad del token | `actorCannotBeForgedThroughThePayload` | PASS | PASS (API: `{"attendedBy":"someone.else"}` → se guarda `nurse.synthetic`) | Pendiente |
| Adicional | Sin auditoría duplicada; datos persistidos al volver a consultar la API | `dataPersistsAndAuditTrailIsComplete`, `alertCannotBeClosedTwice`; `notification.store.spec` (does not register a client-side audit entry…) | PASS | PASS (`GET /alerts/1` y `GET /audit-logs/entities/ALERT/1`) | Pendiente |

**Paquetes de evidencia:** EV-07 (EC-07: TC-07-01 a TC-07-03) y EV-08 (EC-08: TC-08-01 a TC-08-03). Hay que verificar estos IDs contra el tracker `NursePulse_Experiment_Evidence_Tracker_EC07_EC11_review.xlsx` antes de la entrega.

## 7. Pendiente

1. **Actualizado (30/11/2026):** los PR backend #17 y #16 (reconciliados, 140/140 pruebas) y el PR frontend #6 ya se fusionaron **y desplegaron en producción** (Render y Vercel), verificado contra las URLs reales. Falta únicamente confirmar la configuración de Brevo creando una cuenta sintética verificada por correo en producción.
2. Repetir en producción el procedimiento de la sección 4 con cuentas de prueba y guardar las capturas.
3. Las métricas experimentales de EC-07 (tasa de cierre indebido con participantes) y el TAR de EC-08 siguen **pendientes de medición** (sección 8.4).
