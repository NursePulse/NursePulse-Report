# Demostración metodológica del pipeline estadístico — datos simulados

> ## ⚠️ ESTE DOCUMENTO NO CONTIENE RESULTADOS REALES DE NURSEPULSE
>
> Todo lo que sigue en las secciones 1 a 4 se generó con `source = simulation`: una
> herramienta de analítica de experimentos rellenó los números porque
> `NursePulse_Experiment_Evidence_Tracker_working.xlsx` (donde van los datos reales de
> participantes) todavía **no tiene ninguna sesión real importada**. Los p-valores,
> intervalos de confianza, tamaños de efecto y veredictos de "Cumple H1" que aparecen
> abajo **no corresponden a ningún participante real de NursePulse** — son el resultado
> de correr el mismo pipeline estadístico sobre datos de contraste inventados, para
> verificar que la herramienta calcula e interpreta correctamente antes de usarla con
> datos reales.
>
> Se incorpora aquí, en su propio documento y separado de la sección 8.4 (que sí
> contiene hallazgos reales de las entrevistas de validación), únicamente como
> evidencia de que el pipeline de análisis existe y funciona — **no como validación de
> ninguna hipótesis H-01 a H-08**. Ninguna hipótesis debe darse por confirmada o
> refutada en base a este documento.

## 1. Veredicto automatizado por hipótesis (H-01 a H-08) — SIMULADO

| Hipótesis | Métrica | Cards | Veredicto de contraste (simulado) | Acción si los datos fueran reales |
|---|---|---|---|---|
| **H-01** · Traspaso de turno mediante SBAR | M-01 | EC-01, EC-02 | Cumple H-01 (validada estadísticamente) | Incorporar resultados, IC y tamaño del efecto en 8.4 |
| **H-02** · Registro de signos vitales | M-02 | EC-03, EC-04 | No cumple H-02 — H0 válida / admisible | Documentar la no confirmación de H1 y re-priorizar el backlog |
| **H-03** · Consulta de evolución clínica | M-03 | EC-05, EC-09 | Cumple H-03 (validada estadísticamente) | Incorporar resultados, IC y tamaño del efecto en 8.4 |
| **H-04** · Trazabilidad clínica | M-04 | EC-08 | Pendiente de medición | Ejecutar el protocolo de EC-08 y cargar registros crudos |
| **H-05** · Alertas y eventos relevantes | M-05 | EC-06, EC-07, EC-09 | Cumple H-05 (validada estadísticamente) | Incorporar resultados, IC y tamaño del efecto en 8.4 |
| **H-06** · Aplicación móvil | M-06 | EC-04 | No cumple H-06 — H0 válida / admisible | Documentar la no confirmación de H1 y re-priorizar el backlog |
| **H-07** · Landing Page | M-07 | EC-11 | Pendiente de medición | Ejecutar el protocolo de EC-11 y cargar registros crudos |
| **H-08** · Adopción institucional | M-08 | EC-12 | Pendiente de medición | Ejecutar 5–8 entrevistas institucionales con rúbrica SDR |

## 2. Tabla estadística comparativa As-Is vs. To-Be (EC-01 a EC-12) — SIMULADO

| EC | Hip. | n (obs., simulado) | As-Is μ (DE) | To-Be μ (DE) | Dif. | IC 95 % | Prueba | p-valor | Veredicto (simulado) |
|---|---|---:|---:|---:|---:|---|---|---:|---|
| EC-01 | H-01 | 0/15 (0) | — | — | — | N/A | No aplica | N/A | Pendiente de datos experimentales |
| EC-02 | H-01 | 15/15 (30) | 30.8 (6.5) | 13.3 (5.7) | 17.5 pp | [14.0, 21.0] | t pareada + Wilcoxon | <0.0001 | Cumple H1 con base estadística |
| EC-03 | H-02 | 17/17 (85) | — | 92.9 (9.9) | 92.9 % | [87.9, 98.0] | t de una muestra vs. 90 % | 0.1181 | No cumple H1 — H0 aceptada |
| EC-04 | H-06 | 15/15 (30) | 52.0 (4.4) | 35.8 (2.2) | 31.2 % | [13.4, 19.0] | t pareada + no inferioridad | <0.0001 | No cumple H1 — H0 aceptada |
| EC-05 | H-03 | 15/15 (30) | 48.8 (7.0) | 22.0 (2.9) | 54.9 % | [22.6, 31.0] | t de Student pareada | <0.0001 | Cumple H1 con base estadística |
| EC-06 | H-05 | 15/15 (90) | 23.0 (1.4) | 12.5 (0.0) | 45.7 % | [9.7, 11.3] | t pareada (PART) | <0.0001 | Cumple H1 con base estadística |
| EC-07 | H-05 | 0/— (0) | — | — | — | N/A | Evaluación técnica determinística | N/A | Verificación técnica parcial (prod. pendiente) |
| EC-08 | H-04 | 0/10 (0) | — | — | — | N/A | No aplica | N/A | Pendiente de datos experimentales |
| EC-09 | H-03 | 0/15 (0) | — | — | — | N/A | No aplica | N/A | Pendiente de datos experimentales |
| EC-10 | H-01..H-07 | 0/— (0) | — | 94.7 | — | N/A | Auditoría técnica del Tracking Plan | N/A | Instrumentación parcial |
| EC-11 | H-07 | 0/37 (0) | — | — | — | N/A | No aplica | N/A | Pendiente de datos experimentales |
| EC-12 | H-08 | 0/8 (0) | — | — | — | N/A | No aplica | N/A | Pendiente de entrevistas institucionales |

