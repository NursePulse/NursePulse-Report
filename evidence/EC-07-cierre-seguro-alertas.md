# Evidencia EC-07 · TB-US-07 · TB-US-08: Attend y cierre seguro de alertas clínicas

> Documento de evidencia técnica (30/11/2026). **Todos los datos son sintéticos**: los usuarios `nurse.synthetic` y `doctor.synthetic`, el "Paciente Sintetico" y las alertas se crearon en una base H2 local, no en producción.
> Las capturas se tomaron con las aplicaciones ejecutándose **en local**. La verificación en producción (Vercel + Render) sigue **pendiente** hasta que se fusionen y desplieguen los PR.

## 1. Versiones analizadas

| Componente | Desplegado al iniciar el análisis | Cómo se comprobó |
|---|---|---|
| Frontend (Vercel, `application-web-nurse-pulse.vercel.app`) | `main` @ `43ac3b7` | El bundle publicado (`main-UVWUEWRS.js`) contiene `acknowledge(n){return this.http.patch(`${this.baseUrl}/${n}/attend`,null)}` y las rutas `forgot-password`/`reset-password`, que solo existen en `43ac3b7`. |
| Backend (Render, `backend-nursepulse-qfct.onrender.com`) | `deploy/render-docker` @ `2a73581` | `/v3/api-docs` publica `AttendAlertResource{attendedBy*}`, `CloseAlertResource{closedBy*, resolutionNotes*}`, `verify-email` y no tiene `forgot-password`. Esto coincide con `deploy/render-docker` y no con `main` ni con el PR #16. |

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

- **Backend** (PR https://github.com/NursePulse/Backend-NursePulse/pull/17 → `deploy/render-docker`): el actor se obtiene del usuario autenticado y se verifica contra IAM; `attend` no lleva cuerpo; el cierre exige un motivo de entre 1 y 255 caracteres (tras recortar espacios); se mantienen los permisos NURSE / DOCTOR / ADMIN. La auditoría se escribe en backend, en la misma transacción, con el ID real de la alerta.
- **Frontend** (PR https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/6 → `main`): `attend` envía `{}`. Se añade un diálogo de confirmación con motivo obligatorio y se elimina la auditoría duplicada desde el cliente. Se añade el filtro *Cerradas* y se muestran el responsable y la fecha en las tarjetas.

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

"PASS (auto)" significa que el caso se ejecutó como prueba automatizada y pasó. "PASS (local E2E)" significa que se ejecutó en el navegador contra las aplicaciones corregidas en local. Ningún caso se ha verificado aún en producción.

| Caso | Descripción | Prueba(s) | Resultado | Producción |
|---|---|---|---|---|
| TC-07-01 | Atender una alerta OPEN: pasa a ATTENDED con actor y hora del servidor | `AlertEndpointsIntegrationTest.nurseAttendsOpenAlertWithJwtAndNoBody`, `alert-list.spec` (Attend…) | PASS (auto) · PASS (local E2E) | Pendiente |
| TC-07-02 | Cierre con confirmación y motivo válido (DOCTOR/ADMIN): CLOSED con `closedBy`, `closedAt` y motivo | `doctorClosesAlertWithValidReason`, `adminClosesAlertWithValidReason`, `alert-list.spec` (Confirm…) | PASS (auto) · PASS (local E2E) | Pendiente |
| TC-07-03 | Sin motivo, cancelación o sin permiso: no se cierra | `invalidReasonsAreRejected`, `nurseCannotCloseAlerts`, `alertCannotBeClosedTwice`, `alert-list.spec` (Cancel…, nurse…) | PASS (auto) · PASS (local E2E) | Pendiente |
| TC-08-01 | La auditoría registra el ID real, el responsable, la fecha y hora, la acción y el motivo, sin duplicados | `dataPersistsAndAuditTrailIsComplete`, `AlertCommandServiceImplTest.closeWritesOneAuditEntry…` | PASS (auto) · PASS (local E2E) | Pendiente |
| TC-08-02 | No se puede falsificar el actor mediante el payload | `actorCannotBeForgedThroughThePayload`, `tokenForUnknownUserIsRejected` | PASS (auto) · PASS (API local) | Pendiente |

## 7. Pendiente

1. Fusionar el PR backend #17 en `deploy/render-docker` y el PR frontend #6 en `main`, y esperar el despliegue de Render y Vercel.
2. Repetir en producción el procedimiento de la sección 4 con cuentas de prueba y guardar las capturas.
3. Las métricas experimentales de EC-07 (tasa de cierre indebido con participantes) y el TAR de EC-08 siguen **pendientes de medición** (sección 8.4).