## 3. Evidencia gráfica (datos simulados)

> Las seis figuras siguientes grafican exactamente los números simulados de la sección 2 — no son mediciones de NursePulse.

**Figura 1 — Comparación As-Is vs. To-Be por Experiment Card**
![Figura 1 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-01-asis-vs-tobe.png)

**Figura 2 — Evaluación descriptiva frente a umbrales esperados**
![Figura 2 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-02-umbrales-esperados.png)

**Figura 3 — Muestra real vs. muestra planificada**
![Figura 3 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-03-muestra-planificada.png)

**Figura 4 — Cobertura de implementación funcional y pruebas técnicas**
![Figura 4 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-04-implementacion-tecnica.png)

**Figura 5 — Comparativa pareada por participante**
![Figura 5 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-05-comparativas-pareadas.png)

**Figura 6 — Análisis de no inferioridad móvil vs. web (EC-04)**
![Figura 6 (simulada)](../assets/chapter-8/methodology-demo-simulated/fig-06-no-inferioridad-ec04.png)

## 4. Lo único real de este reporte: trazabilidad de implementación

La misma herramienta también comparó su lectura automática de los repositorios contra el estado real al 30/11/2026. Esta parte **sí es verificable** (independiente de la simulación estadística de arriba), y coincide con lo documentado en [`EC-03-EC-04-EC-05-EC-06-tb2-release.md`](EC-03-EC-04-EC-05-EC-06-tb2-release.md) y en el resto de este capítulo:

| Caso | EC / Historia | Descripción | CI | Local | Prod |
|---|---|---|---|---|---|
| TC-07-01 a TC-07-03 | EC-07 (TB-US-07) | Confirmación de cierre, cancelación y motivo obligatorio | PASS | PASS | PENDING |
| TC-08-01 a TC-08-03 | EC-08 (TB-US-08) | Autenticación, RBAC y antifalsificación de actor | PASS | PASS | PENDING |
| TC-03-01 | EC-03 (TB-US-03) | Observaciones clínicas opcionales, límite de 1000 caracteres | PASS | PASS | PENDING |
| TC-04-01 | EC-04 (TB-US-04) | Indicador de progreso y bloqueo de 15 s ante timeout | PASS | PENDING | PENDING |
| TC-05-01 | EC-05 (TB-US-05) | Carga de eventos clínicos y gráfico de tendencias sin datos ficticios | PASS | PASS | PENDING |
| TC-06-01 | EC-06 (TB-US-06) | Filtros por severidad/estado y ordenamiento | PASS | PASS | PENDING |
| TC-10-01 | EC-10 (TB-US-10) | Tracking Plan 8.2.8: 11 eventos web + 7 móvil, 0 violaciones PII | PASS | PASS | PENDING |

**Pendiente real, no simulado:** `landing_cta_clicked` todavía no tenía implementación al momento en que se generó este reporte (30/11/2026) — se agregó el mismo día, después, en `LandingPageNursePulse` (ver sección correspondiente del capítulo). El resto de columnas "Prod" siguen en `PENDING` porque la prueba funcional en producción con cuentas sintéticas no se ha ejecutado todavía.

## 5. Qué falta para que esto deje de ser una simulación

1. Ejecutar el protocolo real de validación (ver [`validation-protocol-ec01-ec02-ec07-ec08.md`](validation-protocol-ec01-ec02-ec07-ec08.md), extendido a EC-03/04/05/06) con participantes reales.
2. Cargar las observaciones crudas en `NursePulse_Experiment_Evidence_Tracker_working.xlsx`, pestaña "Participant Data".
3. Volver a correr la herramienta de analítica: recalculará las 12 Experiment Cards a partir de datos reales, sin inventar registros.
4. Solo entonces los veredictos de H-01 a H-08 pueden citarse en la sección 8.4 como resultados — nunca antes de ese paso.
