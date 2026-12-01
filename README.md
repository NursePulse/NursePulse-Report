# Capítulo VIII: Experiment-Driven Development

## 8.1. Experiment Planning

### 8.1.1. As-Is Summary.

Antes de introducir NursePulse, la comunicación y el registro de información clínica en los servicios de cardiología dependen principalmente de medios no estructurados y en parte físicos. El personal de enfermería transmite los cambios de turno de forma verbal o mediante mensajes libres, sin un formato que obligue a cubrir todos los puntos relevantes del estado del paciente. Los signos vitales y los eventos clínicos se anotan en registros complementarios (papel o planillas) que luego deben transcribirse o consultarse por separado, y la evolución de un paciente solo puede reconstruirse revisando varias fuentes de información dispersas. Tampoco existe un mecanismo uniforme para identificar quién registró una acción ni cuándo ocurrió, ni para priorizar visualmente los eventos que requieren atención inmediata.

**Problemas identificados:**

- **Comunicación no estructurada:** los traspasos de turno no siguen un formato fijo, lo que puede provocar la omisión de información relevante sobre el estado del paciente.
- **Fragmentación de la información:** los signos vitales, los eventos clínicos y las indicaciones se registran en fuentes separadas, lo que aumenta el tiempo necesario para consultar la evolución de un paciente.
- **Trazabilidad limitada:** no siempre es posible identificar con certeza quién realizó un registro ni en qué momento, lo que reduce la confianza en la información disponible.
- **Dependencia de registros físicos:** buena parte de la información queda en papel o en formatos no digitales, lo que dificulta su consulta posterior y su consolidación.
- **Falta de priorización visual de eventos:** los eventos y alertas relevantes no siempre destacan sobre el resto de la información, lo que puede retrasar su reconocimiento.
- **Acceso limitado cerca del paciente:** el registro y la consulta de información suelen depender de estaciones de trabajo fijas, lo que dificulta su uso inmediato junto a la cama del paciente.

**Objetivos de mejora:**

- **Estructurar la comunicación de traspasos:** introducir un formulario digital basado en SBAR que guíe al personal de enfermería a cubrir situación, antecedentes, evaluación y recomendación en cada cambio de turno.
- **Consolidar la información clínica:** ofrecer una vista resumida de evolución clínica que reúna signos vitales, eventos y antecedentes recientes del paciente en un mismo lugar.
- **Fortalecer la trazabilidad:** registrar automáticamente el responsable, la fecha y la hora de cada acción clínica relevante.
- **Reducir la dependencia del papel:** digitalizar el registro de signos vitales y eventos clínicos para que puedan consultarse sin recurrir a formatos físicos complementarios.
- **Priorizar visualmente los eventos relevantes:** presentar alertas y eventos clínicos con una jerarquía visual que facilite reconocer lo que requiere atención inmediata.
- **Permitir el registro cercano al paciente:** ofrecer una aplicación móvil nativa para tareas de registro y consulta que no dependan de una estación de trabajo fija.

### 8.1.2. Raw Material: Assumptions, Knowledge Gaps, Ideas, Claims.

**Ideas**

- Ofrecer un formulario digital estructurado con SBAR para los traspasos de turno.
- Incorporar un módulo de registro de signos vitales con validación del rango de cada campo.
- Consolidar una vista de evolución clínica que reúna signos vitales, eventos y alertas recientes del paciente.
- Registrar automáticamente el responsable, la fecha y la hora de cada acción clínica relevante mediante un módulo de auditoría.
- Presentar las alertas y los eventos clínicos con una jerarquía visual según severidad y estado.
- Desarrollar una aplicación móvil nativa para registrar y consultar información cerca del paciente.
- Construir una Landing Page que comunique la propuesta de valor de NursePulse a visitantes y representantes institucionales.

**Claims**

- El personal de enfermería cardiovascular necesita comunicar los cambios de turno sin omitir información relevante sobre el paciente.
- Los médicos especialistas cardiovasculares necesitan consultar la evolución reciente del paciente sin revisar múltiples fuentes dispersas.
- Los profesionales clínicos necesitan saber quién registró una acción, cuándo y sobre qué paciente, para confiar en la información disponible.
- Los usuarios clínicos necesitan reconocer con rapidez qué eventos o alertas requieren atención prioritaria.
- El personal de enfermería necesita registrar y consultar información clínica sin depender de una estación de trabajo fija.
- Los visitantes y representantes institucionales necesitan comprender qué problema resuelve NursePulse antes de solicitar más información.
- Las instituciones de salud necesitan diferenciar a NursePulse de su sistema hospitalario (HIS/EHR) para no interpretarlo como un reemplazo.
- Los profesionales clínicos estarán dispuestos a adoptar NursePulse si aporta valor sin aumentar su carga operativa.

**Assumptions**

Estos supuestos retoman, con el mismo identificador, los definidos en la sección 1.2.2.2.

- Un traspaso mediante SBAR reduce omisiones frente a una comunicación no estructurada (A-01).
- El registro digital de signos vitales reduce la dependencia de medios complementarios como el papel (A-02).
- Una vista resumida de evolución permite a los médicos encontrar información reciente con mayor rapidez (A-03).
- La trazabilidad mediante responsable, fecha y hora aporta valor a los usuarios clínicos (A-04).
- Las instituciones de salud reconocen valor en una solución complementaria especializada en comunicación y trazabilidad cardiovascular (A-05).
- Una aplicación móvil facilita determinados registros realizados cerca del paciente (A-06).
- Una Landing Page clara comunica adecuadamente la propuesta de valor del producto (A-07).

**Knowledge Gaps**

- Se desconoce cuántos elementos del traspaso SBAR el personal de enfermería considera realmente indispensables frente a los que completaría solo por obligación del formulario.
- No se ha determinado si los profesionales clínicos valorarían recibir notificaciones push ante eventos críticos, además de verlos en la lista de alertas.
- Falta información sobre con qué frecuencia los médicos especialistas consultan la evolución de un paciente durante un mismo turno, lo que afecta cuánto debe optimizarse ese flujo.
- No se ha definido con qué frecuencia las instituciones de salud auditarían la trazabilidad de los registros, ni qué nivel de detalle esperan encontrar en ese historial.
- Se desconoce qué proporción de las tareas de registro y consulta ocurre efectivamente cerca del paciente frente a en una estación de trabajo, lo que afecta el valor real de la aplicación móvil.
- No se ha determinado qué tan dispuestos están los médicos especialistas a adoptar un formulario adicional de registro, aun cuando reduzca el tiempo de búsqueda de información.
- Se desconoce qué objeciones concretas plantearían las instituciones de salud sobre seguridad, interoperabilidad o costo antes de evaluar la adopción de NursePulse.

### 8.1.3. Experiment-Ready Questions.

A continuación, se presentan las preguntas generadas a partir de las Ideas, Claims, Assumptions y Knowledge Gaps identificados en la sección de Raw Material. Las preguntas impulsadas por creencias retoman directamente la pregunta y la creencia de cada una de las hipótesis Lean UX H-01 a H-08 de la sección 1.2.2.3, de modo que el diseño experimental de la sección 8.2 responda exactamente a estas preguntas. Las preguntas exploratorias, en cambio, se generaron aplicando la técnica de las 5W2H sobre los Knowledge Gaps, ya que todavía no cuentan con una hipótesis formulada.

#### Preguntas impulsadas por creencias (Belief-led)

**Creencia 1**

<table>
    <tr>
        <th>Creencia</th>
        <td>La comunicación no estructurada durante un cambio de turno puede provocar omisiones, y un formulario basado en SBAR ayuda a estructurar la entrega de información.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿El personal de enfermería cardiovascular comunicará información más completa durante un cambio de turno si usa un formulario digital estructurado con SBAR que si usa un mensaje no estructurado?</td>
    </tr>
</table>

**Creencia 2**

<table>
    <tr>
        <th>Creencia</th>
        <td>El registro digital de signos vitales puede facilitar la toma de mediciones y reducir la dependencia de registros complementarios.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿El personal de enfermería completará correctamente el registro de signos vitales en NursePulse, sin omitir campos esenciales, en escenarios simulados de atención?</td>
    </tr>
</table>

**Creencia 3**

<table>
    <tr>
        <th>Creencia</th>
        <td>La fragmentación de la información aumenta el tiempo necesario para completar tareas de consulta, y una vista resumida facilita encontrar lo relevante.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Los médicos especialistas cardiovasculares localizarán más rápido la información reciente de un paciente con una vista resumida de evolución que con datos distribuidos en secciones separadas?</td>
    </tr>
</table>

**Creencia 4**

<table>
    <tr>
        <th>Creencia</th>
        <td>Los usuarios necesitan saber quién realizó determinados registros y cuándo ocurrieron, y mostrar responsable, fecha y hora genera confianza en los datos.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Los profesionales clínicos podrán identificar quién realizó una acción, cuándo y sobre qué registro al revisar el historial y la auditoría de NursePulse?</td>
    </tr>
</table>

**Creencia 5**

<table>
    <tr>
        <th>Creencia</th>
        <td>La presentación visual de las alertas ayuda a reconocer la información que requiere atención.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Los usuarios clínicos reconocerán más rápido la alerta que requiere atención prioritaria si la lista de alertas tiene jerarquía visual (severidad, estado y filtros) que si se presenta sin priorización?</td>
    </tr>
</table>

**Creencia 6**

<table>
    <tr>
        <th>Creencia</th>
        <td>Una aplicación móvil puede resultar útil para actividades realizadas cerca del paciente.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿El personal de enfermería realizará tareas de registro y consulta cerca del paciente con la aplicación móvil al menos igual de bien, y más rápido, que con la aplicación web en una estación de trabajo?</td>
    </tr>
</table>

**Creencia 7**

<table>
    <tr>
        <th>Creencia</th>
        <td>Una Landing Page con propuesta de valor clara, funcionalidades principales y llamados a la acción permite que el visitante comprenda el producto.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Los visitantes comprenderán qué problema resuelve NursePulse y encontrarán por su cuenta cómo solicitar información después de explorar la Landing Page?</td>
    </tr>
</table>

**Creencia 8**

<table>
    <tr>
        <th>Creencia</th>
        <td>Presentar NursePulse como una herramienta digital complementaria enfocada en comunicación, trazabilidad y seguimiento cardiovascular facilita su comprensión y su evaluación.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Los representantes de instituciones de salud entenderán que NursePulse es una herramienta complementaria, y no un reemplazo de su sistema hospitalario, y mostrarán interés en evaluarla?</td>
    </tr>
</table>

#### Preguntas exploratorias (Exploratory)

Para estas preguntas se utilizaron los Knowledge Gaps identificados en la sección de Raw Material, aplicando la técnica de las 5W2H para obtener información relevante para el diseño del experimento.

**Knowledge Gap 1**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>Se desconoce cuántos elementos del traspaso SBAR el personal de enfermería considera realmente indispensables frente a los que completaría solo por obligación del formulario.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Qué elementos del traspaso SBAR considera el personal de enfermería realmente indispensables, quién los usa en el turno siguiente, en qué situaciones los omitiría si tuviera prisa y por qué los priorizaría sobre el resto del formulario?</td>
    </tr>
</table>

**Knowledge Gap 2**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>No se ha determinado si los profesionales clínicos valorarían recibir notificaciones push ante eventos críticos, además de verlos en la lista de alertas.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Qué interés tienen los profesionales clínicos en recibir notificaciones push ante eventos críticos, en qué momentos de su turno las considerarían útiles, con qué frecuencia esperarían recibirlas y por qué canal preferirían que llegaran?</td>
    </tr>
</table>

**Knowledge Gap 3**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>Falta información sobre con qué frecuencia los médicos especialistas consultan la evolución de un paciente durante un mismo turno.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Con qué frecuencia consultan los médicos especialistas la evolución de un paciente durante un mismo turno, en qué momentos lo hacen, qué información revisan primero y cuánto tiempo dedican actualmente a esa consulta?</td>
    </tr>
</table>

**Knowledge Gap 4**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>No se ha definido con qué frecuencia las instituciones de salud auditarían la trazabilidad de los registros, ni qué nivel de detalle esperan encontrar en ese historial.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Con qué frecuencia auditarían las instituciones de salud la trazabilidad de los registros clínicos, quién realizaría esa revisión, qué nivel de detalle esperarían encontrar y en qué situaciones recurrirían a ese historial?</td>
    </tr>
</table>

**Knowledge Gap 5**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>Se desconoce qué proporción de las tareas de registro y consulta ocurre efectivamente cerca del paciente frente a en una estación de trabajo.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Qué proporción de las tareas de registro y consulta realiza el personal de enfermería cerca del paciente en lugar de en una estación de trabajo, en qué momentos del turno ocurre esto y qué las motiva a hacerlo en un lugar u otro?</td>
    </tr>
</table>

**Knowledge Gap 6**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>No se ha determinado qué tan dispuestos están los médicos especialistas a adoptar un formulario adicional de registro, aun cuando reduzca el tiempo de búsqueda de información.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Qué tan dispuestos están los médicos especialistas a incorporar un paso adicional de registro en su rutina, qué beneficio mínimo esperarían a cambio y qué objeciones plantearían frente a ese cambio de hábito?</td>
    </tr>
</table>

**Knowledge Gap 7**

<table>
    <tr>
        <th>Knowledge Gap</th>
        <td>Se desconoce qué objeciones concretas plantearían las instituciones de salud sobre seguridad, interoperabilidad o costo antes de evaluar la adopción de NursePulse.</td>
    </tr>
    <tr>
        <th>Pregunta</th>
        <td>¿Qué objeciones concretas sobre seguridad, interoperabilidad o costo plantearían las instituciones de salud antes de evaluar NursePulse, quién dentro de la institución las plantearía y qué información necesitarían para resolverlas?</td>
    </tr>
</table>

### 8.1.4. Question Backlog.

A continuación, se muestra el backlog priorizado de las preguntas generadas en la sección anterior. Las preguntas se priorizan según su confianza, riesgo, impacto e interés, de modo que las más críticas para la propuesta de valor de NursePulse se evalúen primero. El Deep Backlog agrupa las preguntas de prioridad 1 a 6, y el Broad Backlog las de prioridad 7 a 15.

<table>
<tr>
    <th>Prioridad</th>
    <th>Pregunta</th>
    <th>Motivación</th>
    <th>Confianza</th>
    <th>Riesgo</th>
    <th>Impacto</th>
    <th>Interés</th>
    <th>Puntaje total</th>
</tr>

<tr>
    <td>1</td>
    <td>¿El personal de enfermería cardiovascular comunicará información más completa durante un cambio de turno si usa un formulario digital estructurado con SBAR que si usa un mensaje no estructurado? (H-01)</td>
    <td>Valida el diferenciador principal del producto y está directamente ligada a BG-02.</td>
    <td>6</td>
    <td>10</td>
    <td>10</td>
    <td>8</td>
    <td>34</td>
</tr>

<tr>
    <td>2</td>
    <td>¿Qué elementos del traspaso SBAR considera el personal de enfermería realmente indispensables, quién los usa en el turno siguiente, en qué situaciones los omitiría si tuviera prisa y por qué los priorizaría sobre el resto del formulario?</td>
    <td>Permite calibrar el formulario SBAR antes de medir su efectividad frente al mensaje libre.</td>
    <td>5</td>
    <td>9</td>
    <td>9</td>
    <td>9</td>
    <td>32</td>
</tr>

<tr>
    <td>3</td>
    <td>¿Los profesionales clínicos podrán identificar quién realizó una acción, cuándo y sobre qué registro al revisar el historial y la auditoría de NursePulse? (H-04)</td>
    <td>Sostiene la propuesta de trazabilidad, ligada a BG-05.</td>
    <td>6</td>
    <td>9</td>
    <td>8</td>
    <td>8</td>
    <td>31</td>
</tr>

<tr>
    <td>4</td>
    <td>¿Los médicos especialistas cardiovasculares localizarán más rápido la información reciente de un paciente con una vista resumida de evolución que con datos distribuidos en secciones separadas? (H-03)</td>
    <td>Valida la reducción de 30 % en el tiempo de búsqueda clínica definida en BG-03.</td>
    <td>6</td>
    <td>8</td>
    <td>8</td>
    <td>8</td>
    <td>30</td>
</tr>

<tr>
    <td>5</td>
    <td>¿El personal de enfermería completará correctamente el registro de signos vitales en NursePulse, sin omitir campos esenciales, en escenarios simulados de atención? (H-02)</td>
    <td>Confirma la viabilidad del reemplazo del registro físico de signos vitales, ligado a BG-03 y BG-04.</td>
    <td>6</td>
    <td>8</td>
    <td>8</td>
    <td>7</td>
    <td>29</td>
</tr>

<tr>
    <td>6</td>
    <td>¿Con qué frecuencia consultan los médicos especialistas la evolución de un paciente durante un mismo turno, en qué momentos lo hacen, qué información revisan primero y cuánto tiempo dedican actualmente a esa consulta?</td>
    <td>Define la línea base necesaria para medir la reducción de tiempo prometida en H-03.</td>
    <td>5</td>
    <td>8</td>
    <td>8</td>
    <td>7</td>
    <td>28</td>
</tr>

<tr>
    <td>7</td>
    <td>¿Los usuarios clínicos reconocerán más rápido la alerta que requiere atención prioritaria si la lista de alertas tiene jerarquía visual que si se presenta sin priorización? (H-05)</td>
    <td>Valida que la jerarquía visual de alertas aporte valor real en una situación de deterioro clínico.</td>
    <td>6</td>
    <td>7</td>
    <td>7</td>
    <td>7</td>
    <td>27</td>
</tr>

<tr>
    <td>8</td>
    <td>¿Los representantes de instituciones de salud entenderán que NursePulse es una herramienta complementaria, y no un reemplazo de su sistema hospitalario, y mostrarán interés en evaluarla? (H-08)</td>
    <td>Determina si existe adopción institucional viable, condición necesaria para cumplir BG-02.</td>
    <td>5</td>
    <td>7</td>
    <td>7</td>
    <td>7</td>
    <td>26</td>
</tr>

<tr>
    <td>9</td>
    <td>¿Con qué frecuencia auditarían las instituciones de salud la trazabilidad de los registros clínicos, quién realizaría esa revisión, qué nivel de detalle esperarían encontrar y en qué situaciones recurrirían a ese historial?</td>
    <td>Aporta contexto institucional para dimensionar correctamente el módulo de auditoría.</td>
    <td>5</td>
    <td>7</td>
    <td>7</td>
    <td>6</td>
    <td>25</td>
</tr>

<tr>
    <td>10</td>
    <td>¿El personal de enfermería realizará tareas de registro y consulta cerca del paciente con la aplicación móvil al menos igual de bien, y más rápido, que con la aplicación web en una estación de trabajo? (H-06)</td>
    <td>Justifica la inversión en una aplicación móvil nativa frente a mantener solo la versión web.</td>
    <td>6</td>
    <td>6</td>
    <td>6</td>
    <td>6</td>
    <td>24</td>
</tr>

<tr>
    <td>11</td>
    <td>¿Qué proporción de las tareas de registro y consulta realiza el personal de enfermería cerca del paciente en lugar de en una estación de trabajo, en qué momentos del turno ocurre esto y qué las motiva a hacerlo en un lugar u otro?</td>
    <td>Permite entender si el escenario de uso que justifica la app móvil ocurre con la frecuencia esperada.</td>
    <td>5</td>
    <td>6</td>
    <td>6</td>
    <td>6</td>
    <td>23</td>
</tr>

<tr>
    <td>12</td>
    <td>¿Qué tan dispuestos están los médicos especialistas a incorporar un paso adicional de registro en su rutina, qué beneficio mínimo esperarían a cambio y qué objeciones plantearían frente a ese cambio de hábito?</td>
    <td>Identifica posibles barreras de adopción entre el personal médico, no solo de enfermería.</td>
    <td>5</td>
    <td>6</td>
    <td>6</td>
    <td>5</td>
    <td>22</td>
</tr>

<tr>
    <td>13</td>
    <td>¿Los visitantes comprenderán qué problema resuelve NursePulse y encontrarán por su cuenta cómo solicitar información después de explorar la Landing Page? (H-07)</td>
    <td>Valida el primer punto de contacto con visitantes e instituciones, ligado a BG-01.</td>
    <td>6</td>
    <td>5</td>
    <td>5</td>
    <td>5</td>
    <td>21</td>
</tr>

<tr>
    <td>14</td>
    <td>¿Qué interés tienen los profesionales clínicos en recibir notificaciones push ante eventos críticos, en qué momentos de su turno las considerarían útiles, con qué frecuencia esperarían recibirlas y por qué canal preferirían que llegaran?</td>
    <td>Explora una mejora futura sobre el sistema de alertas, no crítica para la primera validación.</td>
    <td>5</td>
    <td>5</td>
    <td>5</td>
    <td>4</td>
    <td>19</td>
</tr>

<tr>
    <td>15</td>
    <td>¿Qué objeciones concretas sobre seguridad, interoperabilidad o costo plantearían las instituciones de salud antes de evaluar NursePulse, quién dentro de la institución las plantearía y qué información necesitarían para resolverlas?</td>
    <td>Es relevante para una futura negociación comercial, pero depende de validar primero el interés institucional (H-08).</td>
    <td>4</td>
    <td>5</td>
    <td>4</td>
    <td>4</td>
    <td>17</td>
</tr>
</table>

### 8.1.5. Experiments Cards.

En esta sección se presentan las tarjetas de experimentación de NursePulse, derivadas del *Question Backlog* de la sección 8.1.4 y relacionadas con las hipótesis H-01 a H-08 definidas en la sección 8.2. Cada tarjeta establece la pregunta de investigación, su fundamento, el procedimiento de evaluación, las condiciones de comparación y los datos necesarios para interpretar los resultados. Las tarjetas se vinculan con las historias de usuario To-Be de las secciones 8.3.1 y 8.3.2 para mantener la trazabilidad entre investigación, desarrollo y evaluación.

Se incluyen doce tarjetas vinculadas con las historias `TB-US-01` a `TB-US-12`, además de una tarjeta exploratoria sobre los elementos indispensables del traspaso SBAR. Las mediciones asociadas a H-01 a H-08 conservan los criterios especificados en 8.2; las métricas adicionales se presentan como indicadores operativos que deben evaluarse antes de formular conclusiones. La implementación de una funcionalidad no demuestra, por sí sola, el cumplimiento de la hipótesis experimental.

#### Enfoque experimental y criterios de evidencia

Una *Experiment Card* define **qué preguntar, por qué importa, cómo probarlo y qué datos usar para decidir**. Una *To-Be User Story* define **qué función se debe construir**. Un test de software prueba **que el comportamiento funciona**; un experimento con participantes y datos comparables evalúa **si produce la mejora esperada**. Una captura de pantalla no reemplaza la medición ni un criterio de éxito.

**Estados de implementación y validación:**

- **Implementado/documentado:** código y evidencia funcional consignados en 8.3.3; no implica resultado experimental.
- **En PR:** código en revisión, sin asumir que está integrado/desplegado.
- **Pendiente:** la historia To-Be no cuenta con implementación demostrada en 8.3.3.
- **Sin resultados:** no se encontraron registros A/B con datos individuales suficientes para calcular las métricas y concluir las hipótesis.

Todas las sesiones con usuarios utilizarán **casos y pacientes sintéticos**, consentimiento cuando se trate de entrevistas o grabaciones, y participantes anónimos. El rol y el contexto deberán delimitarse antes de recoger datos. Se alternará el orden A/B para limitar el aprendizaje; para hipótesis de tiempo es preferible que cada participante realice ambas condiciones con casos equivalentes. No se presentarán registros simulados como datos empíricos.

#### Matriz de trazabilidad entre Experiment Cards, hipótesis e historias To-Be

| Experiment Card | Question Backlog (prioridad) | Hipótesis del apartado 8.2 | To-Be User Story | Medida verificable | Origen |
|---|---:|---|---|---|---|
| EC-01 Autocompletado SBAR | 1 y 2 | H-01 (medida secundaria) | TB-US-01 | Tiempo y discrepancias de antecedentes | Subexperimento To-Be |
| EC-02 Completitud SBAR | 1 | H-01 | TB-US-02 | M-01, omisiones (pp) | Tarjeta original H-01 |
| EC-03 Signos vitales y observaciones | 5 | H-02 | TB-US-03 | M-02, correctos y omisiones | Tarjeta original H-02 ampliada |
| EC-04 Registro móvil y feedback | 10 | H-06; H-02 | TB-US-04 | M-06, finalización/tiempo/errores | Tarjeta original H-06 ampliada |
| EC-05 Evolución integrada | 4 y 6 | H-03 | TB-US-05 | M-03, tiempo y exactitud | Tarjeta original H-03 |
| EC-06 Alertas priorizadas | 7 | H-05 | TB-US-06 | M-05, tiempo y acierto | Tarjeta original H-05 |
| EC-07 Cierre de alertas críticas | 7 | H-05 (vínculo, no validación directa) | TB-US-07 | Cierres indebidos y auditoría | Subexperimento To-Be |
| EC-08 Trazabilidad confiable | 3 y 9 | H-04 | TB-US-08 | M-04, respuestas correctas; seguridad | Tarjeta original H-04 ampliada |
| EC-09 Dashboard de pendientes | 4 y 7 | H-03; H-05 | TB-US-09 | Tiempo de consulta y exactitud | Subexperimento To-Be |
| EC-10 Instrumentación | Transversal | H-01 a H-07 (habilitadora) | TB-US-10 | Eventos esperados vs observados | Evaluación técnica To-Be |
| EC-11 Landing Page | 13 | H-07 | TB-US-11 | M-07, comprensión y CTA | Tarjeta original H-07 |
| EC-12 Alcance institucional | 8 y 15 | H-08 | TB-US-12 | M-08, comprensión e interés | Tarjeta original H-08 |
| EC-EX-01 Entrevista SBAR | 2 | Exploratoria, sin H cuantitativa | Apoya TB-US-01 y TB-US-02 | Frecuencia de menciones/categorías | Tarjeta exploratoria original |


**Criterio de interpretación:** los valores porcentuales tomados del capítulo VIII son **objetivos previos a la prueba, no resultados obtenidos**. Si se emplean pruebas de significación o intervalos, deben calcularse a partir del número real de participantes, unidades independientes, condiciones y datos. No es válido afirmar una hipótesis nula como «demostrada» únicamente porque una muestra pequeña no superó el umbral. Una mejora observada con evidencia insuficiente se informa como **inconclusa**.

---

#### EC-01. Autocompletado de antecedentes SBAR

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | TB-US-01 y hallazgo de redigitación; vinculada a H-01 y BG-02. |
| **Historia asociada** | **TB-US-01** |
| **Hipótesis vinculada** | H-01 (apoyo; subpregunta de eficiencia) |
| **Métrica** | M-01 (principal de H-01); tiempo y exactitud como medidas complementarias propuestas |
| **Pregunta experimental** | ¿El autocompletado de antecedentes desde el último traspaso del paciente disminuye el tiempo y la redigitación sin introducir datos incorrectos? |
| **Por qué (belief)** | Reutilizar antecedentes existentes puede reducir esfuerzo, pero también puede arrastrar información desactualizada. |
| **H1 / resultado esperado** | El autocompletado reducirá el tiempo de preparación de antecedentes frente al ingreso manual, sin incrementar las discrepancias con el caso clínico sintético. |
| **H0 / alternativa de no mejora** | No se observa reducción de tiempo, o aparecen más discrepancias en el contenido recuperado. |
| **Participantes y datos** | Profesionales de enfermería; escenarios sintéticos con un traspaso previo y un nuevo turno. |
| **Condición A (To-Be / experimental)** | NursePulse con autocompletado visible y editable. |
| **Condición B (As-Is / control)** | Formulario SBAR con el mismo caso y los antecedentes ingresados manualmente; contrabalancear el orden. |
| **Fórmula de cálculo** | Reducción de tiempo (%) = (tiempo medio B − tiempo medio A) / tiempo medio B × 100. Discrepancias (%) = respuestas con hechos erróneos / hechos evaluables × 100. |
| **Criterio de decisión** | **Indicador complementario sin umbral definido en 8.2:** menor tiempo en A y ninguna mayor discrepancia que B. Este indicador **no valida por sí solo** la reducción de omisiones de 15 pp de H-01. |
| **Muestra prevista** | Usar el grupo y los escenarios de la prueba SBAR H-01; número de participantes por aprobar. Mantener cada traspaso como unidad de análisis. |
| **Tipo de experimento** | Subexperimento de eficiencia para TB-US-01; complementa la evaluación de completitud SBAR de H-01. |

**Procedimiento reproducible**

1. Preparar pares de escenarios equivalentes con antecedentes previamente guardados.
2. Dar la tarea de crear un nuevo SBAR y registrar inicio/fin.
3. Comparar el contenido con una lista de hechos correctos del escenario.
4. Registrar cuándo el participante revisa, acepta o corrige el autocompletado.

**Datos mínimos que deben quedar registrados:** `participant_id, scenario_id, condition, order, duration_s, facts_expected, facts_incorrect, corrections_count, completed, notes`.

**Estado de implementación:** **Documentada en frontend `main`**; existe captura de autocompletado. **No hay resultado comparativo ni prueba unitaria específica documentada.**

**Evidencias y registros necesarios:** `assets/chapter-8/tb-us-01-sbar-autofill.jpg` y `tb-us-01-autofill-hint.jpg`; falta hoja de tiempos, checklist clínico y consentimiento/registro de sesión.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-02. Completitud del traspaso SBAR frente a texto libre

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 1; tarjeta original H-01; BG-02; TB-US-02. |
| **Historia asociada** | **TB-US-02** |
| **Hipótesis vinculada** | H-01 |
| **Métrica** | M-01 — SBAR Omission Rate (SOR) |
| **Pregunta experimental** | ¿El personal de enfermería comunica información más completa utilizando el formulario SBAR de NursePulse que mediante texto libre? |
| **Por qué (belief)** | La estructura Situation–Background–Assessment–Recommendation ayuda a no omitir elementos relevantes. |
| **H1 / resultado esperado** | La tasa de omisiones con SBAR será al menos **15 puntos porcentuales menor** que con mensaje libre. |
| **H0 / alternativa de no mejora** | La diferencia de omisión es inferior al objetivo de 15 pp, o la evidencia no permite demostrar la mejora. |
| **Participantes y datos** | Personal de enfermería; traspasos de escenarios clínicos sintéticos. |
| **Condición A (To-Be / experimental)** | Formulario SBAR en NursePulse, con indicadores de completitud y guardado controlado. |
| **Condición B (As-Is / control)** | Mensaje libre no estructurado con el mismo contenido clínico esperado. |
| **Fórmula de cálculo** | SOR (%) = elementos esperados omitidos / elementos clínicos esperados × 100. Diferencia (pp) = SOR_B − SOR_A. |
| **Criterio de decisión** | **Meta original:** al menos 15 pp de reducción. Indicador adicional: ninguna omisión crítica en el conjunto observado; criterio de seguridad propuesto, no dato observado. |
| **Muestra prevista** | 8.2.5 propone 121 elementos evaluados por condición (~15 traspasos de ocho elementos), pero deben analizarse los traspasos/participantes como unidades agrupadas, no los elementos como 121 observaciones independientes. |
| **Tipo de experimento** | Conserva y precisa la tarjeta cuantitativa original del traspaso SBAR. |

**Procedimiento reproducible**

1. Definir antes de la prueba la lista de elementos clínicos esperados por escenario.
2. Presentar escenarios equivalentes en orden alternado.
3. Solicitar los traspasos A y B; no indicar al participante cuáles son los elementos puntuables.
4. Dos evaluadores, cuando sea posible, puntúan omisiones usando la misma lista.
5. Calcular la tasa por traspaso y comparar condiciones.

**Datos mínimos que deben quedar registrados:** `participant_id, handoff_id, scenario_id, condition, order, expected_items, omitted_items, critical_omissions, duration_s, evaluator_id`.

**Estado de implementación:** **Documentada en frontend `main`**: avisos «PENDIENTE» y botón bloqueado si hay campos incompletos. **No existe registro de comparación experimental A/B.**

**Evidencias y registros necesarios:** `assets/chapter-8/tb-us-02-completeness-badges.jpg`; faltan traspasos A/B, checklist de omisiones y cálculo de M-01. No equiparar «campo lleno» con «contenido clínicamente correcto».

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-03. Registro correcto de signos vitales y observaciones

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 5; tarjeta original H-02; TB-US-03. |
| **Historia asociada** | **TB-US-03** |
| **Hipótesis vinculada** | H-02 |
| **Métrica** | M-02 — Vital Signs Completion Rate (VCR) |
| **Pregunta experimental** | ¿El formulario de signos vitales de NursePulse permite completar correctamente los registros, incluidos los datos esenciales, en escenarios simulados? |
| **Por qué (belief)** | Los campos digitales con validaciones pueden apoyar el registro oportuno; el campo de observaciones añade contexto sin ser obligatorio. |
| **H1 / resultado esperado** | Al menos **90 %** de los registros serán correctos a la primera y la omisión de campos esenciales será **≤5 %**. |
| **H0 / alternativa de no mejora** | La tasa de completitud correcta es menor al 90 %, o la omisión de campos esenciales supera 5 %. |
| **Participantes y datos** | Profesionales de enfermería; casos sintéticos de mediciones. |
| **Condición A (To-Be / experimental)** | Formulario digital NursePulse (versión To-Be con observaciones). |
| **Condición B (As-Is / control)** | Registro físico o planilla equivalente, según condición de control original. |
| **Fórmula de cálculo** | VCR (%) = registros correctos en primer intento / registros intentados × 100. Omisión (%) = campos esenciales ausentes / campos esenciales esperados × 100. |
| **Criterio de decisión** | **Metas originales:** VCR ≥90 % y omisión esencial ≤5 %. La calidad de la observación contextual se informa por separado; no se deduce automáticamente de VCR. |
| **Muestra prevista** | 8.2.5 propone 83 intentos (~17 participantes × cinco escenarios), a revisar por dependencia entre intentos del mismo usuario. |
| **Tipo de experimento** | Conserva la evaluación original H-02; incorpora las observaciones como atributo específico To-Be. |

**Procedimiento reproducible**

1. Entregar a cada participante mediciones ficticias y un breve contexto clínico.
2. Registrar los datos en condiciones A/B con orden alternado.
3. Comparar valores y campos esenciales con hoja de respuestas.
4. Evaluar separadamente si la observación, cuando corresponde, queda asociada al registro correcto.

**Datos mínimos que deben quedar registrados:** `participant_id, scenario_id, condition, record_id_test, first_try_correct, essential_fields_expected, essential_fields_missing, wrong_values, observation_expected, observation_recorded, duration_s`.

**Estado de implementación:** TB-US-03 aún no cuenta con evidencia de implementación To-Be en 8.3.3. El formulario As-Is está documentado.

**Evidencias y registros necesarios:** Faltan PR/commit To-Be, captura, pruebas, hoja de registros y resultados M-02.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-04. Eficiencia móvil y confirmación del guardado

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 10; H-06; hallazgo heurístico de falta de feedback; TB-US-04. |
| **Historia asociada** | **TB-US-04** |
| **Hipótesis vinculada** | H-06 (primaria); H-02 (relacionada) |
| **Métrica** | M-06 — Mobile Task Efficiency (MTE); errores/confirmaciones como apoyo |
| **Pregunta experimental** | ¿Las tareas de registro/consulta se realizan más rápido en móvil que en web sin perder finalización ni aumentar errores, y el usuario reconoce si el guardado fue confirmado? |
| **Por qué (belief)** | El móvil puede ser más eficiente cerca del paciente si informa inequívocamente los resultados de la operación. |
| **H1 / resultado esperado** | Móvil reduce el tiempo ≥**20 %**, su tasa de finalización no es inferior a la web en más de **10 pp**, y no registra más errores. |
| **H0 / alternativa de no mejora** | No se cumplen conjuntamente los tres criterios, o la evidencia es insuficiente. |
| **Participantes y datos** | Personal de enfermería que complete tareas idénticas en web y móvil con datos sintéticos. |
| **Condición A (To-Be / experimental)** | Aplicación móvil en un dispositivo de prueba, con estado de guardado explícito si TB-US-04 está implementada. |
| **Condición B (As-Is / control)** | Aplicación web para el mismo conjunto de tareas y datos de dificultad equivalente. |
| **Fórmula de cálculo** | Éxito (%) = tareas completadas / tareas intentadas × 100. Ahorro de tiempo (%) = (tiempo_web − tiempo_móvil)/tiempo_web × 100. Diferencia de finalización (pp) = móvil − web. |
| **Criterio de decisión** | **Meta original H-06:** ahorro ≥20 %, no inferioridad de finalización dentro de 10 pp, sin aumento de errores. **Criterio técnico adicional propuesto:** nunca mostrar «guardado exitoso» sin confirmación del servidor. |
| **Muestra prevista** | 8.2.5 propone 15 participantes con tareas pareadas; no confundir varias tareas del mismo usuario con participantes independientes. |
| **Tipo de experimento** | Conserva la comparación móvil vs web de la tarjeta original H-06 y añade el problema de feedback de guardado. |

**Procedimiento reproducible**

1. Preparar tareas equivalentes y alternar el orden de plataforma.
2. Cronometrar apertura, registro, confirmación y consulta del dato.
3. Contabilizar éxito, errores, reintentos y falsas percepciones de guardado.
4. Realizar adicionalmente un caso de fallo de red en entorno controlado; registrar si el mensaje evita asumir un guardado inexistente.

**Datos mínimos que deben quedar registrados:** `participant_id, task_id, platform, order, success, duration_s, error_count, retries, server_confirmed, success_message_shown, false_success, notes`.

**Estado de implementación:** TB-US-04 no cuenta con evidencia de implementación To-Be en 8.3.3.

**Evidencias y registros necesarios:** Faltan versión móvil corregida, video de ejecución, datos pareados de web/móvil y prueba controlada de pérdida de conexión.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-05. Consulta de evolución clínica en vista integrada

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 4; H-03; BG-03; TB-US-05. |
| **Historia asociada** | **TB-US-05** |
| **Hipótesis vinculada** | H-03 |
| **Métrica** | M-03 — Clinical Information Retrieval Time (CIRT) |
| **Pregunta experimental** | ¿Una vista integrada permite hallar información clínica reciente más rápido que navegar entre módulos separados? |
| **Por qué (belief)** | Un resumen coherente de signos vitales, eventos y alertas reduce navegación y carga de búsqueda. |
| **H1 / resultado esperado** | La vista integrada reduce el tiempo medio de localización en al menos **30 %**, sin elevar los errores de respuesta. |
| **H0 / alternativa de no mejora** | La reducción es menor a 30 %, aumenta el error o la evidencia es insuficiente. |
| **Participantes y datos** | Profesionales clínicos autorizados del segmento de prueba; los roles definitivos se alinearán con el alcance institucional. |
| **Condición A (To-Be / experimental)** | Vista To-Be integrada de evolución clínica. |
| **Condición B (As-Is / control)** | Información equivalente distribuida en pantallas/módulos As-Is. |
| **Fórmula de cálculo** | Reducción (%) = (tiempo medio B − tiempo medio A)/tiempo medio B × 100. Exactitud (%) = respuestas correctas / respuestas × 100. |
| **Criterio de decisión** | **Meta original:** reducción ≥30 % sin incremento de respuestas erróneas. |
| **Muestra prevista** | 8.2.5 propone 15 participantes con diseño pareado y orden contrabalanceado. |
| **Tipo de experimento** | Conserva la tarjeta original H-03 y la conecta con la vista To-Be. |

**Procedimiento reproducible**

1. Crear un paciente sintético con historial y respuestas verificables.
2. Presentar preguntas de búsqueda de datos concretos.
3. Alternar condiciones A/B con escenarios equivalentes.
4. Cronometrar hasta identificar el dato y puntuar si es correcto.

**Datos mínimos que deben quedar registrados:** `participant_id, scenario_id, task_id, condition, order, duration_s, answer, answer_correct, navigation_steps`.

**Estado de implementación:** TB-US-05 no cuenta con evidencia de implementación To-Be en 8.3.3.

**Evidencias y registros necesarios:** Faltan captura/verificación de vista To-Be, guion de preguntas, grabación o cronometraje y resultados M-03.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-06. Reconocimiento de alertas priorizadas

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 7; H-05; TB-US-06. |
| **Historia asociada** | **TB-US-06** |
| **Hipótesis vinculada** | H-05 |
| **Métrica** | M-05 — Priority Alert Recognition Time (PART) |
| **Pregunta experimental** | ¿La jerarquía por severidad y estado permite identificar antes y mejor la alerta de mayor prioridad? |
| **Por qué (belief)** | Los filtros y señales de gravedad hacen más reconocibles los eventos prioritarios. |
| **H1 / resultado esperado** | El tiempo de identificación se reduce ≥**30 %** y el acierto es ≥**90 %**. |
| **H0 / alternativa de no mejora** | Alguna de esas condiciones no se alcanza, o la evidencia resulta insuficiente. |
| **Participantes y datos** | Profesionales de enfermería/coordinación; alertas ficticias estandarizadas. |
| **Condición A (To-Be / experimental)** | Lista con severidad, estado y filtros (To-Be). |
| **Condición B (As-Is / control)** | Lista plana sin jerarquía, con el mismo conjunto de alertas. |
| **Fórmula de cálculo** | Reducción (%) = (tiempo B − tiempo A)/tiempo B × 100. Acierto (%) = primeras selecciones correctas / intentos × 100. |
| **Criterio de decisión** | **Metas originales:** tiempo −30 % y acierto ≥90 %. |
| **Muestra prevista** | 8.2.5 propone 15 participantes para tiempos pareados y 42 intentos de clasificación; agrupar los intentos del mismo usuario. |
| **Tipo de experimento** | Conserva la tarjeta original H-05 y la vincula con filtros/jerarquía To-Be. |

**Procedimiento reproducible**

1. Construir dos listados equivalentes con una prioridad clínica correcta definida antes de la prueba.
2. Solicitar abrir la alerta que requiere la primera acción.
3. Medir segundos hasta la primera selección, exactitud y cambios de selección.
4. Alternar orden de exposición.

**Datos mínimos que deben quedar registrados:** `participant_id, scenario_id, condition, order, first_opened_alert, priority_correct, duration_s, retries`.

**Estado de implementación:** TB-US-06 no cuenta con evidencia de implementación To-Be en 8.3.3.

**Evidencias y registros necesarios:** Faltan capturas comparables de ambos diseños, registro de primeras selecciones y resultados M-05.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-07. Cierre seguro de alertas críticas

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Problema heurístico de cierre de alerta crítica sin confirmación; TB-US-07; H-05 de forma indirecta. |
| **Historia asociada** | **TB-US-07** |
| **Hipótesis vinculada** | H-05 (vínculo temático, no prueba directa) |
| **Métrica** | Seguridad de operación: cierres no autorizados/accidentales; M-05 solo contextual |
| **Pregunta experimental** | ¿La confirmación con justificación impide cerrar una alerta crítica de forma accidental y deja evidencia verificable? |
| **Por qué (belief)** | Una confirmación explícita con motivo y autorización reduce cierres accidentales. |
| **H1 / resultado esperado** | Con el nuevo flujo, ninguna alerta de los casos de prueba se cierra sin confirmación, motivo y actor verificado. |
| **H0 / alternativa de no mejora** | Se produce al menos un cierre no confirmado, sin motivo o sin atribución válida durante la batería de prueba. |
| **Participantes y datos** | Profesionales clínicos autorizados y testers; alertas sintéticas sin pacientes reales. |
| **Condición A (To-Be / experimental)** | Flujo To-Be con confirmación y justificación obligatoria. |
| **Condición B (As-Is / control)** | Flujo anterior sin confirmación explícita, en un entorno seguro y reversible. |
| **Fórmula de cálculo** | Tasa de cierre indebido (%) = cierres indebidos / intentos de cierre no válidos × 100. Trazabilidad completa (%) = cierres con actor, motivo y fecha/hora / cierres válidos × 100. |
| **Criterio de decisión** | **Criterio de aceptación de software propuesto:** 0 cierres indebidos en la batería definida y 100 % de cierres válidos con los datos requeridos. Estos valores no representan evidencia estadística ni validan directamente H-05. |
| **Muestra prevista** | Batería de casos funcionales/seguridad + prueba exploratoria de usabilidad; número de usuarios no prescrito por la fuente. |
| **Tipo de experimento** | Nueva tarjeta derivada de evaluación heurística; NO reutilizar el 30 % de tiempo de H-05 como si midiera cierre seguro. |

**Procedimiento reproducible**

1. Crear alertas ficticias y casos de cancelación, confirmación, falta de motivo y acceso sin permisos.
2. Intentar cerrar cada alerta en ambas condiciones.
3. Revisar estado final y auditoría mediante la interfaz y, cuando proceda, API/BD de pruebas.
4. Observar también si se dificulta injustificadamente un cierre válido.

**Datos mínimos que deben quedar registrados:** `case_id, actor_role, condition, attempted_action, confirmation, reason_present, permitted, state_before, state_after, audit_complete, expected, passed`.

**Estado de implementación:** ver 8.3.3.3 y 8.3.3.5. Backend ([Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) → `deploy/render-docker`) y Frontend ([Frontend PR #6](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/6) → `main`) fusionados y **desplegados en producción el 30/11/2026** (Render y Vercel, verificado contra las URLs reales).

| Nivel de evidencia | Estado |
|---|---|
| Implementación | Fusionada y desplegada en producción (Backend PR #17, Frontend PR #6) |
| Pruebas automatizadas | Ejecutadas: backend 140/140 (`mvn test`), frontend 74/74 (`npm test`) |
| Prueba E2E local (datos sintéticos) | Ejecutada: TC-07-01, TC-07-02 y TC-07-03 superados en local |
| Prueba en producción | Despliegue confirmado; prueba funcional pendiente de cuentas sintéticas verificadas por correo (Brevo) |
| Validación con participantes | No realizada: no demuestra usabilidad ni la tasa de cierre indebido con usuarios |

**Evidencias y registros:** [`evidence/EC-07-cierre-seguro-alertas.md`](evidence/EC-07-cierre-seguro-alertas.md) (capturas del diálogo, cancelación, cierre y auditoría en local). Falta la hoja de ejecuciones con participantes y la repetición en producción con cuentas reales.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-08. Trazabilidad verificable del actor clínico

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 3; H-04; BG-05; TB-US-08. |
| **Historia asociada** | **TB-US-08** |
| **Hipótesis vinculada** | H-04 |
| **Métrica** | M-04 — Traceability Accuracy Rate (TAR); seguridad de atribución como apoyo |
| **Pregunta experimental** | ¿Un coordinador puede reconstruir quién hizo qué y cuándo, y el backend impide falsificar al responsable? |
| **Por qué (belief)** | La información visible de auditoría solo es confiable si el actor se atribuye desde la autenticación del servidor. |
| **H1 / resultado esperado** | Los usuarios responden correctamente ≥**85 %** de las preguntas de auditoría y los casos de seguridad impiden atribuir una acción a otro actor. |
| **H0 / alternativa de no mejora** | La exactitud queda por debajo del umbral, o el backend acepta una atribución falsificada. |
| **Participantes y datos** | Jefes/coordinadores o usuarios autorizados para la lectura; pruebas de API realizadas por desarrolladores/testers. |
| **Condición A (To-Be / experimental)** | Auditoría NursePulse con responsable, marca temporal y registro identificable; backend con actor derivado de sesión. |
| **Condición B (As-Is / control)** | Historial con atributos de actor/tiempo ocultos para la tarea de comprensión; controles de seguridad se prueban directamente sobre la API To-Be. |
| **Fórmula de cálculo** | TAR (%) = respuestas correctas / respuestas totales × 100. Tasa de falsificación exitosa = operaciones atribuidas a actor ajeno / intentos de falsificación × 100. |
| **Criterio de decisión** | **Meta original H-04:** TAR ≥85 %. **Criterio técnico propuesto:** 0 atribuciones indebidas en todos los tests diseñados. |
| **Muestra prevista** | 8.2.5 propone 50 respuestas (~10 participantes × cinco preguntas); tener en cuenta agrupación por participante. |
| **Tipo de experimento** | Conserva la tarjeta original H-04; amplía el protocolo para el riesgo de actor enviado por cliente. |

**Procedimiento reproducible**

1. Generar acciones sintéticas con cuentas de prueba distintas.
2. Presentar cinco preguntas de auditoría por participante (actor, momento, operación, entidad, estado).
3. Puntuar respuestas correctas y documentar tiempos.
4. Ejecutar solicitudes API intentando introducir IDs de actor ajenos; verificar identidad persistida y rechazo/ignorancia del campo manipulado.

**Datos mínimos que deben quedar registrados:** `participant_id, scenario_id, condition, question_id, answer_correct, duration_s; api_case_id, authenticated_actor, payload_actor, persisted_actor, passed`.

**Estado de implementación:** **Fusionado.** La atribución del actor desde la sesión está en [Backend PR #16](https://github.com/NursePulse/Backend-NursePulse/pull/16) (signos vitales, alertas, auditoría) y, para el flujo de alertas, [Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) añade verificación del usuario en IAM, rechazo de actores enviados por el cliente y auditoría transaccional. Ambos se reconciliaron y fusionaron en `deploy/render-docker` el 30/11/2026. **Desplegado en Render**, verificado el mismo día contra `/v3/api-docs` de `backend-nursepulse-qfct.onrender.com`: ya no existe el esquema `AttendAlertResource`, `/attend` ya no exige cuerpo y existen `ForgotPasswordRequest`/`ResetPasswordRequest`. Falta solo la prueba funcional en producción con cuentas sintéticas verificadas por correo.

| Nivel de evidencia | Estado |
|---|---|
| Implementación | Fusionada y desplegada en producción (PR #16 + PR #17, reconciliados sin perder funcionalidades de ninguno) |
| Pruebas automatizadas | Árbol reconciliado #16 + #17: 140/140, incluidos los casos de falsificación de actor y de permisos (verificado en CI) |
| Prueba E2E/API local | Ejecutada: TC-08-01, TC-08-02 y TC-08-03 superados en local |
| Prueba en producción | Despliegue confirmado; prueba funcional pendiente de cuentas sintéticas verificadas por correo (Brevo) |
| Validación con participantes (TAR, M-04) | No realizada: no hay respuestas de coordinadores ni cálculo de TAR |

**Evidencias y registros:** `assets/chapter-8/tb-us-08-vital-sign-recorded.jpg`; [`evidence/EC-07-cierre-seguro-alertas.md`](evidence/EC-07-cierre-seguro-alertas.md); [Backend PR #16](https://github.com/NursePulse/Backend-NursePulse/pull/16); [Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17). Faltan respuestas de coordinadores y el cálculo del TAR.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-09. Dashboard de pacientes, alertas y pendientes

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | TB-US-09; H-03/H-05; hipótesis del capítulo I actualizado sobre centralización. |
| **Historia asociada** | **TB-US-09** |
| **Hipótesis vinculada** | H-03 (principal); H-05 (secundaria) |
| **Métrica** | M-03 — CIRT; identificación correcta de pendientes como medida complementaria |
| **Pregunta experimental** | ¿El dashboard centralizado reduce tiempo de consulta y permite identificar el pendiente prioritario sin abrir módulos separados? |
| **Por qué (belief)** | La visión general facilita hallar el estado del turno y seleccionar la siguiente acción. |
| **H1 / resultado esperado** | La consulta de datos del turno será ≥**30 %** más rápida con dashboard sin aumentar errores, usando el umbral existente de H-03 para esta comparación; se medirá por separado la exactitud de pendientes. |
| **H0 / alternativa de no mejora** | No se logra ese ahorro o aumentan respuestas erróneas. |
| **Participantes y datos** | Profesionales de enfermería y coordinadores de clínica privada; turno sintético. |
| **Condición A (To-Be / experimental)** | Dashboard To-Be con datos del turno, alertas y pendientes. |
| **Condición B (As-Is / control)** | Navegación por módulos As-Is con exactamente los mismos datos. |
| **Fórmula de cálculo** | Reducción (%) = (tiempo medio B − tiempo medio A) / tiempo medio B × 100. Exactitud de pendientes (%) = pendientes correctamente identificados / pendientes solicitados × 100. |
| **Criterio de decisión** | **Meta adoptada de H-03 para el objetivo de búsqueda:** ≥30 % menos tiempo sin más errores. La precisión de pendientes es métrica complementaria sin umbral validado en 8.2. |
| **Muestra prevista** | Reutilizar guion/muestra planificada para H-03 (15 participantes propuestos), sin duplicar observaciones de usuarios como independientes. |
| **Tipo de experimento** | Nueva tarjeta específica To-Be, derivada del dashboard; no reemplaza la condición de control de H-03. |

**Procedimiento reproducible**

1. Preparar un turno sintético con información conocida.
2. Pedir localizar pacientes con registros pendientes y responder preguntas específicas.
3. Cronometrar cada tarea A/B con orden alternado.
4. Puntuar aciertos; no asumir que el usuario atendió un evento real.

**Datos mínimos que deben quedar registrados:** `participant_id, task_id, condition, order, duration_s, correct_answer, pending_correct, navigation_steps`.

**Estado de implementación:** TB-US-09 no cuenta con evidencia de implementación To-Be en 8.3.3.

**Evidencias y registros necesarios:** Faltan prototipo/versión To-Be, matriz de pendientes sintéticos y tiempos/errores por tarea.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-10. Integridad de la instrumentación experimental

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Tracking Plan 8.2.8; TB-US-10; TS-08/TS-09. |
| **Historia asociada** | **TB-US-10** |
| **Hipótesis vinculada** | Historia habilitadora de H-01 a H-07; NO hipótesis de impacto clínico |
| **Métrica** | Cobertura e integridad de eventos del Tracking Plan 8.2.8 |
| **Pregunta experimental** | ¿La instrumentación captura todos los eventos definidos en los casos de prueba con propiedades suficientes y sin datos personales clínicos? |
| **Por qué (belief)** | Sin eventos confiables no es posible calcular de manera reproducible las métricas de los experimentos. |
| **H1 / resultado esperado** | Cada evento esperado en el conjunto de casos de prueba se registra exactamente conforme al contrato definido y permite calcular su métrica. |
| **H0 / alternativa de no mejora** | Algún evento esperado falta, está duplicado indebidamente, tiene un esquema inválido o contiene información clínica personal que no debía recolectarse. |
| **Participantes y datos** | Equipo de QA/desarrollo usando cuentas y datos sintéticos en web y móvil. |
| **Condición A (To-Be / experimental)** | Aplicaciones instrumentadas según Tracking Plan. |
| **Condición B (As-Is / control)** | Lista esperada de eventos y propiedades derivada del guion de acciones; no es una condición experimental clínica. |
| **Fórmula de cálculo** | Cobertura (%) = eventos esperados registrados correctamente / eventos esperados × 100. Integridad (%) = eventos válidos / eventos observados × 100. |
| **Criterio de decisión** | **Criterio técnico propuesto:** 100 % de eventos esperados registrados correctamente en los casos de aceptación y 0 eventos con datos sensibles prohibidos. **No es validación de H-01 a H-07**. |
| **Muestra prevista** | Batería de pruebas por evento y plataforma; no requiere participantes clínicos para verificar la emisión de eventos. |
| **Tipo de experimento** | Nueva tarjeta técnica derivada del Tracking Plan; no atribuirle el carácter de entrevista de validación clínica. |

**Procedimiento reproducible**

1. Definir catálogo de eventos, disparador y propiedades requeridas.
2. Ejecutar los guiones para SBAR, vitales, consulta, alertas, landing y móvil.
3. Exportar el log de eventos sin datos sensibles.
4. Comparar cada evento esperado contra el observado, revisar duplicados y validar esquemas.
5. Documentar cálculo reproducible de cada KPI soportado.

**Datos mínimos que deben quedar registrados:** `test_case_id, channel, event_name, expected_count, observed_count, schema_valid, no_sensitive_data, passed, evidence_link`.

**Estado de implementación:** TB-US-10 no cuenta con evidencia de implementación To-Be en 8.3.3; 8.2.8 identifica la instrumentación de analítica de producto como pendiente.

**Evidencias y registros necesarios:** Faltan instrumentación, pruebas automatizadas del evento, exportación de log de demostración y registro de privacidad.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-11. Comprensión y CTA de la Landing Page

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 13; H-07; BG-01; TB-US-11. |
| **Historia asociada** | **TB-US-11** |
| **Hipótesis vinculada** | H-07 |
| **Métrica** | M-07 — Value Proposition Comprehension Rate (VPCR) |
| **Pregunta experimental** | ¿Los visitantes comprenden el propósito de NursePulse y encuentran sin ayuda cómo solicitar información? |
| **Por qué (belief)** | Una propuesta de valor clara y un llamado a la acción visible reducen la confusión. |
| **H1 / resultado esperado** | Al menos **70 %** de participantes explica correctamente la finalidad de la plataforma y al menos **80 %** encuentra el CTA sin ayuda. |
| **H0 / alternativa de no mejora** | Alguna de las dos proporciones queda por debajo de su umbral. |
| **Participantes y datos** | Visitantes potenciales y representantes institucionales del segmento objetivo. |
| **Condición A (To-Be / experimental)** | Landing Page To-Be con propuesta de valor y CTA destacados. |
| **Condición B (As-Is / control)** | Variante de control con el mismo contenido esencial pero sin jerarquía visual destacada para propuesta y CTA, como especifica 8.1.5. |
| **Fórmula de cálculo** | Comprensión (%) = explicaciones correctas / participantes × 100. Localización CTA (%) = participantes que lo encuentran sin ayuda / participantes × 100. |
| **Criterio de decisión** | **Metas originales:** comprensión ≥70 % y CTA ≥80 %. Tasa de clic real puede analizarse adicionalmente, pero no reemplaza las pruebas de comprensión. |
| **Muestra prevista** | 8.2.5 propone 37 visitantes; primera ronda más pequeña se informa como exploratoria. |
| **Tipo de experimento** | Conserva la tarjeta original H-07 y vincula los criterios con la Landing Page To-Be. |

**Procedimiento reproducible**

1. Mostrar una variante sin guía del moderador.
2. Preguntar en formato abierto qué problema resuelve NursePulse.
3. Solicitar localizar la acción para pedir información.
4. Puntuar mediante rúbrica previa de comprensión y registrar necesidad de ayuda; alternar variantes entre participantes.

**Datos mínimos que deben quedar registrados:** `participant_id, variant, correctly_explained, cta_found_without_help, seconds_to_cta, cta_clicked, notes`.

**Estado de implementación:** TB-US-11 no cuenta con evidencia To-Be en 8.3.3. Las correcciones de enlaces y marca de la Landing Page son cambios independientes de la experimentación H-07.

**Evidencias y registros necesarios:** Faltan capturas de variantes, cuestionario, rúbrica de respuestas y resultados M-07.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-12. Comprensión de planes y alcance institucional

| Elemento | Diseño de la tarjeta |
|---|---|
| **Question Backlog y origen** | Question Backlog prioridad 8; H-08; TB-US-12; planes Essential, Professional y Enterprise. |
| **Historia asociada** | **TB-US-12** |
| **Hipótesis vinculada** | H-08 |
| **Métrica** | M-08 — Scope Differentiation Rate (SDR) e interés institucional |
| **Pregunta experimental** | ¿Los representantes de clínicas comprenden que NursePulse complementa un HIS/EHR, identifican un plan apropiado y muestran interés en evaluarlo? |
| **Por qué (belief)** | Explicar módulos, planes y límites del sistema favorece una evaluación institucional informada. |
| **H1 / resultado esperado** | Al menos **70 %** distingue correctamente el alcance frente a HIS/EHR y al menos **3 instituciones distintas** manifiestan interés en evaluar NursePulse. |
| **H0 / alternativa de no mejora** | No se cumple alguna de esas dos condiciones. |
| **Participantes y datos** | Representantes de instituciones de salud; registro separado por institución. |
| **Condición A (To-Be / experimental)** | Presentación de NursePulse como plataforma complementaria con planes y funciones. |
| **Condición B (As-Is / control)** | Presentación genérica de plataforma clínica, como establece 8.1.5; usar materiales equivalentes en extensión y no sugestivos. |
| **Fórmula de cálculo** | SDR (%) = representantes que diferencian correctamente el alcance / representantes evaluados × 100. Instituciones interesadas = cantidad de instituciones distintas con interés explícito documentado. |
| **Criterio de decisión** | **Metas originales:** SDR ≥70 % y ≥3 instituciones interesadas. Como se indica en 8.2.5, este diseño es **descriptivo/cualitativo**, no una demostración de significación inferencial. |
| **Muestra prevista** | 8.2.5 propone 5–8 entrevistas institucionales; con ese tamaño, reportar frecuencias y denominadores de forma explícita. |
| **Tipo de experimento** | Conserva la tarjeta original H-08 y relaciona comprensión de alcance con planes SaaS. |

**Procedimiento reproducible**

1. Seleccionar representantes institucionales y obtener consentimiento.
2. Presentar material asignado.
3. Hacer pregunta abierta sobre HIS/EHR y pedir selección de plan para un escenario.
4. Registrar comprensión con rúbrica previa y expresión concreta de interés, sin suponer una compra.

**Datos mínimos que deben quedar registrados:** `representative_id, institution_id_anon, variant, scope_correct, plan_correct, reason, interest_explicit, consent_recorded`.

**Estado de implementación:** TB-US-12 no cuenta con evidencia de implementación To-Be ni de validación institucional en 8.3.3.

**Evidencias y registros necesarios:** Faltan fichas de entrevista, rúbrica, consentimiento, listado anónimo de instituciones y cálculo M-08.

**Estado de validación experimental:** pendiente de medición. Los datos obtenidos y su interpretación se presentarán en la sección 8.4.

---

#### EC-EX-01. Entrevista exploratoria: campos indispensables en SBAR

Esta tarjeta corresponde a la pregunta exploratoria del *Question Backlog* (prioridad 2). Su enfoque es cualitativo y no presupone una hipótesis estadística.

| Elemento | Descripción |
|---|---|
| Pregunta | ¿Qué elementos SBAR considera el personal de enfermería indispensables, quién los utiliza, en qué situaciones se omiten y por qué? |
| Propósito | Calibrar contenidos obligatorios y criterios clínicos de la checklist de EC-02 antes de ejecutar el experimento. |
| Método | Entrevistas semiestructuradas a personal de enfermería con un guion común. |
| Registro | Participante anonimizado, componentes mencionados, ejemplos, contexto, razones, comentarios y códigos cualitativos. |
| Análisis | Codificación temática; reportar recuentos de menciones y citas breves anonimizadas, sin confundir frecuencia de menciones con efectividad del producto. |
| Decisión | Ajustar checklist SBAR y posibles validaciones del formulario antes del estudio A/B. |
| Estado | La pregunta y tarjeta están documentadas; no se verificó un conjunto de nuevas entrevistas To-Be con sus registros. |

#### Protocolo de ejecución y recolección de datos

Para cada tarjeta, el equipo debe preparar:

1. **Versión verificable del producto:** URL o compilación, rama y commit, fecha, credenciales de prueba (no compartir contraseñas en el informe) y conjunto de datos sintéticos.
2. **Guion y condiciones:** tarea exacta, escenario, definición de éxito/error, variante A y variante B, orden de exposición y reglas para detener el cronómetro.
3. **Reclutamiento y ética:** rol de cada participante, consentimiento, código anónimo y condiciones de acceso. Los estudios de instituciones identifican entidades distintas sin publicar datos sensibles.
4. **Registro en bruto:** una fila por tarea o traspaso/participante, no solo una captura o porcentaje final. Preservar vínculos entre tareas repetidas de una misma persona.
5. **Análisis:** fórmulas aplicadas, numeradores y denominadores, resultados A/B, incertidumbre e interpretación según el diseño y la muestra real.
6. **Implementación:** link a commit/PR y captura/video de la funcionalidad; ejecutar la historia frente al docente con datos ficticios.
7. **Conclusión trazable:** problema → Question Backlog → tarjeta → historia → funcionalidad → datos → decisión → mejora futura. Registrar también errores, resultados adversos y limitaciones.

**Esquema sugerido de registro crudo por tarea:**

| Campo | Qué registra | Ejemplo permitido |
|---|---|---|
| `session_id` | Sesión sin nombre real | `S001` |
| `participant_id` | Identificador anónimo | `P001` |
| `experiment_card_id` | Identificador EC | `EC-02` |
| `story_id` | Historia To-Be asociada | `TB-US-02` |
| `scenario_id` | Caso sintético | `CASE-01` |
| `condition` | A/B o control definido | `A` |
| `order` | Posición de la condición | `1` |
| `success` | Cumplió criterio de tarea (0/1) | `1` |
| `duration_s` | Segundos medidos | `72` |
| `items_expected` | Elementos evaluables | `8` |
| `items_missing` | Omisiones observadas | `1` |
| `errors_count` | Errores predefinidos | `0` |
| `observer_id` | Evaluador anonimizado | `O01` |
| `evidence_ref` | Archivo o captura vinculada | `evidencias/S001-EC02-A.png` |

> Los valores mostrados en la columna «Ejemplo permitido» **ilustran el formato exclusivamente**, no son registros de experimentación de NursePulse. Crear filas reales solo después de ejecutar las sesiones.

#### Relación con la implementación y la evaluación de resultados

| EC | Historia | Código To-Be según 8.3.3 | Evidencia funcional | Datos comparativos para hipótesis | Siguiente trabajo comprobable |
|---|---|---|---|---|---|
| EC-01 | TB-US-01 | Web `main` | Dos capturas documentadas | No documentados | Registro de tiempos y exactitud A/B |
| EC-02 | TB-US-02 | Web `main` | Captura de validación visual | No documentados | Checklist y medición de omisiones |
| EC-03 | TB-US-03 | Pendiente | Sin evidencia To-Be | No documentados | Implementar y probar observaciones |
| EC-04 | TB-US-04 | Pendiente | Sin evidencia To-Be | No documentados | Feedback de guardado + prueba móvil/web |
| EC-05 | TB-US-05 | Pendiente | Sin evidencia To-Be | No documentados | Vista integrada + tareas cronometradas |
| EC-06 | TB-US-06 | Pendiente | Sin evidencia To-Be | No documentados | Filtros y jerarquía + comparación A/B |
| EC-07 | TB-US-07 | Fusionado y desplegado: backend #17 + web #6 (30/11/2026) | Pruebas automatizadas y E2E local con capturas | No documentados | Prueba en producción con cuentas sintéticas y sesiones con participantes |
| EC-08 | TB-US-08 | Fusionado y desplegado: backend #16 + #17 (30/11/2026) | Captura de signos vitales; pruebas de falsificación/permisos (auto y local) | No documentados | Prueba en producción con cuentas sintéticas + cuestionario TAR |
| EC-09 | TB-US-09 | Pendiente | Sin evidencia To-Be | No documentados | Dashboard y tiempos de consulta |
| EC-10 | TB-US-10 | Pendiente | Sin analítica de producto documentada | No documentados | Instrumentar y probar eventos 8.2.8 |
| EC-11 | TB-US-11 | Pendiente | Solo correcciones de auditoría externa | No documentados | Variante To-Be y test comprensión/CTA |
| EC-12 | TB-US-12 | Pendiente | Sin evidencia To-Be | No documentados | Material de planes y entrevistas institucionales |

## 8.2. Experiment Design

El diseño del experimento define qué se va a probar, con qué medidas y bajo qué condiciones, antes de recolectar cualquier dato. Su propósito es que cada experimento de NursePulse parta de una hipótesis clara, específica y medible, de modo que el resultado permita decidir si una funcionalidad se mantiene, se ajusta o se descarta.

Las hipótesis de esta sección no se inventan desde cero: provienen de los *Lean UX Hypothesis Statements* H-01 a H-08 de la sección 1.2.2.3, que a su vez se apoyan en los supuestos de la sección 1.2.2.2. Los umbrales numéricos se vinculan, cuando corresponde, con los Business Goals SMART de la sección 3.4 (BG-02: validación del traspaso SBAR en al menos 3 instituciones; BG-03: reducción de 30 % en el tiempo de búsqueda de información clínica; BG-05: 85 % de trazabilidad completa).

Como se indicó en el Capítulo I, **los valores cuantitativos son objetivos provisionales**: se ajustarán cuando se obtenga una línea base mediante las primeras sesiones con usuarios. Esta sección describe el **diseño**; la ejecución y los resultados se documentarán en la sección 8.3 y no se anticipan aquí.

### 8.2.1. Hypotheses.

Cada hipótesis se expresa con cuatro elementos: la **pregunta** que se quiere responder, la **creencia** del equipo que la origina, la **hipótesis** con su umbral medible y la **hipótesis nula** que se asume cierta hasta que la evidencia indique lo contrario. Para cada una se indica el identificador de la hipótesis Lean UX de la que proviene.

**H-01 — Traspaso de turno mediante SBAR**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿El personal de enfermería cardiovascular comunicará información más completa durante un cambio de turno si usa un formulario digital estructurado con SBAR que si usa un mensaje no estructurado? |
| Creencia | La comunicación no estructurada durante un cambio de turno puede provocar omisiones, y un formulario basado en SBAR ayuda a estructurar la entrega de información. |
| Hipótesis | Creemos que, al usar el formulario SBAR de NursePulse, el personal de enfermería omitirá menos elementos relevantes del traspaso porque el formulario exige completar situación, antecedentes, evaluación y recomendación, evidenciado por una tasa de omisión al menos 15 puntos porcentuales menor que con un mensaje libre. |
| Hipótesis nula | La tasa de omisión con el formulario SBAR será menos de 15 puntos porcentuales menor que con un mensaje libre, por lo que estructurar el traspaso no mejora de forma relevante su completitud. |

**H-02 — Registro de signos vitales**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿El personal de enfermería completará correctamente el registro de signos vitales en NursePulse, sin omitir campos esenciales, en escenarios simulados de atención? |
| Creencia | El registro digital de signos vitales puede facilitar la toma de mediciones y reducir la dependencia de registros complementarios. |
| Hipótesis | Creemos que al menos el 90 % de los registros de signos vitales se completarán correctamente a la primera, con una omisión de campos esenciales de 5 % o menos, porque el formulario muestra el rango válido de cada medición, evidenciado por una tasa de finalización correcta igual o superior al 90 %. |
| Hipótesis nula | La tasa de finalización correcta será inferior al 90 %, por lo que el formulario no resulta lo bastante claro para registrar las mediciones sin errores ni omisiones. |

**H-03 — Consulta de evolución clínica**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿Los médicos especialistas cardiovasculares localizarán más rápido la información reciente de un paciente con una vista resumida de evolución que con datos distribuidos en secciones separadas? |
| Creencia | La fragmentación de la información aumenta el tiempo necesario para completar tareas de consulta, y una vista resumida facilita encontrar lo relevante. |
| Hipótesis | Creemos que el tiempo medio para localizar la información solicitada será al menos 30 % menor con la vista de seguimiento del paciente de NursePulse que con una vista donde los datos están separados, sin aumentar las respuestas incorrectas, evidenciado por una reducción del tiempo medio de localización de 30 % o más. |
| Hipótesis nula | La reducción del tiempo medio de localización será inferior al 30 %, o las respuestas incorrectas aumentarán, por lo que la vista resumida no mejora de forma relevante la consulta. |

**H-04 — Trazabilidad clínica**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿Los profesionales clínicos podrán identificar quién realizó una acción, cuándo y sobre qué registro al revisar el historial y la auditoría de NursePulse? |
| Creencia | Los usuarios necesitan saber quién realizó determinados registros y cuándo ocurrieron, y mostrar responsable, fecha y hora genera confianza en los datos. |
| Hipótesis | Creemos que al menos el 85 % de las respuestas sobre responsable, fecha, hora y registro involucrado serán correctas porque cada registro muestra esos datos, evidenciado por una tasa de respuestas correctas igual o superior al 85 %. |
| Hipótesis nula | La tasa de respuestas correctas será inferior al 85 %, por lo que mostrar responsable, fecha y hora no basta para reconstruir las acciones con facilidad. |

**H-05 — Alertas y eventos relevantes**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿Los usuarios clínicos reconocerán más rápido la alerta que requiere atención prioritaria si la lista de alertas tiene jerarquía visual (severidad, estado y filtros) que si se presenta sin priorización? |
| Creencia | La presentación visual de las alertas ayuda a reconocer la información que requiere atención. |
| Hipótesis | Creemos que el tiempo para identificar la alerta de mayor prioridad será al menos 30 % menor con la jerarquía visual de NursePulse, con una identificación correcta de al menos 90 %, evidenciado por la reducción del tiempo de reconocimiento y la tasa de acierto. |
| Hipótesis nula | La reducción del tiempo será inferior al 30 %, o la identificación correcta será inferior al 90 %, por lo que la jerarquía visual no mejora de forma relevante el reconocimiento de alertas. |

**H-06 — Aplicación móvil**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿El personal de enfermería realizará tareas de registro y consulta cerca del paciente con la aplicación móvil al menos igual de bien, y más rápido, que con la aplicación web en una estación de trabajo? |
| Creencia | Una aplicación móvil puede resultar útil para actividades realizadas cerca del paciente. |
| Hipótesis | Creemos que la aplicación móvil logrará una tasa de finalización de tareas no inferior a la de la web (margen de 10 puntos porcentuales) y un tiempo al menos 20 % menor, sin más errores, evidenciado por ambas medidas en el mismo conjunto de tareas. |
| Hipótesis nula | La tasa de finalización móvil será más de 10 puntos porcentuales inferior a la de la web, o el ahorro de tiempo será menor al 20 %, por lo que la aplicación móvil no aporta valor adicional en ese escenario. |

**H-07 — Landing Page**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿Los visitantes comprenderán qué problema resuelve NursePulse y encontrarán por su cuenta cómo solicitar información después de explorar la Landing Page? |
| Creencia | Una Landing Page con propuesta de valor clara, funcionalidades principales y llamados a la acción permite que el visitante comprenda el producto. |
| Hipótesis | Creemos que al menos el 70 % de los visitantes explicará correctamente la finalidad de NursePulse y al menos el 80 % localizará sin ayuda la acción para solicitar información, evidenciado por ambas tasas de comprensión y localización. |
| Hipótesis nula | La tasa de comprensión será inferior al 70 % o la de localización inferior al 80 %, por lo que la Landing Page no comunica con claridad la propuesta de valor. |

**H-08 — Adopción institucional**

| Elemento | Descripción |
| :--- | :--- |
| Pregunta | ¿Los representantes de instituciones de salud entenderán que NursePulse es una herramienta complementaria, y no un reemplazo de su sistema hospitalario, y mostrarán interés en evaluarla? |
| Creencia | Presentar NursePulse como una herramienta digital complementaria enfocada en comunicación, trazabilidad y seguimiento cardiovascular facilita su comprensión y su evaluación. |
| Hipótesis | Creemos que al menos el 70 % de los representantes institucionales entrevistados diferenciará correctamente el alcance de NursePulse frente a un HIS o EHR, y que al menos 3 instituciones mostrarán interés en evaluarlo en un escenario definido, evidenciado por ambas condiciones (BG-02). |
| Hipótesis nula | Menos del 70 % diferenciará correctamente el alcance, o menos de 3 instituciones mostrarán interés, por lo que el planteamiento actual no logra una adopción inicial. |

### 8.2.2. Domain Business Metrics.

Cada hipótesis se evalúa con una métrica de dominio. La tabla indica qué mide, cómo se calcula, cómo se recolecta y cuál es la meta que respalda la hipótesis.

| Métrica | Descripción | Fórmula / Método de cálculo | Técnica de recolección | Meta deseada |
| :--- | :--- | :--- | :--- | :--- |
| **M-01** Tasa de omisión SBAR | Porcentaje de elementos relevantes del traspaso que no se comunican. | (Elementos omitidos / Elementos relevantes del escenario) × 100 | Lista de verificación aplicada por el equipo sobre cada traspaso simulado | ≥ 15 puntos porcentuales menos que el mensaje libre |
| **M-02** Tasa de finalización correcta de signos vitales | Porcentaje de registros completados sin errores ni campos esenciales omitidos. | (Registros correctos a la primera / Registros intentados) × 100 | Observación de escenarios simulados y registro de los datos guardados | ≥ 90 % |
| **M-03** Tiempo de localización de información | Tiempo para encontrar un dato clínico solicitado y reducción frente a la vista de control. | ((Tiempo control − Tiempo NursePulse) / Tiempo control) × 100 | Cronometraje por tarea y verificación de la respuesta | ≥ 30 % de reducción |
| **M-04** Tasa de respuestas correctas de trazabilidad | Porcentaje de preguntas sobre responsable, fecha, hora y registro respondidas correctamente. | (Respuestas correctas / Respuestas totales) × 100 | Cuestionario de escenario sobre el historial y la auditoría | ≥ 85 % |
| **M-05** Tiempo y acierto en reconocimiento de alertas | Tiempo para identificar la alerta de mayor prioridad y si fue la correcta. | Tiempo hasta la primera selección; (Aciertos / Intentos) × 100 | Cronometraje y registro de la alerta elegida | ≥ 30 % menos tiempo y ≥ 90 % de acierto |
| **M-06** Eficiencia de tareas móvil vs. web | Tasa de finalización y tiempo por tarea en móvil frente a web. | (Tareas completadas / Tareas intentadas) × 100 y reducción porcentual del tiempo | Observación cronometrada con las mismas tareas en ambos dispositivos | Finalización no inferior (margen 10 pp) y ≥ 20 % menos tiempo |
| **M-07** Comprensión de la propuesta de valor | Porcentaje de visitantes que explica la finalidad del producto y encuentra el llamado a la acción. | (Visitantes que explican y localizan / Visitantes observados) × 100 | Prueba de comprensión con una pregunta abierta y una tarea | ≥ 70 % explican y ≥ 80 % localizan |
| **M-08** Diferenciación de alcance e interés institucional | Porcentaje que diferencia a NursePulse de un HIS y número de instituciones interesadas. | (Representantes que diferencian / Entrevistados) × 100; recuento de instituciones | Entrevista guiada y escenario de evaluación | ≥ 70 % y ≥ 3 instituciones |

### 8.2.3. Measures.

Esta sección define las medidas que reúnen la evidencia para aceptar o refutar cada hipótesis. Se priorizan medidas cuantificables, comparables entre la condición experimental y la de control, y recolectables con herramientas que el proyecto ya tiene o puede incorporar sin costo (ver 8.2.6). Cada medida responde a una métrica de dominio de la sección 8.2.2.

**Medidas seleccionadas:**

* **SBAR Omission Rate (SOR)**
  * Propósito: medir cuántos elementos relevantes del traspaso de turno se omiten con SBAR y con un mensaje libre.
  * Indicador esperado: al menos 15 puntos porcentuales menos de omisión con SBAR.
  * Método: lista de verificación de los elementos definidos para cada escenario, aplicada a cada traspaso simulado.

* **Vital Signs Completion Rate (VCR)**
  * Propósito: medir cuántos registros de signos vitales se completan correctamente a la primera.
  * Indicador esperado: al menos 90 % de registros correctos y 5 % o menos de campos esenciales omitidos.
  * Método: observación de escenarios simulados y revisión de los datos guardados.

* **Clinical Information Retrieval Time (CIRT)**
  * Propósito: medir el tiempo que toma localizar información reciente de un paciente.
  * Indicador esperado: reducción del tiempo medio de al menos 30 % frente a la vista de control, sin aumentar las respuestas incorrectas.
  * Método: cronometraje por tarea con verificación de la respuesta.

* **Traceability Accuracy Rate (TAR)**
  * Propósito: medir si el usuario reconstruye correctamente quién hizo qué y cuándo.
  * Indicador esperado: al menos 85 % de respuestas correctas.
  * Método: cuestionario de escenario sobre el historial del paciente y la auditoría.

* **Priority Alert Recognition Time (PART)**
  * Propósito: medir cuánto tarda el usuario en identificar la alerta que requiere atención prioritaria y si acierta.
  * Indicador esperado: al menos 30 % menos de tiempo y 90 % de acierto.
  * Método: cronometraje y registro de la alerta seleccionada en una lista con y sin jerarquía visual.

* **Mobile Task Efficiency (MTE)**
  * Propósito: comparar tasa de finalización y tiempo de las mismas tareas en la aplicación móvil y en la web.
  * Indicador esperado: finalización no inferior en más de 10 puntos porcentuales y al menos 20 % menos de tiempo.
  * Método: observación cronometrada con un mismo guion de tareas.

* **Value Proposition Comprehension Rate (VPCR)**
  * Propósito: verificar que el visitante comprende qué resuelve NursePulse y encuentra cómo solicitar información.
  * Indicador esperado: al menos 70 % explica correctamente la finalidad y 80 % localiza la acción sin ayuda.
  * Método: prueba de comprensión con una pregunta abierta y una tarea de localización.

* **Scope Differentiation Rate (SDR)**
  * Propósito: verificar que los representantes institucionales entienden el alcance complementario de NursePulse y su interés en evaluarlo.
  * Indicador esperado: al menos 70 % diferencia el alcance y al menos 3 instituciones muestran interés.
  * Método: entrevista guiada y escenario de evaluación institucional.

* **System Usability Scale (SUS)** *(medida transversal)*
  * Propósito: obtener una valoración global de usabilidad de la web y de la aplicación móvil que acompañe a las medidas anteriores.
  * Indicador esperado: puntaje SUS igual o superior a 68, valor de referencia habitual para una usabilidad aceptable.
  * Método: cuestionario de 10 preguntas al terminar cada sesión.

### 8.2.4. Conditions.

Para cada pregunta se redacta una **condición experimental**, que introduce la funcionalidad de NursePulse para buscar evidencia a favor de la hipótesis, y una **condición de control**, que representa la práctica actual sin esa funcionalidad y supone que la hipótesis nula es cierta. Todas las sesiones usan **escenarios y datos simulados**, sin pacientes reales.

| Hipótesis | Condición experimental | Condición de control |
| :--- | :--- | :--- |
| **H-01** SBAR | Cada participante realiza traspasos simulados con el formulario SBAR de NursePulse (situación, antecedentes, evaluación y recomendación). Se espera una omisión al menos 15 puntos porcentuales menor que en el control. | Los mismos escenarios se comunican con un mensaje libre, como se hace hoy por mensajería o de forma verbal. La diferencia de omisión es menor a 15 puntos porcentuales. |
| **H-02** Signos vitales | Los participantes registran las mediciones de un escenario en el formulario de signos vitales, que muestra el rango válido de cada campo. Al menos 90 % de los registros se completan correctamente. | Los participantes anotan las mismas mediciones en el formato que usan actualmente (papel o planilla). La tasa de registros correctos es inferior al 90 %. |
| **H-03** Evolución clínica | Los médicos responden preguntas sobre un paciente usando la vista de seguimiento de NursePulse (historial de signos vitales, alertas y diagnóstico). El tiempo medio es al menos 30 % menor. | Los médicos responden las mismas preguntas consultando los datos en secciones separadas. La reducción del tiempo es inferior al 30 %. |
| **H-04** Trazabilidad | Los participantes revisan el historial y la auditoría de NursePulse, que muestran responsable, fecha y hora, y responden sobre quién hizo qué y cuándo. Al menos 85 % de respuestas correctas. | Los participantes responden las mismas preguntas con registros que no muestran esos datos. Menos de 85 % de respuestas correctas. |
| **H-05** Alertas | Los participantes identifican la alerta prioritaria en una lista con severidad, estado y filtros. El tiempo es al menos 30 % menor y el acierto de 90 % o más. | Los participantes identifican la alerta prioritaria en una lista plana, sin jerarquía visual. La reducción es inferior al 30 % o el acierto inferior al 90 %. |
| **H-06** Móvil | Los participantes realizan tareas de registro y consulta con la aplicación móvil. La finalización no es inferior en más de 10 puntos porcentuales y el tiempo es al menos 20 % menor. | Los participantes realizan las mismas tareas con la aplicación web en una estación de trabajo. |
| **H-07** Landing | Los visitantes exploran la Landing Page y se les pide explicar la finalidad del producto y encontrar cómo solicitar información. Al menos 70 % y 80 % respectivamente. | Los visitantes observan una versión sin propuesta de valor ni llamados a la acción destacados. Las tasas son inferiores a esos umbrales. |
| **H-08** Adopción institucional | Se presenta NursePulse como herramienta complementaria y se pide a cada representante describir su alcance y su interés. Al menos 70 % lo diferencia de un HIS y al menos 3 instituciones se interesan. | Se presenta una descripción genérica de plataforma de gestión clínica. Menos de 70 % diferencia el alcance o menos de 3 instituciones se interesan. |

### 8.2.5. Scale Calculations and Decisions.

Cada hipótesis se asocia con un indicador de éxito y con tres zonas de decisión. El resultado se considera **favorable** cuando la métrica alcanza el valor objetivo, **inconcluso** cuando queda entre el mínimo aceptable y el objetivo, y **desfavorable** cuando queda por debajo del mínimo, caso en el que se revisa la estrategia. Un nivel **excelente** corresponde a superar el objetivo por 25 % o más.

Todas las pruebas usan un **nivel de significación de 5 %** y un **poder estadístico de 80 %**. Los tamaños de muestra se calcularon así: para una proporción frente a un umbral, la aproximación normal de una cola; para dos proporciones, la aproximación normal de dos colas; y para comparaciones de tiempos con los mismos participantes (diseño pareado), una prueba *t* con tamaño de efecto grande (d = 0,8), añadiendo 2 participantes por usar la distribución *t*.

**H-01 — Traspaso de turno mediante SBAR**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | La omisión con SBAR será al menos 15 puntos porcentuales menor que con mensaje libre. |
| Hipótesis nula | La diferencia será menor a 15 puntos porcentuales. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | 15 puntos porcentuales (supuesto de partida: 30 % de omisión en el control y 15 % con SBAR). |
| Cantidad de evidencia necesaria | 121 elementos evaluados por condición. Con 8 elementos relevantes por traspaso (2 por cada componente de SBAR) equivalen a unos 15 traspasos por condición; como los elementos de un mismo traspaso no son independientes, se analizarán por traspaso. |
| Criterio para validar H1 | Diferencia de omisión ≥ 15 puntos porcentuales. |
| Criterio para validar H0 | Diferencia < 8 puntos porcentuales. |
| Resultado inconcluso | Entre 8 y 15 puntos porcentuales. |

**H-02 — Registro de signos vitales**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | Al menos 90 % de los registros se completan correctamente a la primera. |
| Hipótesis nula | La tasa de finalización correcta es inferior al 90 %. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | 10 puntos porcentuales (mínimo aceptable 80 %). |
| Cantidad de evidencia necesaria | 83 intentos de registro. Con 5 escenarios por participante equivalen a unos 17 participantes. |
| Criterio para validar H1 | Tasa de finalización correcta ≥ 90 %. |
| Criterio para validar H0 | Tasa de finalización correcta < 80 %. |
| Resultado inconcluso | Entre 80 % y 90 %. |

**H-03 — Consulta de evolución clínica**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | El tiempo medio de localización se reduce al menos 30 % con la vista de seguimiento. |
| Hipótesis nula | La reducción es inferior al 30 % o aumentan las respuestas incorrectas. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | Reducción de 30 % del tiempo (tamaño de efecto grande, d = 0,8). |
| Cantidad de evidencia necesaria | 15 participantes, cada uno con ambas vistas (diseño pareado), alternando el orden. |
| Criterio para validar H1 | Reducción ≥ 30 % con diferencia significativa y sin aumento de respuestas incorrectas. |
| Criterio para validar H0 | Reducción < 15 % o aumento de respuestas incorrectas. |
| Resultado inconcluso | Reducción entre 15 % y 30 %. |

**H-04 — Trazabilidad clínica**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | Al menos 85 % de las respuestas sobre responsable, fecha y hora son correctas. |
| Hipótesis nula | La tasa de respuestas correctas es inferior al 85 %. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | 15 puntos porcentuales (mínimo aceptable 70 %). |
| Cantidad de evidencia necesaria | 50 respuestas. Con 5 preguntas por participante equivalen a 10 participantes. |
| Criterio para validar H1 | Respuestas correctas ≥ 85 %. |
| Criterio para validar H0 | Respuestas correctas < 70 %. |
| Resultado inconcluso | Entre 70 % y 85 %. |

**H-05 — Alertas y eventos relevantes**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | El tiempo para identificar la alerta prioritaria se reduce al menos 30 % con la jerarquía visual y el acierto es de al menos 90 %. |
| Hipótesis nula | La reducción es inferior al 30 % o el acierto es inferior al 90 %. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | Reducción de 30 % del tiempo (d = 0,8); para el acierto, 15 puntos porcentuales sobre un mínimo de 75 %. |
| Cantidad de evidencia necesaria | 15 participantes con ambas listas (pareado) para el tiempo, y 42 intentos para el acierto, que se cubren con 3 intentos por participante. |
| Criterio para validar H1 | Reducción de tiempo ≥ 30 % y acierto ≥ 90 %. |
| Criterio para validar H0 | Reducción < 15 % o acierto < 75 %. |
| Resultado inconcluso | Cualquier otro caso entre esos valores. |

**H-06 — Aplicación móvil**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | La finalización móvil no es inferior a la de la web en más de 10 puntos porcentuales y el tiempo es al menos 20 % menor. |
| Hipótesis nula | La finalización móvil es más de 10 puntos porcentuales inferior o el ahorro de tiempo es menor al 20 %. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | Reducción de 20 % del tiempo y margen de no inferioridad de 10 puntos porcentuales. |
| Cantidad de evidencia necesaria | 15 participantes que realicen el mismo guion en móvil y en web (pareado). |
| Criterio para validar H1 | Ambas condiciones se cumplen y no hay más errores en móvil. |
| Criterio para validar H0 | Finalización móvil más de 10 puntos porcentuales inferior o ahorro de tiempo < 10 %. |
| Resultado inconcluso | Ahorro de tiempo entre 10 % y 20 %, o evidencia insuficiente sobre la finalización. |

**H-07 — Landing Page**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | Al menos 70 % explica correctamente la finalidad y 80 % localiza la acción sin ayuda. |
| Hipótesis nula | La comprensión es inferior al 70 % o la localización inferior al 80 %. |
| Nivel de significación | 5 %. |
| Poder estadístico | 80 %. |
| MDE | 20 puntos porcentuales (mínimo aceptable 50 % de comprensión). |
| Cantidad de evidencia necesaria | 37 visitantes. |
| Criterio para validar H1 | Comprensión ≥ 70 % y localización ≥ 80 %. |
| Criterio para validar H0 | Comprensión < 50 %. |
| Resultado inconcluso | Comprensión entre 50 % y 70 %. |

**H-08 — Adopción institucional**

| Elemento | Descripción |
| :--- | :--- |
| Hipótesis | Al menos 70 % diferencia el alcance frente a un HIS y al menos 3 instituciones muestran interés (BG-02). |
| Hipótesis nula | Menos de 70 % diferencia el alcance o menos de 3 instituciones muestran interés. |
| Nivel de significación | No aplica una prueba estadística: es un estudio cualitativo y descriptivo. |
| Poder estadístico | No aplica. |
| MDE | No aplica. |
| Cantidad de evidencia necesaria | Entre 5 y 8 entrevistas institucionales, hasta que las respuestas dejen de aportar objeciones nuevas. |
| Criterio para validar H1 | Al menos 70 % de diferenciación correcta y 3 o más instituciones interesadas. |
| Criterio para validar H0 | Menos de 50 % de diferenciación correcta o menos de 2 instituciones interesadas. |
| Resultado inconcluso | Cualquier caso intermedio. |

**Consideraciones sobre las muestras.** Las cifras anteriores son el mínimo para decidir con la confianza indicada. El proyecto trabaja con recursos de un equipo universitario, por lo que el primer ciclo puede contar con menos participantes. En ese caso los resultados se presentarán como **exploratorios**, con su intervalo de confianza, y se ampliarán en un segundo ciclo antes de tomar decisiones definitivas. Antes de la primera sesión se medirá una **línea base** para confirmar o corregir los supuestos de partida (por ejemplo, el 30 % de omisión del control en H-01).

### 8.2.6. Methods Selection.

Para recolectar las medidas se compararon herramientas gratuitas o ya presentes en el proyecto. Se eligió una combinación que cubre la observación del comportamiento en la web, la analítica de la aplicación móvil, la salud del sistema, la calidad web y la percepción de los usuarios.

| Herramienta | Microsoft Clarity | Firebase Analytics | Grafana Cloud | Lighthouse | Cuestionario SUS (Google Forms) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Precio** | Gratuito | Gratuito | Plan gratuito con límites mensuales | Gratuito (código abierto) | Gratuito |
| **Capacidad de análisis** | Grabaciones de sesión y mapas de calor de la aplicación web y de la Landing Page | Eventos, pantallas y embudos de la aplicación móvil Flutter | Métricas del backend (JVM y HTTP) y paneles de disponibilidad | Rendimiento, accesibilidad, buenas prácticas y SEO de una página | Puntaje de usabilidad percibida y comentarios abiertos |
| **Sencillez** | Se agrega con un script y no requiere configuración avanzada | Se integra con un paquete de Flutter y un proyecto de Firebase | Ya configurado: el backend exporta métricas por OTLP | Ya integrado en el pipeline del frontend | Formulario sin instalación |
| **Ventajas** | Muestra cómo interactúa el usuario con alertas, SBAR y la vista del paciente sin cambiar el código de negocio | El proyecto ya usa Firebase App Distribution, por lo que el proyecto de Firebase existe | Permite relacionar el uso con la salud del sistema durante las sesiones | Mide objetivamente la calidad de la Landing Page y de la pantalla de inicio de sesión | Permite comparar la percepción de enfermería, médicos y administradores |
| **Limitaciones** | Debe enmascarar los datos del paciente y usarse solo con datos simulados | Requiere agregar el SDK y definir los eventos (8.2.8) | No mide comportamiento de usuario, solo infraestructura | Solo evalúa páginas individuales, no flujos | Depende de que el participante responda |
| **Hipótesis que respalda** | H-03, H-05, H-07 | H-02, H-06 | Contexto de todas | H-07 | Todas (transversal) |

Además de estas herramientas externas, el sistema ya cuenta con una fuente propia de datos: la **tabla de auditoría** del backend, que registra la acción, el usuario, la entidad y la fecha y hora de cada operación. Sirve para respaldar H-04 (trazabilidad) y para verificar qué acciones realizó cada participante durante una sesión.

**Evidencia de ejecución de los métodos**

Solo se indica como ejecutado lo que existe hoy en el proyecto. El resto queda como planificado para la sección 8.3, donde se documentarán las fechas y los resultados reales.

| Herramienta | Métrica asociada | Estado | Evidencia |
| :--- | :--- | :--- | :--- |
| Lighthouse | H-07: calidad de la interfaz web | Ejecutado en el pipeline `Frontend CI` contra la pantalla de inicio de sesión desplegada | Reporte y análisis en el Capítulo VI (sección 6.1.4) |
| Grafana Cloud | Contexto de salud del sistema | Ejecutado: el backend exporta métricas desde producción (TS-09) | Descripción y paneles en el Capítulo VII (sección 7.4) |
| Tabla de auditoría del backend | H-04: trazabilidad | Disponible: se registra cada operación de las aplicaciones | Historia US-35 y su prueba (Capítulo VI, sección 6.1.5) |
| Microsoft Clarity | H-03, H-05, H-07 | Planificado: aún no está instalado | Se documentará en 8.3 |
| Firebase Analytics | H-02, H-06 | Planificado: aún no está instalado | Se documentará en 8.3 |
| Cuestionario SUS | Todas | Planificado: aún no se ha aplicado | Se documentará en 8.3 |

### 8.2.7. Data Analysis: Goals, KPIs and Metrics Selection.

Esta sección vincula los objetivos de negocio con los indicadores que se analizarán. Parte de los Business Goals de la sección 3.4, define el KPI de cada uno, las métricas que lo alimentan y la fuente de datos. Se separan los indicadores de la **aplicación web** y de la **aplicación móvil**, y siempre que es posible se segmentan por rol (enfermería, médico y administrador).

#### Web

| Objetivo | KPI | Métricas que lo alimentan | Fuente de datos | Segmento |
| :--- | :--- | :--- | :--- | :--- |
| Reducir el tiempo de búsqueda de información clínica (BG-03) | Reducción del tiempo de localización | M-03 (CIRT) | Cronometraje y grabaciones de sesión | Médico |
| Lograr traspasos más completos (BG-02) | Tasa de omisión SBAR | M-01 (SOR) | Lista de verificación y tabla de auditoría | Enfermería |
| Garantizar trazabilidad de los registros (BG-05) | Tasa de respuestas correctas de trazabilidad | M-04 (TAR) | Cuestionario de escenario y auditoría | Médico y administrador |
| Reconocer rápido la alerta prioritaria | Tiempo y acierto en la primera alerta | M-05 (PART) | Cronometraje y eventos de la lista de alertas | Enfermería y médico |
| Captar interesados desde la Landing Page (BG-01) | Comprensión de la propuesta y clics en el llamado a la acción | M-07 (VPCR) | Grabaciones de sesión, mapas de calor y reporte de Lighthouse | Visitantes |
| Validar la adopción institucional (BG-02) | Instituciones interesadas | M-08 (SDR) | Entrevistas | Representantes institucionales |
| Evaluar la usabilidad general | Puntaje SUS | SUS | Cuestionario | Todos los roles |

#### Mobile

| Objetivo | KPI | Métricas que lo alimentan | Fuente de datos | Segmento |
| :--- | :--- | :--- | :--- | :--- |
| Registrar signos vitales sin errores cerca del paciente (BG-04) | Tasa de finalización correcta | M-02 (VCR) | Eventos de Firebase Analytics y observación | Enfermería |
| Comprobar el valor del dispositivo móvil | Eficiencia móvil frente a web | M-06 (MTE) | Observación cronometrada y eventos | Enfermería |
| Reducir omisiones en traspasos desde el móvil (BG-02) | Tasa de omisión SBAR en móvil | M-01 (SOR) | Lista de verificación y auditoría | Enfermería |
| Atender alertas a tiempo | Tiempo hasta atender la alerta | M-05 (PART) | Eventos de la lista de alertas | Enfermería y médico |
| Medir la salud de la aplicación | Sesiones sin error | Sesiones, errores y tiempo de respuesta del backend | Firebase Analytics y Grafana Cloud | Todos los roles |

Los tableros se construirán en la sección 8.3, cuando existan datos de las sesiones. Hasta entonces no se incluyen capturas, porque no hay datos reales que mostrar.

### 8.2.8. Web and Mobile Tracking Plan.

El objetivo del plan de seguimiento es registrar, en la aplicación web y en la móvil, los eventos mínimos necesarios para calcular las métricas de la sección 8.2.2 durante los experimentos y, después, para seguir el uso real de NursePulse. El seguimiento se hará en dos etapas.

**1. Línea base y experimentos controlados**

- **Qué se recopila:** los eventos de la tabla siguiente en sesiones con escenarios simulados, junto con el cronometraje y el cuestionario SUS.
- **Para qué:** establecer la línea base de cada métrica y confirmar o corregir los umbrales provisionales de la sección 8.2.5.
- **Análisis:** comparación entre la condición experimental y la de control de cada hipótesis.

**2. Seguimiento continuo**

- **Métricas de uso:** usuarios activos, sesiones, tareas completadas y errores, segmentados por rol y por dispositivo.
- **Retención:** proporción de usuarios que regresan a la aplicación en semanas sucesivas.
- **Informes periódicos:** un resumen con los hallazgos y los ajustes recomendados, para iterar el producto con evidencia.

**Estado actual.** NursePulse **todavía no tiene una herramienta de analítica de producto instalada** (ni en la web ni en la móvil). Lo que sí existe hoy es la tabla de auditoría del backend, que ya recibe las operaciones de las aplicaciones: creación, actualización, consulta, registro de signos vitales, traspaso SBAR, alerta generada y alerta atendida. Los eventos marcados como "Nuevo" deberán implementarse en la fase de experimentación.

**Convención de nombres.** Los eventos usan `snake_case`, empiezan por el módulo (por ejemplo `sbar_`, `vital_signs_`, `alert_`) y llevan siempre la propiedad `channel` con valor `web` o `mobile`, y `role` con el rol del usuario.

**Eventos de la aplicación web**

| Evento | Cuándo se dispara | Propiedades principales | Métrica / hipótesis | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `sign_in_succeeded` | El usuario inicia sesión | `role` | Contexto | Nuevo |
| `sbar_form_opened` | Se abre el formulario SBAR | `role` | M-01 / H-01 | Nuevo |
| `sbar_submitted` | Se guarda un traspaso | `fields_completed`, `duration_ms` | M-01 / H-01 | Parcial: la auditoría registra el traspaso |
| `vital_signs_form_opened` | Se abre el formulario de signos vitales | `role` | M-02 / H-02 | Nuevo |
| `vital_signs_submitted` | Se guardan signos vitales | `validation_errors`, `duration_ms` | M-02 / H-02 | Parcial: la auditoría registra el registro |
| `patient_monitoring_opened` | Se abre la ficha de seguimiento | `patient_ref` | M-03 / H-03 | Nuevo |
| `info_found` | El participante marca que localizó el dato pedido | `task_id`, `duration_ms` | M-03 / H-03 | Nuevo |
| `audit_log_viewed` | Se consulta la auditoría | `patient_filter_used` | M-04 / H-04 | Parcial: la auditoría registra la consulta |
| `alert_list_viewed` | Se abre la lista de alertas | `filter` | M-05 / H-05 | Nuevo |
| `alert_first_opened` | Se abre la primera alerta | `severity`, `duration_ms` | M-05 / H-05 | Nuevo |
| `alert_attended` | Se atiende una alerta | `severity` | M-05 / H-05 | Parcial: la auditoría registra la atención |
| `landing_cta_clicked` | Se pulsa el llamado a la acción de la Landing Page | `cta_id` | M-07 / H-07 | Nuevo |

**Eventos de la aplicación móvil**

| Evento | Cuándo se dispara | Propiedades principales | Métrica / hipótesis | Estado |
| :--- | :--- | :--- | :--- | :--- |
| `app_opened` | Se abre la aplicación | `role` | Contexto | Nuevo |
| `sbar_submitted` | Se guarda un traspaso | `fields_completed`, `duration_ms` | M-01 / H-01, H-06 | Parcial: la auditoría registra el traspaso |
| `vital_signs_form_opened` | Se abre el formulario de signos vitales | `role` | M-02 / H-02, H-06 | Nuevo |
| `vital_signs_submitted` | Se guardan signos vitales | `validation_errors`, `duration_ms` | M-02 / H-02, H-06 | Parcial: la auditoría registra el registro |
| `task_completed` | Se completa una tarea del guion | `task_id`, `duration_ms` | M-06 / H-06 | Nuevo |
| `alert_attended` | Se atiende una alerta | `severity`, `duration_ms` | M-05 / H-05 | Parcial: la auditoría registra la atención |
| `app_error` | Ocurre un error no controlado | `screen`, `error_type` | Salud de la aplicación | Nuevo |

**Privacidad.** Ningún evento incluye nombres, documentos ni otros datos que identifiquen a un paciente: cuando hace falta referirse a uno se usa una referencia seudónima (`patient_ref`). Las sesiones experimentales se realizan con **datos simulados**, y cualquier grabación de pantalla debe enmascarar los campos de datos clínicos. Esto es coherente con la Ley N.° 29733, de Protección de Datos Personales, que rige en el Perú.


## 8.3. Experimentation

La fase de *Experimentation* de NursePulse tiene como finalidad transformar los hallazgos obtenidos durante el análisis del estado actual (*As-Is*), las entrevistas de validación y el diseño experimental en propuestas concretas de mejora del producto digital. Esta etapa permite relacionar las necesidades identificadas en los usuarios con nuevas historias de usuario y un Product Backlog actualizado, orientado a generar evidencia sobre el valor de las funcionalidades propuestas.

El punto de partida de esta fase corresponde a los resultados documentados en los capítulos anteriores. En el Capítulo III se establecieron las historias de usuario y los requisitos funcionales del producto. En el Capítulo V se documentó la implementación de la Landing Page, la aplicación web desarrollada en Angular, la aplicación móvil en Flutter y los servicios RESTful implementados mediante Spring Boot. Posteriormente, el Capítulo VI permitió identificar oportunidades de mejora mediante pruebas y entrevistas de validación, mientras que el Capítulo VII describió las prácticas DevOps utilizadas durante el desarrollo.

A partir de estos antecedentes, la sección 8.1 permitió identificar y priorizar preguntas de investigación. Asimismo, en la sección 8.2 se definieron ocho hipótesis experimentales, sus métricas de dominio, condiciones de evaluación, criterios de escala y mecanismos de recolección de información.

Las principales oportunidades de mejora identificadas son:

- Mejorar la completitud de los traspasos clínicos mediante la estructura SBAR, reduciendo la necesidad de ingresar repetidamente información existente.
- Facilitar el registro de signos vitales y proporcionar retroalimentación clara sobre el resultado del guardado.
- Optimizar la consulta de información clínica mediante vistas resumidas y tendencias temporales.
- Fortalecer la trazabilidad y confiabilidad de los registros mediante una identificación verificable del usuario responsable.
- Mejorar la priorización, visualización y gestión segura de alertas clínicas.
- Incrementar la eficiencia de las actividades realizadas desde la aplicación móvil.
- Mejorar la comprensión de la propuesta de valor y los mecanismos de contacto de la Landing Page.
- Facilitar la comprensión del modelo SaaS y su carácter complementario frente a los sistemas hospitalarios existentes.

Para estructurar las mejoras propuestas se consideran las ocho hipótesis del diseño experimental y sus métricas de dominio:

| Hipótesis | Área de evaluación | Métrica |
|---|---|---|
| H-01 | Traspaso de turno mediante SBAR | M-01: SBAR Omission Rate (SOR) |
| H-02 | Registro de signos vitales | M-02: Vital Signs Completion Rate (VCR) |
| H-03 | Consulta de evolución clínica | M-03: Clinical Information Retrieval Time (CIRT) |
| H-04 | Trazabilidad clínica | M-04: Traceability Accuracy Rate (TAR) |
| H-05 | Priorización de alertas | M-05: Priority Alert Recognition Time (PART) |
| H-06 | Eficiencia de la aplicación móvil | M-06: Mobile Task Efficiency (MTE) |
| H-07 | Comprensión de la Landing Page | M-07: Value Proposition Comprehension Rate (VPCR) |
| H-08 | Adopción institucional | M-08: Scope Differentiation Rate (SDR) |

La propuesta To-Be conserva el alcance general de NursePulse como plataforma de apoyo a los procesos de enfermería en clínicas privadas. La validación inicial se concentra en escenarios de hospitalización general, manteniendo a los profesionales de enfermería y coordinadores como usuarios principales, así como a los médicos y administradores autorizados como actores complementarios.

Las pruebas se diseñan utilizando datos clínicos sintéticos y escenarios controlados, sin involucrar información identificable de pacientes reales. De esta manera, se busca obtener evidencia útil respetando las responsabilidades éticas y profesionales del equipo.

La presente sección desarrolla las historias de usuario To-Be y su correspondiente Product Backlog. Las funcionalidades aquí descritas constituyen propuestas de mejora sujetas a implementación y validación experimental. Su inclusión no implica que se encuentren desarrolladas ni que las hipótesis hayan sido confirmadas.

---

### 8.3.1. To-Be User Stories

Las *To-Be User Stories* representan las funcionalidades y mejoras propuestas para la siguiente evolución de NursePulse, tomando como referencia los resultados del proceso de *Needfinding*, los hallazgos de las entrevistas de validación, la evaluación heurística y las hipótesis definidas en el apartado 8.2.

A diferencia de las historias originales, cuyo objetivo fue construir la primera versión funcional de la plataforma, las historias To-Be buscan mejorar los procesos existentes y atender problemas específicos identificados durante su evaluación.

Para conservar la trazabilidad con el Product Backlog original, las nuevas historias se identifican mediante el prefijo `TB-US`, seguido de un número correlativo. Los criterios de aceptación se redactan utilizando la estructura Gherkin *Given–When–Then*, expresada mediante **Dado, Cuando y Entonces**.

#### TB-US-01: Autocompletar antecedentes clínicos en el traspaso SBAR

| Campo | Descripción |
|---|---|
| Story ID | TB-US-01 |
| Epic | EP-02: Gestión de traspaso clínico SBAR |
| Prioridad | Alta |
| Hipótesis relacionada | H-01 |
| Métrica | M-01: SBAR Omission Rate |
| Historias originales | US-13, US-14, US-15 |

**User Story**

Como profesional de enfermería, deseo que el formulario de traspaso SBAR complete automáticamente los antecedentes clínicos disponibles del paciente para evitar registrar información repetida y facilitar una comunicación más completa durante el cambio de turno.

**Justificación**

Durante las entrevistas de validación y la evaluación heurística se identificó que la necesidad de ingresar nuevamente antecedentes clínicos puede aumentar el tiempo de documentación y provocar omisiones. Esta mejora aprovecha información previamente registrada en NursePulse, manteniendo la posibilidad de actualizar los datos relevantes para el turno.

**Criterios de aceptación**

**Escenario 1: Recuperación de antecedentes clínicos**

```gherkin
Dado que el paciente cuenta con información clínica registrada
Cuando el profesional de enfermería inicia un nuevo traspaso SBAR
Entonces el sistema presenta los antecedentes disponibles en el apartado correspondiente
```

**Escenario 2: Información clínica no disponible**

```gherkin
Dado que el paciente no cuenta con antecedentes previamente registrados
Cuando el usuario accede al formulario SBAR
Entonces el sistema permite completar manualmente la información faltante sin generar datos inexistentes
```

**Escenario 3: Actualización de la información**

```gherkin
Dado que los antecedentes han sido recuperados
Cuando el usuario modifica información para el traspaso actual
Entonces el sistema registra los datos del nuevo traspaso sin modificar automáticamente el historial clínico original
```

**Resultado esperado:** disminuir los elementos relevantes omitidos durante el traspaso y reducir la duplicidad de ingreso de información.

#### TB-US-02: Verificación de completitud del formulario SBAR

| Campo | Descripción |
|---|---|
| Story ID | TB-US-02 |
| Epic | EP-02: Gestión de traspaso clínico SBAR |
| Prioridad | Alta |
| Hipótesis relacionada | H-01 |
| Métrica | M-01: SBAR Omission Rate |
| Historias originales | US-13, US-15 |

**User Story**

Como profesional de enfermería, deseo visualizar el estado de completitud de los componentes del formulario SBAR para identificar información faltante antes de finalizar el traspaso de turno.

**Justificación**

El modelo SBAR constituye uno de los principales diferenciadores de NursePulse. La identificación de campos incompletos permite apoyar su uso estructurado y reducir la posibilidad de omitir información relevante durante una transferencia de responsabilidad asistencial.

**Criterios de aceptación**

**Escenario 1: Identificación de información faltante**

```gherkin
Dado que el usuario está completando un formulario SBAR
Cuando uno o más campos obligatorios permanecen incompletos
Entonces el sistema identifica visualmente los campos pendientes
```

**Escenario 2: Finalización del traspaso**

```gherkin
Dado que todos los campos obligatorios contienen información válida
Cuando el usuario confirma el traspaso
Entonces el sistema permite guardar el registro y muestra una confirmación de éxito
```

**Resultado esperado:** reducir al menos 15 puntos porcentuales la tasa de omisión frente a la condición de comunicación no estructurada, conforme al umbral propuesto en la sección 8.2.

#### TB-US-03: Registro de signos vitales con observaciones clínicas

| Campo | Descripción |
|---|---|
| Story ID | TB-US-03 |
| Epic | EP-03: Registro y seguimiento clínico |
| Prioridad | Alta |
| Hipótesis relacionada | H-02 |
| Métrica | M-02: Vital Signs Completion Rate |
| Historias originales | US-16, US-17 |

**User Story**

Como profesional de enfermería, deseo agregar observaciones clínicas al registrar los signos vitales de un paciente para complementar las mediciones con información contextual relevante para el seguimiento asistencial.

**Justificación**

Las entrevistas de validación identificaron la necesidad de agregar comentarios a los registros de signos vitales. El registro numérico permite documentar parámetros fisiológicos, pero no siempre refleja circunstancias relevantes para su interpretación, como las condiciones en las que se realizó una medición.

**Criterios de aceptación**

**Escenario 1: Registro con observaciones**

```gherkin
Dado que el usuario se encuentra en el formulario de signos vitales
Cuando ingresa mediciones válidas y una observación complementaria
Entonces el sistema guarda los valores y la observación asociados al paciente correspondiente
```

**Escenario 2: Registro sin observaciones**

```gherkin
Dado que el campo de observaciones es opcional
Cuando el usuario ingresa correctamente los signos vitales sin comentarios
Entonces el sistema permite guardar el registro
```

**Escenario 3: Validación de mediciones**

```gherkin
Dado que existe un valor fuera de los límites permitidos por el formulario
Cuando el usuario intenta guardar el registro
Entonces el sistema muestra el campo que requiere revisión sin descartar los demás datos ingresados
```

**Resultado esperado:** alcanzar una tasa de registros correctos a la primera de al menos 90 %, manteniendo una omisión de campos esenciales no superior al 5 %.

#### TB-US-04: Visualización del estado de guardado en la aplicación móvil

| Campo | Descripción |
|---|---|
| Story ID | TB-US-04 |
| Epic | EP-11: Plataforma y multiplataforma |
| Prioridad | Alta |
| Hipótesis relacionada | H-02, H-06 |
| Métricas | M-02: VCR; M-06: MTE |
| Historias originales | US-16, US-38 |

**User Story**

Como profesional de enfermería, deseo recibir una confirmación visual del estado de guardado de los registros realizados desde la aplicación móvil para saber si la información se almacenó correctamente y evitar registros duplicados.

**Justificación**

La evaluación de usabilidad identificó la ausencia de retroalimentación clara durante el registro móvil. Esta situación puede producir incertidumbre cuando el usuario presiona el botón de guardar, especialmente bajo condiciones de conectividad limitada.

**Criterios de aceptación**

**Escenario 1: Guardado exitoso**

```gherkin
Dado que el usuario ha completado correctamente un formulario
Cuando el servidor confirma la operación
Entonces la aplicación muestra un mensaje de guardado exitoso
```

**Escenario 2: Operación en proceso**

```gherkin
Dado que una solicitud de guardado se encuentra en ejecución
Cuando el usuario observa la pantalla
Entonces la aplicación presenta un indicador de procesamiento y evita envíos duplicados
```

**Escenario 3: Error de conexión**

```gherkin
Dado que el servidor no confirma el guardado
Cuando ocurre un error de conexión
Entonces el sistema informa que la operación no fue confirmada y permite recuperarla de manera controlada
```

**Resultado esperado:** mejorar la tasa de finalización de tareas móviles y reducir errores asociados a la incertidumbre del guardado.

Esta historia no presupone la existencia de un modo offline completo, cuya implementación requeriría un alcance técnico adicional.

#### TB-US-05: Visualización integrada de evolución clínica

| Campo | Descripción |
|---|---|
| Story ID | TB-US-05 |
| Epic | EP-05: Soporte a la toma de decisiones clínicas |
| Prioridad | Alta |
| Hipótesis relacionada | H-03 |
| Métrica | M-03: Clinical Information Retrieval Time |
| Historias originales | US-17, US-21, US-29 |

**User Story**

Como profesional clínico autorizado, deseo visualizar en una misma pantalla los signos vitales recientes, los eventos clínicos y las alertas del paciente para consultar su evolución sin navegar entre diferentes módulos.

**Justificación**

El análisis de entrevistas identificó que la fragmentación de información incrementa el esfuerzo necesario para consultar el estado reciente de los pacientes. Asimismo, en la evaluación heurística se señaló la ausencia de curvas de tendencia temporal de parámetros hemodinámicos.

**Criterios de aceptación**

**Escenario 1: Consulta de información consolidada**

```gherkin
Dado que el paciente cuenta con registros clínicos
Cuando el usuario autorizado accede a su vista de seguimiento
Entonces el sistema presenta los signos vitales, eventos y alertas disponibles en una vista integrada
```

**Escenario 2: Visualización de tendencias**

```gherkin
Dado que el paciente cuenta con múltiples mediciones registradas
Cuando el usuario selecciona un parámetro fisiológico
Entonces el sistema presenta su evolución temporal mediante una representación gráfica
```

**Escenario 3: Ausencia de registros**

```gherkin
Dado que no existen datos para el periodo seleccionado
Cuando el usuario consulta la evolución
Entonces el sistema informa que no hay registros disponibles, sin generar valores estimados
```

**Resultado esperado:** reducir al menos un 30 % el tiempo de localización de información clínica respecto a la condición de control, sin incrementar las respuestas incorrectas.

#### TB-US-06: Filtrado y priorización de alertas clínicas

| Campo | Descripción |
|---|---|
| Story ID | TB-US-06 |
| Epic | EP-09: Alertas clínicas |
| Prioridad | Alta |
| Hipótesis relacionada | H-05 |
| Métrica | M-05: Priority Alert Recognition Time |
| Historias originales | US-31, US-32, US-33 |

**User Story**

Como profesional de enfermería, deseo visualizar las alertas clínicas ordenadas y filtradas por severidad y estado para identificar rápidamente aquellas que requieren atención prioritaria.

**Justificación**

La evaluación heurística identificó sobrecarga visual y ausencia de filtros inmediatos en la consola de alertas. Esta situación puede dificultar el reconocimiento de eventos relevantes dentro de una lista extensa.

**Criterios de aceptación**

**Escenario 1: Priorización de alertas**

```gherkin
Dado que existen alertas de diferentes niveles de severidad
Cuando el usuario abre el listado
Entonces el sistema permite identificar visualmente las alertas de mayor prioridad
```

**Escenario 2: Aplicación de filtros**

```gherkin
Dado que existen alertas con diferentes estados
Cuando el usuario selecciona un filtro
Entonces el sistema presenta únicamente las alertas que cumplen las condiciones seleccionadas
```

**Escenario 3: Consulta del detalle**

```gherkin
Dado que el usuario identifica una alerta
Cuando selecciona el registro
Entonces el sistema presenta la información correspondiente y su estado actual
```

**Resultado esperado:** reducir al menos 30 % el tiempo de identificación de la alerta prioritaria y alcanzar una tasa de acierto mínima de 90 %.

#### TB-US-07: Confirmación del cierre de alertas críticas

| Campo | Descripción |
|---|---|
| Story ID | TB-US-07 |
| Epic | EP-09: Alertas clínicas |
| Prioridad | Alta |
| Hipótesis relacionada | H-05 |
| Métrica relacionada | M-05; evaluación complementaria de errores |
| Historias originales | US-31, US-32 |

**User Story**

Como profesional clínico autorizado, deseo confirmar y justificar el cierre de una alerta crítica para evitar cierres accidentales y mantener evidencia de las decisiones tomadas durante su atención.

**Justificación**

La evaluación heurística identificó como problema la posibilidad de cerrar alertas clínicas críticas sin una confirmación ni justificación obligatoria. Esta mejora responde a la necesidad de prevenir errores en operaciones que pueden afectar el seguimiento de eventos relevantes.

**Criterios de aceptación**

**Escenario 1: Solicitud de cierre**

```gherkin
Dado que una alerta crítica se encuentra en un estado que permite su cierre
Cuando el usuario selecciona la opción correspondiente
Entonces el sistema solicita confirmación y una justificación
```

**Escenario 2: Cancelación**

```gherkin
Dado que el diálogo de confirmación se encuentra abierto
Cuando el usuario cancela la operación
Entonces la alerta conserva su estado anterior
```

**Escenario 3: Cierre confirmado**

```gherkin
Dado que el usuario autorizado confirma la operación e ingresa una justificación válida
Cuando el sistema procesa el cierre
Entonces actualiza el estado de la alerta y registra el responsable, fecha, hora y motivo de la acción
```

**Resultado esperado:** reducir cierres involuntarios y fortalecer la seguridad de las operaciones clínicas y su trazabilidad.

#### TB-US-08: Fortalecimiento de la trazabilidad de acciones clínicas

| Campo | Descripción |
|---|---|
| Story ID | TB-US-08 |
| Epic | EP-04: Trazabilidad clínica |
| Prioridad | Alta |
| Hipótesis relacionada | H-04 |
| Métrica | M-04: Traceability Accuracy Rate |
| Historias originales | US-20, US-35, US-36 |

**User Story**

Como jefe o coordinador de enfermería, deseo consultar un historial confiable de las acciones realizadas por el personal autorizado para identificar al responsable de cada registro y reconstruir lo ocurrido durante un turno.

**Justificación**

El Product Backlog original reconoce que algunas operaciones registran el identificador del responsable proporcionado por la aplicación cliente sin contrastarlo con el token de autenticación. Este comportamiento representa una oportunidad de mejora en la confiabilidad de la auditoría.

**Criterios de aceptación**

**Escenario 1: Registro del responsable**

```gherkin
Dado que un usuario autenticado realiza una acción clínica
Cuando el servidor procesa la operación
Entonces registra como responsable al usuario identificado mediante la sesión autenticada, sin confiar exclusivamente en un identificador enviado por el cliente
```

**Escenario 2: Consulta de auditoría**

```gherkin
Dado que un supervisor autorizado accede al historial
Cuando consulta una acción registrada
Entonces visualiza el responsable, la fecha, la hora, el tipo de operación y la entidad relacionada
```

**Escenario 3: Acceso no autorizado**

```gherkin
Dado que un usuario carece de permisos para consultar determinados registros
Cuando intenta acceder a ellos
Entonces el sistema rechaza la solicitud conforme a las reglas de autorización
```

**Resultado esperado:** alcanzar al menos un 85 % de respuestas correctas en los escenarios de reconstrucción de acciones clínicas.

#### TB-US-09: Dashboard de seguimiento de actividades y pendientes

| Campo | Descripción |
|---|---|
| Story ID | TB-US-09 |
| Epic | EP-08: Pacientes y monitoreo |
| Prioridad | Media |
| Hipótesis relacionada | H-03, H-05 |
| Métricas | M-03: CIRT; M-05: PART |
| Historias originales | US-29, US-30 |

**User Story**

Como jefe o coordinador de enfermería, deseo consultar un dashboard con información resumida de pacientes, alertas y actividades pendientes para supervisar el estado general del turno sin revisar cada módulo individualmente.

**Justificación**

El primer capítulo del informe identifica a los coordinadores de enfermería como un segmento objetivo que necesita visibilidad sobre responsables, pendientes y eventos relevantes. Esta historia complementa las funcionalidades existentes del dashboard y la propuesta de centralización de información.

**Criterios de aceptación**

**Escenario 1: Visualización del dashboard**

```gherkin
Dado que el usuario autorizado inicia sesión
Cuando accede al dashboard
Entonces visualiza los indicadores y registros disponibles correspondientes a su ámbito de autorización
```

**Escenario 2: Identificación de pendientes**

```gherkin
Dado que existen actividades o alertas pendientes registradas en el sistema
Cuando el usuario consulta el resumen
Entonces puede identificar los elementos que requieren seguimiento
```

**Escenario 3: Acceso al detalle**

```gherkin
Dado que el usuario selecciona un elemento del dashboard
Cuando solicita información adicional
Entonces el sistema muestra el registro asociado, respetando los permisos existentes
```

**Resultado esperado:** reducir el tiempo requerido para identificar información relevante y facilitar el seguimiento de las actividades documentadas.

#### TB-US-10: Registro de eventos de interacción para experimentación

| Campo | Descripción |
|---|---|
| Story ID | TB-US-10 |
| Epic | EP-11: Plataforma y multiplataforma |
| Prioridad | Alta |
| Hipótesis relacionada | H-01 a H-07 |
| Métricas | M-01 a M-07 |
| Historias originales | TS-08, TS-09, US-38 |

**User Story**

Como integrante del equipo de investigación de NursePulse, deseo disponer de registros de interacción de las tareas experimentales para calcular las métricas definidas y analizar el comportamiento de los participantes durante las pruebas.

**Justificación**

La sección 8.2.8 establece un plan de seguimiento de eventos para la aplicación web y móvil, pero reconoce que todavía no existe una herramienta de analítica de producto implementada. Por ello, esta historia permite preparar la infraestructura necesaria para ejecutar las pruebas y obtener datos cuantitativos.

**Criterios de aceptación**

**Escenario 1: Registro de eventos**

```gherkin
Dado que un participante realiza una tarea experimental
Cuando ocurre una interacción definida en el Tracking Plan
Entonces el sistema registra el evento y sus propiedades necesarias para calcular la métrica correspondiente
```

**Escenario 2: Diferenciación de plataforma**

```gherkin
Dado que el evento ocurre desde la aplicación web o móvil
Cuando se almacena el registro
Entonces se identifica el canal mediante la propiedad channel
```

**Escenario 3: Protección de datos**

```gherkin
Dado que se registra una interacción experimental
Cuando se recopila la información
Entonces se evita almacenar nombres, documentos u otros identificadores personales de pacientes
```

**Resultado esperado:** disponer de datos consistentes que permitan calcular las métricas experimentales y comparar las condiciones definidas en la sección 8.2.

#### TB-US-11: Mejorar la comprensión y conversión de la Landing Page

| Campo | Descripción |
|---|---|
| Story ID | TB-US-11 |
| Epic | EP-01: Landing Page informativa |
| Prioridad | Media |
| Hipótesis relacionada | H-07 |
| Métrica | M-07: Value Proposition Comprehension Rate |
| Historias originales | US-01, US-02, US-05, US-10 |

**User Story**

Como visitante de la Landing Page, deseo comprender rápidamente el propósito de NursePulse y localizar la opción para solicitar una demostración para evaluar si la plataforma responde a las necesidades de mi institución.

**Justificación**

Las entrevistas identificaron una percepción favorable sobre la claridad visual de la Landing Page, pero también oportunidades para simplificar algunos términos técnicos y mejorar la navegación.

**Criterios de aceptación**

**Escenario 1: Comprensión de la propuesta de valor**

```gherkin
Dado que el visitante accede a la página principal
Cuando revisa la información presentada
Entonces encuentra una explicación del propósito de NursePulse, sus funcionalidades principales y su alcance complementario
```

**Escenario 2: Solicitud de información**

```gherkin
Dado que el visitante desea conocer más sobre el producto
Cuando busca la opción de contacto o demostración
Entonces puede identificar y acceder al llamado a la acción correspondiente
```

**Escenario 3: Registro de interacción**

```gherkin
Dado que el visitante selecciona el llamado a la acción
Cuando ocurre la interacción
Entonces se registra el evento landing_cta_clicked, conforme al Tracking Plan
```

**Resultado esperado:** alcanzar al menos 70 % de comprensión correcta y 80 % de localización del llamado a la acción sin asistencia.

#### TB-US-12: Comprensión de los planes y el alcance institucional

| Campo | Descripción |
|---|---|
| Story ID | TB-US-12 |
| Epic | EP-11: Plataforma y multiplataforma |
| Prioridad | Media |
| Hipótesis relacionada | H-08 |
| Métrica | M-08: Scope Differentiation Rate |
| Historias originales | US-39, US-10 |

**User Story**

Como representante de una clínica privada, deseo comparar los planes y funcionalidades de NursePulse y conocer sus limitaciones frente a un HIS o EHR para evaluar una posible adopción institucional de acuerdo con las necesidades de mi organización.

**Justificación**

El modelo comercial documentado contempla los planes Essential, Professional y Enterprise. Sin embargo, las conclusiones del proyecto identifican la necesidad de obtener validación directa de representantes institucionales respecto a los precios, características y condiciones de adopción.

**Criterios de aceptación**

**Escenario 1: Comparación de planes**

```gherkin
Dado que un representante institucional accede a la información comercial
Cuando consulta los planes disponibles
Entonces el sistema presenta los límites de usuarios y las funcionalidades correspondientes a cada plan
```

**Escenario 2: Comprensión del alcance**

```gherkin
Dado que el representante revisa la propuesta de valor
Cuando consulta el funcionamiento de NursePulse
Entonces encuentra una explicación de que la solución complementa los sistemas hospitalarios existentes y no pretende sustituir un HIS o EHR completo
```

**Escenario 3: Solicitud de información institucional**

```gherkin
Dado que el representante desea evaluar la plataforma
Cuando selecciona la opción de contacto
Entonces puede acceder al canal disponible para solicitar información o una demostración
```

**Resultado esperado:** lograr que al menos 70 % de los representantes entrevistados diferencie correctamente el alcance de NursePulse y que al menos tres instituciones manifiesten interés en evaluarlo.

Esta historia no contempla implementar una pasarela de pagos, ya que dicha funcionalidad no forma parte de las capacidades verificadas en el producto actual.

#### Relación entre las To-Be User Stories y los hallazgos de validación

| Hallazgo identificado | Historia To-Be |
|---|---|
| Redigitación de antecedentes en SBAR | TB-US-01 |
| Posibles omisiones en traspasos | TB-US-02 |
| Ausencia de observaciones en signos vitales | TB-US-03 |
| Falta de confirmación visual en móvil | TB-US-04 |
| Ausencia de tendencias temporales | TB-US-05 |
| Sobrecarga visual de alertas | TB-US-06 |
| Cierre de alertas sin confirmación | TB-US-07 |
| Limitaciones de trazabilidad | TB-US-08 |
| Necesidad de supervisar pendientes | TB-US-09 |
| Ausencia de instrumentación experimental | TB-US-10 |
| Oportunidades de mejora en Landing Page | TB-US-11 |
| Validación institucional pendiente | TB-US-12 |

Las historias propuestas deben considerarse candidatas para su incorporación al siguiente ciclo de desarrollo. Su aprobación definitiva dependerá de los resultados experimentales y de las prioridades establecidas por el equipo.

---

### 8.3.2. To-Be Product Backlog

El *To-Be Product Backlog* de NursePulse organiza y prioriza las historias de usuario derivadas de las oportunidades identificadas durante la validación del producto y del diseño experimental.

Su propósito es establecer una secuencia de implementación que permita abordar primero los riesgos relacionados con la continuidad de atención, integridad de los registros, trazabilidad y disponibilidad de datos experimentales. Posteriormente se consideran mejoras de experiencia de usuario, visualización de información y comunicación de valor institucional.

La priorización toma como referencia los criterios empleados en el Question Backlog de la sección 8.1.4:

- **Confianza:** nivel de evidencia disponible sobre el problema.
- **Riesgo:** consecuencias de mantener el problema sin resolver.
- **Impacto:** beneficio esperado para los usuarios y los objetivos del negocio.
- **Interés:** relevancia de la pregunta para los usuarios y stakeholders del proyecto.

Asimismo, se consideran las dependencias técnicas entre historias, el alcance del producto y la necesidad de recopilar evidencia antes de tomar decisiones de implementación adicionales.

#### Criterios de estimación y priorización

Para la estimación del esfuerzo se emplea la escala de Story Points utilizada en el Product Backlog original del Capítulo III: **1, 2, 3, 5 y 8**.

Los Story Points representan estimaciones relativas de complejidad, esfuerzo e incertidumbre técnica. No equivalen directamente a horas de desarrollo.

Las estimaciones siguientes constituyen una propuesta inicial y deberán ser confirmadas por el equipo durante la planificación del Sprint.

Se establecen dos niveles de prioridad:

- **Alta:** historias relacionadas con problemas de seguridad, calidad de los registros, trazabilidad, eficiencia del traspaso e instrumentación necesaria para ejecutar los experimentos.
- **Media:** mejoras que complementan la experiencia de usuario, permiten ampliar el seguimiento operativo o facilitan la comunicación institucional.

#### Product Backlog To-Be — NursePulse

| Orden | Story ID | Título | Prioridad | Story Points | Hipótesis |
|---:|---|---|---|---:|---|
| 1 | TB-US-10 | Registro de eventos para experimentación | Alta | 5 | H-01 a H-07 |
| 2 | TB-US-08 | Fortalecimiento de la trazabilidad | Alta | 8 | H-04 |
| 3 | TB-US-01 | Autocompletar antecedentes SBAR | Alta | 5 | H-01 |
| 4 | TB-US-02 | Verificación de completitud SBAR | Alta | 3 | H-01 |
| 5 | TB-US-07 | Confirmación del cierre de alertas críticas | Alta | 5 | H-05 |
| 6 | TB-US-03 | Registro de signos vitales con observaciones | Alta | 5 | H-02 |
| 7 | TB-US-04 | Estado de guardado en la aplicación móvil | Alta | 8 | H-02, H-06 |
| 8 | TB-US-06 | Filtrado y priorización de alertas | Alta | 5 | H-05 |
| 9 | TB-US-05 | Visualización integrada de evolución clínica | Alta | 8 | H-03 |
| 10 | TB-US-09 | Dashboard de actividades y pendientes | Media | 5 | H-03, H-05 |
| 11 | TB-US-11 | Comprensión y conversión de Landing Page | Media | 3 | H-07 |
| 12 | TB-US-12 | Comprensión de planes y alcance institucional | Media | 5 | H-08 |
| | | **Total estimado** | | **65 SP** | |

#### Distribución del Product Backlog por bloques funcionales

| Bloque funcional | Historias relacionadas | Propósito |
|---|---|---|
| Experimentación y analítica | TB-US-10 | Incorporar los mecanismos necesarios para medir los resultados de las pruebas |
| Traspasos SBAR | TB-US-01, TB-US-02 | Mejorar la completitud y reducir la duplicidad de información |
| Registro de signos vitales | TB-US-03, TB-US-04 | Facilitar el registro y mejorar la retroalimentación al usuario |
| Consulta y seguimiento | TB-US-05, TB-US-09 | Centralizar información y mejorar la identificación de elementos relevantes |
| Alertas clínicas | TB-US-06, TB-US-07 | Facilitar la priorización y prevenir errores de cierre |
| Auditoría y trazabilidad | TB-US-08 | Fortalecer la confiabilidad de los registros |
| Landing Page | TB-US-11 | Facilitar la comprensión y el contacto institucional |
| Suscripciones y adopción | TB-US-12 | Mejorar la comprensión de los planes y el alcance del producto |

#### Dependencias técnicas del To-Be Product Backlog

La ejecución de las historias funcionales debe acompañarse de determinadas actividades técnicas para asegurar que los cambios sean comprobables y que los experimentos generen datos utilizables.

| Actividad técnica | Relación | Descripción |
|---|---|---|
| Instrumentación del Tracking Plan | TB-US-10 | Implementar los eventos definidos en 8.2.8, incluyendo `sbar_submitted`, `vital_signs_submitted`, `info_found`, `alert_first_opened` y `task_completed` |
| Validación de identidad del responsable | TB-US-08 | Verificar la identidad mediante el contexto de autenticación del backend, sin depender de identificadores proporcionados por el cliente |
| Validación de entidades relacionadas | TB-US-01, TB-US-03, TB-US-08 | Comprobar la existencia y autorización de acceso al paciente antes de registrar operaciones asociadas |
| Prevención de duplicados | TB-US-04 | Gestionar correctamente los intentos de guardado y sus respuestas |
| Adaptación de interfaces | TB-US-05, TB-US-06, TB-US-09 | Implementar componentes de visualización utilizando información realmente disponible en los módulos existentes |
| Ejecución de pruebas automatizadas | Todas | Incorporar o actualizar pruebas unitarias, de integración y de comportamiento para verificar los criterios de aceptación |

Estas actividades se vinculan con las Technical Stories originales TS-01 a TS-10, especialmente aquellas relacionadas con autenticación, manejo de errores, trazabilidad, CI/CD y observabilidad.

#### Relación con las métricas y experimentos

| Historias To-Be | Métrica principal | Criterio experimental |
|---|---|---|
| TB-US-01, TB-US-02 | M-01 | Reducción de omisiones SBAR de al menos 15 puntos porcentuales |
| TB-US-03 | M-02 | Al menos 90 % de registros correctos |
| TB-US-04 | M-06 | Al menos 20 % menos tiempo sin disminuir la finalización más de 10 puntos porcentuales |
| TB-US-05, TB-US-09 | M-03 | Al menos 30 % menos tiempo de consulta clínica |
| TB-US-06 | M-05 | Al menos 30 % menos tiempo y 90 % de reconocimiento correcto |
| TB-US-07 | M-05 y observación de errores | Confirmación segura de acciones críticas y ausencia de cierres accidentales en escenarios evaluados |
| TB-US-08 | M-04 | Al menos 85 % de respuestas correctas sobre trazabilidad |
| TB-US-10 | M-01 a M-07 | Disponibilidad y consistencia de eventos necesarios para el análisis |
| TB-US-11 | M-07 | 70 % de comprensión y 80 % de localización del CTA |
| TB-US-12 | M-08 | 70 % de diferenciación del alcance y al menos tres instituciones interesadas |

#### Relación del To-Be Product Backlog con los Business Goals

El backlog propuesto conserva su relación con los Business Goals documentados en el Capítulo III, considerando las áreas de mejora definidas en las hipótesis de la sección 8.2.

| Business Goal | Historias To-Be relacionadas | Contribución esperada |
|---|---|---|
| BG-01: Captación de interesados | TB-US-11, TB-US-12 | Facilitar la comprensión de la propuesta de valor y el acceso a solicitudes de información |
| BG-02: Validación de traspasos SBAR | TB-US-01, TB-US-02 | Mejorar la completitud de la información y facilitar la evaluación institucional del proceso |
| BG-03: Reducción del tiempo de consulta | TB-US-05, TB-US-09 | Facilitar el acceso a información consolidada y reducir la navegación entre módulos |
| BG-04: Adopción de registros digitales | TB-US-03, TB-US-04 | Mejorar la eficiencia y confiabilidad percibida del registro clínico |
| BG-05: Trazabilidad de acciones | TB-US-07, TB-US-08 | Fortalecer el registro de responsables, fechas, horas y operaciones realizadas |

#### Propuesta de organización por Sprints

La siguiente distribución constituye una propuesta de planificación inicial. Su ejecución deberá ajustarse de acuerdo con la capacidad del equipo, las dependencias técnicas y la evidencia obtenida durante las sesiones experimentales.

**Sprint To-Be 1: Instrumentación y confiabilidad**

Historias:

- TB-US-10: Registro de eventos para experimentación.
- TB-US-08: Fortalecimiento de la trazabilidad.
- TB-US-07: Confirmación del cierre de alertas críticas.

**Objetivo:** preparar la recolección de datos experimentales y mejorar la confiabilidad de los registros y las operaciones críticas.

**Sprint To-Be 2: Optimización de los registros clínicos**

Historias:

- TB-US-01: Autocompletar antecedentes SBAR.
- TB-US-02: Verificación de completitud SBAR.
- TB-US-03: Registro de signos vitales con observaciones.
- TB-US-04: Estado de guardado en la aplicación móvil.

**Objetivo:** mejorar las funcionalidades de registro y comunicación utilizadas frecuentemente por el personal de enfermería.

**Sprint To-Be 3: Seguimiento, alertas y experiencia institucional**

Historias:

- TB-US-05: Visualización integrada de evolución clínica.
- TB-US-06: Filtrado y priorización de alertas.
- TB-US-09: Dashboard de actividades y pendientes.
- TB-US-11: Comprensión y conversión de Landing Page.
- TB-US-12: Comprensión de planes y alcance institucional.

**Objetivo:** facilitar la consulta de información relevante, la supervisión de procesos y la comunicación del valor de NursePulse.

#### Criterios para considerar completada una historia To-Be

Una historia solo podrá considerarse terminada cuando:

1. Cumpla los criterios de aceptación especificados en la sección 8.3.1.
2. Su implementación haya sido integrada en el repositorio correspondiente.
3. Las pruebas automatizadas aplicables se ejecuten satisfactoriamente.
4. Se verifique su comportamiento mediante escenarios funcionales.
5. Se compruebe que las restricciones de acceso y seguridad se mantienen.
6. Se documenten las evidencias de implementación y pruebas.
7. Los eventos necesarios para medir su impacto estén disponibles cuando correspondan.

Además, la finalización técnica de una historia no implica que la hipótesis experimental haya sido confirmada. La decisión sobre el valor de la funcionalidad deberá basarse en los datos recolectados y analizados durante la experimentación.

#### Conclusión del To-Be Product Backlog

El To-Be Product Backlog de NursePulse establece una propuesta de evolución del producto basada en los problemas identificados durante su validación y en los riesgos priorizados mediante el diseño experimental.

La planificación evita incorporar funcionalidades sin relación con los objetivos del producto y concentra los esfuerzos en mejorar la completitud del traspaso SBAR, la calidad de los registros clínicos, la trazabilidad, el reconocimiento de alertas y la eficiencia de consulta.

Asimismo, incorpora como requisito transversal la disponibilidad de datos experimentales, indispensables para comprobar las hipótesis formuladas y sustentar decisiones posteriores.

La implementación de estas historias permitirá preparar una nueva versión de NursePulse para su evaluación. Los resultados de las pruebas deberán utilizarse posteriormente para actualizar el Question Backlog y determinar qué mejoras mantener, modificar o descartar.

## 8.3.3. Pipeline-supported, Experiment-Driven To-Be Software Platform Lifecycle

Esta sección documenta la implementación real de un subconjunto del To-Be Product Backlog definido en 8.3.2. A diferencia de las secciones anteriores, que son diseño, lo que sigue solo incluye historias efectivamente construidas, con su código, sus pruebas y su verificación funcional como evidencia — no se documenta como "implementado" ninguna historia que no tenga ese respaldo.

### 8.3.3.1. To-Be Sprint Backlogs

La propuesta de organización por Sprints de 8.3.2 planificaba tres sprints (Instrumentación y confiabilidad; Optimización de los registros clínicos; Seguimiento, alertas y experiencia institucional). La ejecución real no siguió esa secuencia completa: ante la falta de cualquier implementación sobre las 12 historias, el equipo priorizó construir primero evidencia real antes de seguir redactando el reporte, y se ejecutó un sprint combinado y parcial que tomó una historia del Sprint To-Be 1 y dos del Sprint To-Be 2.

**Sprint ejecutado: TB-US-08, TB-US-01, TB-US-02**

| Story ID | Título | Story Points | Repositorio | Estado |
|---|---|---:|---|---|
| TB-US-08 | Fortalecimiento de la trazabilidad de acciones clínicas | 8 | Backend | Implementada en PR #16 y reforzada para alertas en PR #17; ambos fusionados y **desplegados en producción** (30/11/2026); falta la prueba funcional con cuentas sintéticas |
| TB-US-07 | Confirmación del cierre de alertas críticas | 5 | Backend + Frontend-Web | Backend (PR #17) y Frontend-Web (PR #6) fusionados y **desplegados en producción** (30/11/2026); falta la prueba funcional con cuentas sintéticas |
| TB-US-01 | Autocompletar antecedentes clínicos en el traspaso SBAR | 5 | Frontend-Web | Completada y en `main` |
| TB-US-02 | Verificación de completitud del formulario SBAR | 3 | Frontend-Web | Completada y en `main` |

**Pendientes del Sprint To-Be 1:** TB-US-10 (registro de eventos para experimentación) no se implementó. TB-US-07 se incorporó después al sprint como corrección del defecto del botón *Atender* y del cierre de alertas (ver 8.3.3.3 y 8.3.3.5).

**Pendientes del Sprint To-Be 2:** TB-US-03 (registro de signos vitales con observaciones) y TB-US-04 (estado de guardado en la aplicación móvil) no se implementaron.

**Sprint To-Be 3 completo** (TB-US-05, TB-US-06, TB-US-09, TB-US-11, TB-US-12) permanece sin iniciar.

En paralelo a este sprint, y fuera del To-Be Product Backlog, el equipo corrigió varios defectos funcionales reportados por una auditoría externa (por ejemplo, la ausencia total de un flujo de recuperación de contraseña en Web y Mobile, y enlaces inconsistentes en la Landing Page). Esas correcciones no son historias To-Be y no se documentan en esta sección como evidencia de ninguna de las 12 historias; se mencionan únicamente para que quede claro por qué hay commits en esos repositorios que no corresponden a ningún TB-US.

### 8.3.3.2. Implemented To-Be Landing Page Evidence

Ninguna historia To-Be relacionada con la Landing Page (TB-US-11: Comprensión y conversión de Landing Page) fue implementada durante este ciclo. Los cambios reales que sí se hicieron sobre la Landing Page en este periodo (unificar un enlace de demo inconsistente y corregir una inconsistencia de marca en los Términos de Servicio) provienen de la auditoría externa, no del diseño experimental de 8.3.1, por lo que no se documentan aquí.

**Pendiente:** implementar TB-US-11 y registrar su evidencia en esta subsección.

### 8.3.3.3. Implemented To-Be Frontend-Web Application Evidence

#### TB-US-01: Autocompletar antecedentes clínicos en el traspaso SBAR

**Implementación.** En `FrontendNursePulse/src/app/sbar/presentation/views/sbar-list/sbar-list.ts`, el método `onPatientChange(patientId)` se dispara al seleccionar un paciente en el formulario de nuevo traspaso SBAR. Si el campo "Antecedentes" está vacío, busca entre los traspasos ya cargados en el store (`store.transfers()`) el más reciente para ese paciente con contenido en `background`, y copia su texto al formulario, activando una señal `backgroundAutofilled` que muestra una leyenda explicativa. No se agregó ninguna llamada de red adicional: la búsqueda ocurre sobre datos que el componente ya tenía cargados desde `GET /api/v1/handovers/patients/{patientId}`.

**Evidencia de ejecución.** Verificación manual en navegador (sesión `e2e.nurse`, backend y frontend corriendo en local): al seleccionar al paciente "Pepon pepon", que tenía un traspaso previo con antecedentes registrados, el campo se autocompletó con el texto de ese traspaso y apareció la leyenda "Autocompletado desde el traspaso más reciente de este paciente. Puedes editarlo antes de guardar."

![Antecedentes autocompletados al seleccionar un paciente con traspaso previo](assets/chapter-8/tb-us-01-sbar-autofill.jpg)

![Leyenda de autocompletado visible bajo el campo de Antecedentes](assets/chapter-8/tb-us-01-autofill-hint.jpg)

**Cobertura de pruebas.** No se agregó una prueba unitaria automatizada específica para `onPatientChange`; la validación de este escenario es manual. La suite existente de Vitest (50 pruebas en 10 archivos) sigue pasando sin regresiones tras el cambio.

#### TB-US-02: Verificación de completitud del formulario SBAR

**Implementación.** El mismo componente agrega `fieldIncomplete(value)` (un campo se considera incompleto con menos de 8 caracteres, el mismo umbral que ya usaba `validateForm()` para bloquear el guardado, de modo que la indicación visual nunca contradice la regla real) y `formIncomplete()`, que evalúa las cuatro secciones S/B/A/R. La plantilla (`sbar-list.html`) muestra una insignia "PENDIENTE" junto a cada campo incompleto, un aviso "Completa los 4 campos (S, B, A, R) para habilitar el registro." y deshabilita el botón de guardar mientras `formIncomplete()` sea verdadero.

**Evidencia de ejecución.** Con el formulario recién abierto (solo el campo de Antecedentes autocompletado por TB-US-01), se observan las insignias "PENDIENTE" en Situación, Evaluación y Recomendación, el aviso de completitud y el botón de guardar deshabilitado.

![Insignias de campo pendiente, aviso de completitud y botón de guardar deshabilitado](assets/chapter-8/tb-us-02-completeness-badges.jpg)

**Cobertura de pruebas.** Igual que TB-US-01, no se agregó una prueba unitaria automatizada dedicada; la verificación es manual.

#### TB-US-07: Confirmación del cierre de alertas críticas (Frontend-Web)

**Estado.** [Backend PR #16](https://github.com/NursePulse/Backend-NursePulse/pull/16) y [Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) se fusionaron en `deploy/render-docker` (30/11/2026), reconciliados sin perder funcionalidad de ninguno de los dos (140/140 pruebas), y ya están desplegados en Render. [Frontend PR #6](https://github.com/NursePulse/Application-Web-Nurse-Pulse/pull/6) → `main`, CI aprobado (`npm test` 74/74, `npm run build` correcto), **fusionado y desplegado en Vercel el mismo día**. Verificado contra las URLs reales de producción: el backend ya no expone `AttendAlertResource` y el bundle del frontend ya incluye la ruta `/reset-password` y el envío de `attend` sin cuerpo.

**Defecto de partida.** El frontend desplegado enviaba `PATCH /alerts/{id}/attend` con cuerpo `null` y sin `Content-Type`. El backend desplegado respondía 500 y la interfaz mostraba "No se pudo actualizar la alerta". Se reprodujo en local con las versiones desplegadas (captura en [`evidence/EC-07-cierre-seguro-alertas.md`](evidence/EC-07-cierre-seguro-alertas.md)).

**Implementación.**
- *Atender* envía `{}`; el cierre envía solo `resolutionNotes`. El responsable lo determina el backend a partir de la sesión.
- *Resolver* abre un diálogo de confirmación con la identificación de la alerta, un mensaje y un motivo obligatorio (se recortan los espacios; máximo 255 caracteres, con contador).
- *Cancelar* no envía ninguna petición. *Confirmar cierre* queda deshabilitado si el motivo no es válido o mientras se procesa.
- La acción rápida del panel de notificaciones abre el mismo diálogo.
- Nuevo filtro *Cerradas*; las tarjetas muestran quién atendió y quién cerró, cuándo y por qué. Hay mensajes de error para 0/400/401/403/404/409/422.
- El cliente ya no registra auditoría de atender/cerrar, para evitar duplicados con la auditoría del backend.

**Evidencia.** Pruebas automatizadas DOM (`alert-list.spec.ts`, con `HttpTestingController`) y E2E en navegador **en local** con datos sintéticos (capturas en [`evidence/EC-07-cierre-seguro-alertas.md`](evidence/EC-07-cierre-seguro-alertas.md)). **No es evidencia de producción.**

![Diálogo de cierre con motivo obligatorio (local, datos sintéticos)](assets/chapter-8/ec-07/04a-close-dialog-empty-reason.jpg)

### 8.3.3.4. Implemented To-Be Native-Mobile Application Evidence

Ninguna historia To-Be de la aplicación móvil (TB-US-04: Visualización del estado de guardado en la aplicación móvil) fue implementada durante este ciclo. El único cambio real hecho sobre Mobile en este periodo (pantallas de recuperación de contraseña) corrige un defecto reportado por la auditoría externa, no corresponde al diseño experimental de 8.3.1, y por eso no se documenta aquí.

**Pendiente:** implementar TB-US-04 y registrar su evidencia en esta subsección.

### 8.3.3.5. Implemented To-Be RESTful API and/or Serverless Backend Evidence

#### TB-US-08: Fortalecimiento de la trazabilidad de acciones clínicas

**Implementación.** Antes de este cambio, varios endpoints confiaban en un identificador de actor enviado por el cliente en el cuerpo de la petición (`nurseId` en el registro de signos vitales; `triggeredBy`, `attendedBy` y `closedBy` en alertas clínicas; un `performedBy` ya no utilizado en auditoría) en vez de derivarlo de la sesión autenticada — exactamente la brecha que describe el Escenario 1 de los criterios de aceptación de esta historia. Se siguió el patrón ya existente en los bounded contexts de `handover` y `clinicalevents`: los controladores (`VitalSignRecordsController`, `AlertsController`) ahora reciben un parámetro `Authentication authentication` de Spring Security y derivan el actor con `authentication.getName()` o, cuando se necesita el id numérico, `IamContextFacade.fetchUserIdByUsername(...)`. Los campos de actor correspondientes se eliminaron de los DTOs de entrada (`CreateVitalSignRecordResource`, `CreateAlertResource`, `CloseAlertResource`), y la clase `AttendAlertResource` se eliminó por completo al quedar sin uso.

**Evidencia de ejecución.** Se registró un signo vital desde la interfaz web autenticado como `e2e.nurse` (id de usuario 1) y se consultó directamente la base de datos:

```sql
SELECT id, patient_id, nurse_id, heart_rate, created_at FROM vital_sign_records ORDER BY id DESC LIMIT 1;
-- id | patient_id | nurse_id | heart_rate | created_at
-- 6  | 1          | 1        | 80         | 2026-11-29 04:02:39
```

El `nurse_id` persistido coincide con el id del usuario autenticado por su token, no con un valor enviado por el cliente — el payload del frontend ya no incluye ningún campo de actor.

![Listado de signos vitales tras registrar uno nuevo autenticado como e2e.nurse](assets/chapter-8/tb-us-08-vital-sign-recorded.jpg)

**Cobertura de pruebas.** La prueba `AuditLogsControllerTest.shouldUseAuthenticatedUsernameInsteadOfClientSuppliedActor` verifica explícitamente este comportamiento para el bounded context de auditoría. La suite completa del backend del PR #16 pasa sin fallos: **121 pruebas**, 0 fallos y 0 errores, verificado el 30/11/2026 ejecutando `mvn test` sobre `fae456b` con JDK 26. Una versión anterior de este informe indicaba 123.

**Estado de integración.** [Backend PR #16](https://github.com/NursePulse/Backend-NursePulse/pull/16) (`fix/forgot-password-and-actor-attribution` → `deploy/render-docker`) se fusionó el 30/11/2026, después de reconciliarlo con [Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) (fusionado primero, el mismo día). Los conflictos entre ambos (`AlertsController` y los tres *assemblers* de alertas) se resolvieron conservando la versión del PR #17 para el flujo de alertas, sin perder ningún cambio propio del PR #16 (recuperación de contraseña, Brevo, signos vitales, audit logs). El árbol reconciliado pasa 140/140 pruebas (verificado tanto en CI como localmente). Ambos ya están en `deploy/render-docker` y **desplegados en Render** (verificado el 30/11/2026 contra el contrato real de la API en producción).

#### TB-US-07 y TB-US-08: atención y cierre seguro de alertas con auditoría transaccional

**Estado.** [Backend PR #17](https://github.com/NursePulse/Backend-NursePulse/pull/17) (`fix/alerts-authenticated-attend-close` → `deploy/render-docker`), CI aprobado (`mvn test` 140/140, `mvn package` correcto), **fusionado y desplegado en Render el 30/11/2026** (verificado contra `/v3/api-docs` en producción).

**Causa raíz corregida.** El backend desplegado exigía `attendedBy`, `closedBy` y `triggeredBy` en el cuerpo, mientras que el frontend ya no los enviaba: atender devolvía 500, cerrar 400 y crear alerta 400. Además, el contrato anterior permitía **falsificar el actor** (`{"attendedBy":"otro.usuario"}` se guardaba tal cual).

**Implementación.**
- **Actor desde la autenticación:** `attendedBy`, `closedBy` y `triggeredBy` se toman del usuario autenticado y se verifican contra el repositorio de usuarios de IAM. Si el usuario no está registrado, la respuesta es 401.
- **Protección contra falsificación:** los campos de actor enviados por el cliente se ignoran (`@JsonIgnoreProperties(ignoreUnknown = true)`); *atender* no tiene cuerpo.
- **Permisos:** NURSE, DOCTOR y ADMIN atienden; solo DOCTOR y ADMIN cierran (reglas URL existentes más `@PreAuthorize`).
- **Motivo de cierre:** obligatorio, se recortan los espacios, máximo 255 caracteres. No se puede cerrar dos veces (422).
- **Auditoría transaccional:** cada acción escribe **una** entrada en `audit_logs` dentro de la misma transacción que el cambio de estado; si falla la auditoría, se revierte también el cambio de la alerta.
  - Campos: `entityType=ALERT`, `entityId` = ID real de la alerta, `patientId`, `performedBy` = usuario autenticado, `performedAt`.
  - Metadatos: evento, estado previo y nuevo, `actorUserId` y, en el cierre, `closedBy`, `closedAt` y `resolutionNotes`.
  - El cierre usa `actionType=UPDATE` con `event=ALERT_CLOSED`, porque en MySQL de producción `action_type` es un ENUM nativo que `ddl-auto=update` no amplía.

**Cobertura de pruebas.** `AlertEndpointsIntegrationTest` (14 pruebas: HTTP, Spring Security con JWT real y H2) y 5 pruebas unitarias nuevas en `AlertCommandServiceImplTest`. Cubren TC-07-01…TC-07-03 y TC-08-01…TC-08-03. Detalle y capturas locales en [`evidence/EC-07-cierre-seguro-alertas.md`](evidence/EC-07-cierre-seguro-alertas.md).

### 8.3.3.6. Team Collaboration Insights

**Pendiente.** Esta subsección requiere evidencia real de coordinación del equipo durante el sprint (capturas de una reunión, un canal de chat o un tablero compartido). No se incluye contenido aquí porque esa evidencia no existe todavía; debe ser aportada por el equipo antes de completar esta sección.

## 8.4. Experiment Aftermath & Analysis

Esta sección interpreta la evidencia disponible al cierre del ciclo documentado. Se distingue entre **validación cualitativa con participantes**, **verificación técnica del software** y **validación cuantitativa de hipótesis**. Son niveles de evidencia diferentes y no deben presentarse como equivalentes.

En particular, una prueba automatizada aprobada demuestra que el comportamiento programado cumple los casos cubiertos por esa prueba; una ejecución manual demuestra que un flujo pudo completarse en el entorno observado; una entrevista aporta percepciones y hallazgos cualitativos; y una comparación A/B con datos registrados permite estimar si se alcanzaron los umbrales cuantitativos. La evidencia disponible no permite afirmar que las ocho hipótesis hayan sido confirmadas.

### 8.4.1. Analysis and Interpretation of Results

#### Evidencia cualitativa de las Validation Interviews

El Capítulo VI, sección 6.3.2, documenta cuatro entrevistas de validación. Los hallazgos siguientes se interpretan como señales cualitativas de utilidad, fricción y oportunidades de mejora; no como resultados de una comparación experimental controlada.

| Sesión documentada | Perfil consignado en el informe | Hallazgos relevantes | Interpretación y límite |
|---|---|---|---|
| Entrevista 1 | El encabezado la clasifica como enfermero asistencial; el perfil narrativo describe al participante como médico. | Valoración positiva del diseño y la centralización; solicitud de observaciones en signos vitales; menciona autenticación institucional, 2FA, protección de datos sensibles y un precio piloto accesible. | Aporta observaciones sobre propuesta de valor, registro y requisitos de adopción. El rol profesional es inconsistente dentro del propio registro y debe verificarse antes de segmentar los resultados. |
| Entrevista 2 | Enfermero de hospitalización, con cinco años de experiencia según el registro. | Registró un conjunto de signos vitales en menos de 20 segundos en el prototipo móvil; valoró la actualización de datos y la captura junto a la cama. Solicitó feedback háptico y accesos rápidos. Comparó la solución con una rutina que, según su relato, requiere 30–45 minutos por turno para transcribir notas. | Señal cualitativa favorable para el uso móvil. El tiempo de menos de 20 segundos corresponde a una tarea observada en una sesión; los 30–45 minutos son un dato autorreportado de su rutina. No constituyen una comparación A/B pareada. |
| Entrevista 3 | Interna de enfermería de último año, con experiencia en hospitalización según el registro. | Valoró la estructura SBAR y la priorización visual de alertas; sugirió autocompletar antecedentes y añadir información sobre medicación. Identificó problemas de feedback al guardar signos vitales (espera de uno o dos segundos sin confirmación), uso con guantes y conectividad Wi-Fi. | Sustenta cualitativamente TB-US-01, TB-US-04 y la necesidad de revisar la experiencia de alertas. No aporta tasas de omisión, tiempos comparativos ni porcentajes de acierto. |
| Entrevista 4 | Médico general con experiencia en hospitalización y seguimiento cardiovascular; no está identificado como médico especialista. | Localizó la última presión arterial y la última alerta en menos de ocho segundos en la vista web. Indicó que su rutina habitual puede requerir entre cinco y diez minutos por la dispersión de registros. Solicitó tendencias hemodinámicas y correlación con medicación administrada. | Señal favorable para la consulta integrada. El tiempo de rutina es autorreportado y no se midió una condición de control equivalente; por tanto, no demuestra la reducción del 30 % de H-03. |

**Limitaciones de la muestra y del registro.**

- Se documentan cuatro sesiones. El tamaño y la selección de participantes permiten identificar problemas de usabilidad, pero no estimar con precisión porcentajes generalizables.
- El registro de la Entrevista 1 contiene una discrepancia entre el cargo del encabezado y la descripción del perfil. El equipo debe verificar el rol antes de clasificar esa respuesta como evidencia de enfermería o medicina.
- La Entrevista 4 corresponde a un médico general, no a un médico especialista cardiovascular. Sus observaciones son pertinentes, pero no representan por sí solas al segmento de especialistas definido en las hipótesis.
- No se documentan entrevistas con representantes institucionales que permitan comprobar el umbral de tres instituciones interesadas de H-08.
- Las entrevistas no constituyen una comparación A/B con condiciones, orden, muestra y métricas controladas. Los tiempos reportados no deben combinarse como si procedieran de un mismo protocolo.

#### Interpretación por hipótesis

| Hipótesis | Evidencia disponible | Interpretación al cierre del ciclo | Estado |
|---|---|---|---|
| **H-01 — SBAR** | La Entrevista 3 valoró la estructura SBAR y propuso autocompletar antecedentes y añadir información de medicación. TB-US-01 y TB-US-02 tienen evidencia funcional en web. | Existe apoyo cualitativo para la necesidad de estructurar el traspaso y reducir redigitación. No hay checklist A/B, tasa de omisión por traspaso ni comparación frente a texto libre. | **No confirmada cuantitativamente.** |
| **H-02 — Signos vitales** | La Entrevista 2 completó una tarea móvil en menos de 20 segundos; las Entrevistas 1 y 3 señalaron la necesidad de observaciones y feedback. | Las sesiones aportan señales sobre rapidez y fricciones. No se dispone de denominador de registros, tasa de corrección al primer intento ni porcentaje de campos esenciales omitidos. | **No confirmada cuantitativamente.** |
| **H-03 — Evolución clínica** | En la Entrevista 4 se localizaron dos datos en menos de ocho segundos; el participante reportó que su rutina habitual puede tomar entre cinco y diez minutos. | El resultado es prometedor como observación de una tarea, pero no existe una condición de control medida con el mismo usuario y datos equivalentes. También se identificó la falta de tendencias y de información farmacológica integrada. | **Señal cualitativa favorable; hipótesis no confirmada.** |
| **H-04 — Trazabilidad** | La Entrevista 3 valoró la presencia de usuario, fecha y hora. TB-US-08 incorpora atribución del actor desde la autenticación y pruebas técnicas en PR. | La verificación técnica de atribución es distinta de la capacidad de un coordinador para responder preguntas de auditoría. No hay cuestionarios ni cálculo de TAR. | **Verificación técnica parcial; M-04 pendiente.** |
| **H-05 — Alertas** | En la Entrevista 3 se identificó primero la alerta roja por su jerarquía visual. TB-US-07 implementa confirmación y justificación para el cierre, con pruebas locales. | La observación apoya la utilidad de señales visuales, pero no mide tiempo ni tasa de acierto frente a una lista plana. El cierre seguro de alertas no valida directamente la hipótesis de priorización. | **No confirmada cuantitativamente.** |
| **H-06 — Aplicación móvil** | La Entrevista 2 completó el registro de signos vitales en menos de 20 segundos; la Entrevista 3 consideró útil el registro junto a la cama e identificó problemas de feedback, guantes y conectividad. | Existe aceptación cualitativa del uso móvil, pero no se compararon las mismas tareas en móvil y web ni se midieron finalización, errores y ahorro de tiempo pareados. | **No confirmada cuantitativamente.** |
| **H-07 — Landing Page** | La Entrevista 1 valoró la propuesta y el diseño de la Landing Page. | La percepción positiva no equivale a medir comprensión correcta y localización del CTA con sus denominadores. No se documentan las tasas VPCR requeridas. | **Evidencia cualitativa limitada; M-07 pendiente.** |
| **H-08 — Adopción institucional** | La Entrevista 1 menciona requisitos de seguridad y un posible precio piloto, pero el perfil del participante presenta una inconsistencia de rol y no se identifica como representante institucional. | No hay una muestra de representantes institucionales ni evidencia de tres instituciones interesadas. | **Pendiente de validación institucional.** |

#### Verificación técnica de las historias To-Be

| Historia | Evidencia documentada | Alcance de lo que sí se puede concluir | Lo que todavía no se puede afirmar |
|---|---|---|---|
| **TB-US-01** | Autocompletado manualmente verificado en navegador; captura de campo y leyenda. La suite existente de Vitest reportó 50 pruebas aprobadas. | El comportamiento descrito pudo ejecutarse en el entorno local y no se reportaron regresiones en la suite existente. | No hay prueba unitaria dedicada a `onPatientChange`, ni medición de tiempo o exactitud A/B. |
| **TB-US-02** | Insignias de campos pendientes, aviso de completitud y botón deshabilitado; verificación manual. | La interfaz refleja la regla de completitud que ya utiliza el formulario para bloquear el guardado. | No demuestra que el contenido ingresado sea clínicamente correcto ni que se reduzcan las omisiones frente a texto libre. |
| **TB-US-07** | Backend PR #17 y Frontend PR #6 fusionados y desplegados en producción (30/11/2026): 140/140 y 74/74 pruebas, respectivamente. TC-07-01 a TC-07-03 se ejecutaron en local con datos sintéticos. | El flujo de confirmación, cancelación, autorización y auditoría tiene cobertura automatizada, verificación E2E local y despliegue confirmado en producción. | No se ha demostrado el comportamiento en producción con cuentas reales ni la tasa de cierres accidentales con participantes. Falta la prueba funcional en producción. |
| **TB-US-08** | Backend PR #16 (121 pruebas) y PR #17 (140/140) fusionados y desplegados en Render (30/11/2026). Se documentan TC-08-01 a TC-08-03 en local y una consulta SQL que comprueba la atribución del actor autenticado. | Hay evidencia técnica de que el servidor obtiene el actor desde la sesión, de que los casos de seguridad cubiertos pasan en el entorno de pruebas y de que el cambio ya está desplegado en producción. | No hay cálculo de TAR con coordinadores ni prueba funcional en producción con cuentas sintéticas. |

**Herramientas de medición.** El Tracking Plan de 8.2.8 indica que Microsoft Clarity y Firebase Analytics todavía no están instalados y que el cuestionario SUS no se ha aplicado. Lighthouse y Grafana Cloud sí están documentados en los capítulos VI y VII, pero miden calidad web e infraestructura, respectivamente; no sustituyen los datos de tareas ni las métricas de comportamiento de H-01 a H-08.

**Nota de consistencia documental.** El documento de conclusiones disponible en la rama `docs/Conclusions` describe las entrevistas como centradas principalmente en la Landing Page y Swagger, y asigna a la Landing Page una numeración de hipótesis distinta. En cambio, el registro detallado de la sección 6.3.2 del Capítulo VI contiene cuatro sesiones con tareas de signos vitales, SBAR, alertas, consulta clínica y Landing Page, mientras que este Capítulo VIII identifica la Landing Page como H-07. Para esta interpretación se ha utilizado el registro detallado de entrevistas del Capítulo VI y la numeración H-01 a H-08 de este capítulo. **El equipo debe reconciliar la sección de conclusiones antes de la entrega final**, sin eliminar ni inventar sesiones.

**Conclusión del análisis.** La evidencia actual respalda que las funcionalidades To-Be responden a problemas observados por los participantes y que algunas mejoras tienen verificación técnica local. Sin embargo, no se dispone de datos A/B, registros crudos de tareas, resultados SUS ni mediciones de las métricas de dominio suficientes para confirmar estadísticamente las hipótesis. Por ello, los resultados se clasifican como señales cualitativas o verificaciones técnicas parciales, y las hipótesis permanecen abiertas hasta ejecutar los protocolos definidos.

### 8.4.2. Re-scored and Re-prioritized Question Backlog

No se modifican los puntajes numéricos originales del Question Backlog de 8.1.4 porque no existe un conjunto completo de datos comparables que permita recalcular confianza, riesgo, impacto e interés de forma reproducible. En lugar de inventar nuevas puntuaciones, se añade un estado de evidencia y una acción siguiente. La prioridad original se conserva como referencia hasta completar la siguiente ronda experimental.

| Prioridad original | Pregunta resumida | Evidencia nueva disponible | Estado de evidencia | Acción siguiente |
|---:|---|---|---|---|
| 1 | ¿SBAR reduce omisiones frente al mensaje libre? | Entrevista 3; TB-US-01 y TB-US-02 implementadas en web. | Apoyo cualitativo y funcional; sin A/B. | Ejecutar EC-02 con checklist y registrar omisiones por traspaso. |
| 2 | ¿Qué campos SBAR son indispensables? | Sugerencias de la Entrevista 3 sobre antecedentes y medicación. | Exploratoria; falta codificación sistemática. | Completar EC-EX-01 con más participantes y codificación temática. |
| 3 | ¿Puede reconstruirse quién hizo qué y cuándo? | TB-US-08 en PR; pruebas de backend y verificación local. | Verificación técnica parcial; sin TAR. | Integrar y desplegar los PR compatibles; aplicar cuestionario a coordinadores. |
| 4 | ¿La vista integrada reduce el tiempo de consulta? | Entrevista 4: tarea completada en menos de ocho segundos; necesidad de tendencias y medicación. | Señal cualitativa; sin control pareado. | Implementar TB-US-05 y ejecutar EC-05 con tareas equivalentes A/B. |
| 5 | ¿Se registran correctamente los signos vitales? | Entrevista 2: tarea móvil en menos de 20 segundos; observaciones en Entrevistas 1 y 3. | Señal cualitativa; sin VCR. | Implementar TB-US-03 y ejecutar EC-03 con hoja de respuestas. |
| 6 | ¿Cuál es la línea base de consulta médica? | Entrevista 4 reporta cinco a diez minutos en su rutina habitual. | Autorreporte de un participante; no es línea base medida. | Cronometrar una condición de control con el mismo guion de EC-05. |
| 7 | ¿La jerarquía visual mejora el reconocimiento de alertas? | Entrevista 3 seleccionó primero la alerta roja; TB-US-07 aborda el cierre seguro. | Señal cualitativa; sin PART ni comparación de listas. | Implementar TB-US-06 y ejecutar EC-06; mantener EC-07 como prueba de seguridad separada. |
| 8 | ¿Las instituciones entienden el alcance complementario? | No hay entrevistas verificadas con representantes institucionales. | Sin evidencia institucional suficiente. | Ejecutar EC-12 con representantes de instituciones distintas. |
| 9 | ¿Qué nivel de auditoría esperan las instituciones? | No hay datos directos de responsables de auditoría institucional. | Pendiente. | Incorporar preguntas específicas en entrevistas de EC-12. |
| 10 | ¿La aplicación móvil es más eficiente que la web? | Comentarios favorables de Entrevistas 2 y 3; TB-US-04 pendiente. | Señal cualitativa; sin comparación pareada. | Implementar feedback de guardado y ejecutar EC-04. |
| 11 | ¿Qué proporción de tareas ocurre junto al paciente? | Entrevistas 2 y 3 describen el uso móvil al lado de la cama. | Evidencia cualitativa, sin proporción medida. | Registrar contexto y ubicación de tareas en EC-04. |
| 12 | ¿Los médicos adoptarán un paso adicional de registro? | Entrevista 4 aporta observaciones de consulta, no una evaluación de adopción de registro. | Pendiente. | Incluir una tarea y preguntas de fricción en la siguiente validación médica. |
| 13 | ¿Los visitantes entienden la Landing Page y localizan el CTA? | Entrevista 1 valoró la propuesta visual. | Evidencia cualitativa; sin VPCR ni CTA rate. | Ejecutar EC-11 con rúbrica de comprensión y localización. |
| 14 | ¿Los usuarios desean notificaciones push? | No se documenta una evaluación específica de push en las entrevistas. | Sin evidencia. | Mantener en backlog de exploración y realizar entrevistas antes de desarrollar. |
| 15 | ¿Qué objeciones institucionales existen sobre seguridad, interoperabilidad y costo? | Entrevista 1 menciona 2FA, datos sensibles y precio piloto; perfil por verificar. | Señal preliminar, no institucional. | Validar con representantes institucionales y documentar objeciones por entidad. |

#### Secuencia de trabajo recomendada para el siguiente ciclo

1. **Cerrar la brecha de prueba funcional en producción:** Backend PR #16, Backend PR #17 y Frontend PR #6 ya están fusionados y desplegados (30/11/2026); falta repetir las pruebas de atención, cierre y auditoría con cuentas sintéticas verificadas por correo en el entorno de producción.
2. **Habilitar medición reproducible:** implementar TB-US-10 y definir el registro de eventos con datos sintéticos, identificadores seudónimos, control de acceso y revisión de privacidad.
3. **Completar la validación SBAR:** ejecutar EC-02 y EC-EX-01, ya que SBAR es un diferenciador central y TB-US-01/02 ya cuentan con evidencia funcional.
4. **Completar signos vitales y móvil:** implementar TB-US-03 y TB-US-04; medir exactitud, omisiones, errores, reintentos y tiempos con el mismo guion en ambas plataformas.
5. **Validar consulta y alertas:** desarrollar TB-US-05 y TB-US-06; comparar tiempo y exactitud con condiciones equivalentes. Mantener la prueba de cierre seguro EC-07 separada de la prueba de priorización EC-06.
6. **Validar propuesta y adopción:** ejecutar EC-11 y EC-12 con visitantes y representantes institucionales claramente identificados.

Los puntajes originales se revisarán después de completar estas actividades y conservar los registros crudos, denominadores, fechas, condiciones y responsables de evaluación.

### 8.4.3. Demostración metodológica del pipeline estadístico (datos simulados)

> **Esta subsección no contiene resultados reales.** El equipo probó una herramienta de analítica de experimentos que calcula automáticamente pruebas de hipótesis (t pareada, Wilcoxon, intervalos de confianza, tamaño del efecto) a partir de una plantilla (`NursePulse_Experiment_Evidence_Tracker_working.xlsx`, pestaña "Participant Data"). Como esa plantilla todavía no tiene ninguna sesión real importada, la herramienta generó un reporte completo con `source = simulation`: números de contraste inventados, no mediciones de NursePulse.

Se documenta aquí únicamente como evidencia de que el pipeline de análisis funciona correctamente (incluida su parte honesta: la tabla de trazabilidad de implementación que compara contra los repositorios reales, la única parte no simulada del reporte) — **ningún veredicto de H-01 a H-08 de esta subsección debe citarse como hipótesis confirmada o refutada.** Esa conclusión real sigue siendo la de 8.4.1 y 8.4.2: evidencia cualitativa y verificación técnica, sin datos cuantitativos de participantes todavía.

Reporte completo, con las seis figuras y la tabla estadística simulada completa: [`evidence/EC-stats-methodology-demo-simulated.md`](evidence/EC-stats-methodology-demo-simulated.md).

## 8.5. Continuous Learning

El aprendizaje continuo de NursePulse debe convertir la evidencia de entrevistas, pruebas técnicas y experimentos en decisiones verificables de producto. El proceso no termina al implementar una historia: cada resultado debe alimentar el Question Backlog, el Product Backlog y la planificación del siguiente ciclo.

### 8.5.1. Shareback Session Artifacts: Learning Workflow

#### Flujo de intercambio de aprendizajes

| Etapa | Actividad | Artefacto que debe conservarse | Uso posterior |
|---|---|---|---|
| 1. Recolección | Reunir capturas, registros de tareas, resultados de pruebas, observaciones y comentarios anonimizados. | Carpeta de evidencias por EC y registro de ejecución. | Asegurar que cada hallazgo tenga una fuente verificable. |
| 2. Síntesis | Separar hallazgos cualitativos, resultados cuantitativos y verificación técnica. | Resumen de hallazgos con fecha, muestra, condición y limitaciones. | Evitar que una captura o una opinión se interprete como resultado estadístico. |
| 3. Shareback | Presentar los hallazgos al equipo y revisar discrepancias, riesgos y oportunidades. | Agenda, lista de asistentes, capturas de la sesión y acta de decisiones. | Construir una interpretación compartida. |
| 4. Decisión | Decidir si una historia se mantiene, modifica, prioriza o descarta. | Decision log con justificación y responsable. | Vincular el aprendizaje con una acción concreta. |
| 5. Actualización | Actualizar Question Backlog, Product Backlog, historias y criterios de aceptación. | Backlog actualizado y enlaces a issues/PRs. | Mantener la trazabilidad entre evidencia y desarrollo. |
| 6. Seguimiento | Revisar si el cambio implementado resolvió el problema y qué nueva pregunta aparece. | Registro de seguimiento para el siguiente ciclo. | Mantener el proceso iterativo de aprendizaje. |

#### Canales de colaboración documentados

El Capítulo V, sección 5.2.8, describe el uso de Jira Software para el seguimiento de tareas, GitHub para integración de código mediante ramas y Pull Requests, Google Docs/Drive para documentación colaborativa y coordinaciones periódicas del equipo. También se documenta la revisión cruzada de cambios entre los responsables de frontend y backend.

Estas herramientas constituyen canales disponibles para organizar una sesión de *shareback*. Sin embargo, la documentación consultada **no contiene un acta, captura o registro específico de una sesión formal de intercambio de aprendizajes del ciclo To-Be**. Por ello, no se afirma que dicha sesión ya se haya realizado.

#### Evidencias pendientes para cerrar esta subsección

- Fecha y objetivo de la sesión de shareback.
- Participantes o roles presentes.
- Resumen de los hallazgos presentados, vinculados a sus EC.
- Decisiones adoptadas y justificación basada en evidencia.
- Captura de la reunión, tablero o documento colaborativo.
- Enlaces a los cambios resultantes en el Question Backlog y Product Backlog.

**Estado:** flujo de aprendizaje documentado; evidencia de una sesión formal de shareback pendiente de incorporación por el equipo.

## 8.6. To-Be Software Platform Pre-launch

Esta sección reúne los elementos de comunicación y síntesis que deben estar disponibles antes de presentar la siguiente versión de NursePulse. Se distingue entre materiales existentes, propuestas de contenido y entregables que aún necesitan publicación o validación.

### 8.6.1. About-the-Product Intro Video

El Capítulo V, sección 5.3, describe el objetivo del video *About the Product*: presentar el propósito de NursePulse, sus funcionalidades principales y su valor en el registro y consulta de información clínica. Sin embargo, los campos destinados a los enlaces de YouTube y Microsoft SharePoint se encuentran vacíos en el documento fuente. Por tanto, no existe un enlace verificable que pueda incorporarse en esta versión del informe.

#### Estructura propuesta para el video de presentación

| Secuencia | Contenido que debe mostrarse | Mensaje principal |
|---|---|---|
| 1. Problema | Fragmentación de registros, traspasos no estructurados y dificultad para consultar la evolución del paciente. | La información clínica debe poder consultarse de forma organizada y trazable. |
| 2. Presentación del producto | Nombre, propósito y alcance de NursePulse. | NursePulse es una plataforma de apoyo a los procesos de enfermería y seguimiento clínico. |
| 3. Aplicación web | Inicio de sesión, pacientes, signos vitales, eventos, SBAR, alertas y auditoría, utilizando datos sintéticos. | La aplicación web centraliza flujos de registro y consulta. |
| 4. Aplicación móvil | Registro de signos vitales y consulta desde un dispositivo móvil de prueba. | El acceso móvil permite realizar determinadas tareas cerca del paciente, sujeto a las condiciones de conectividad e infraestructura institucional. |
| 5. Trazabilidad y seguridad | Identidad del usuario autenticado, historial y operaciones auditables. | Las acciones deben quedar atribuidas a usuarios autorizados. |
| 6. Alcance y cierre | Explicación de que NursePulse complementa, y no reemplaza por sí sola, un HIS/EHR institucional. | La evaluación institucional debe considerar interoperabilidad, seguridad y condiciones de despliegue. |

**Criterios antes de publicar el video:**

1. Utilizar únicamente cuentas, pacientes y datos sintéticos.
2. Ocultar credenciales, tokens, direcciones privadas y datos personales.
3. Mostrar solo funcionalidades que estén realmente integradas y disponibles en el entorno de demostración.
4. No afirmar que se han reducido errores clínicos, tiempos operativos o eventos adversos si esos resultados no han sido medidos.
5. Publicar el video en un canal accesible para el docente y registrar el enlace final.

**Estado:** guion de contenido propuesto; grabación, publicación y enlace verificable pendientes.

### 8.6.2. Resumen usando Gees Framework

El material del proyecto consultado solicita un resumen mediante el *Gees Framework*, pero no incluye la definición de sus dimensiones, preguntas o criterios de evaluación. Para evitar atribuir al framework una estructura no verificada, se presenta a continuación un resumen ejecutivo provisional del producto. La correspondencia final con cada dimensión de GEES deberá completarse cuando el equipo disponga de la rúbrica o indicación exacta del curso.

#### Resumen ejecutivo provisional de NursePulse

**Producto y necesidad**

NursePulse es una plataforma digital orientada a apoyar procesos de enfermería y seguimiento clínico en instituciones de salud. Busca organizar la comunicación de cambios de turno mediante SBAR, facilitar el registro y consulta de signos vitales y eventos clínicos, presentar alertas y mantener trazabilidad de las acciones realizadas por usuarios autorizados.

**Usuarios y actores**

- **Usuarios principales:** profesionales de enfermería y jefes o coordinadores de enfermería.
- **Actores complementarios:** médicos y administradores con permisos definidos.
- **Cliente institucional previsto:** clínicas privadas y centros de salud que evalúen una herramienta complementaria para sus procesos operativos.

**Solución y capacidades documentadas**

- Aplicación web desarrollada con Angular.
- Aplicación móvil desarrollada con Flutter.
- Backend RESTful desarrollado con Spring Boot.
- Registro y consulta de pacientes, signos vitales y eventos clínicos.
- Traspasos de turno estructurados mediante SBAR.
- Alertas clínicas y gestión de estados.
- Historial de auditoría y atribución de acciones.
- Landing Page y documentación de servicios mediante Swagger/OpenAPI.

**Propuesta de valor**

NursePulse busca reducir la fragmentación de información operativa, apoyar la estandarización de los traspasos y facilitar la consulta de registros recientes. Su propuesta es complementar los sistemas hospitalarios existentes, no sustituir un HIS/EHR completo. La interoperabilidad con el sistema institucional debe evaluarse antes de cualquier adopción real.

**Evidencia disponible y límites**

El Capítulo VI documenta suites automatizadas de backend, frontend y aplicación móvil, además de entrevistas de validación y una evaluación heurística. El Capítulo VII describe CI/CD, despliegue y monitoreo de infraestructura. En el ciclo To-Be de este capítulo se documentan mejoras SBAR con verificación manual y cambios de trazabilidad/cierre seguro con pruebas automatizadas y validación local.

Estas evidencias no demuestran por sí solas efectividad clínica, reducción de eventos adversos, cumplimiento de umbrales A/B ni adopción institucional. Para sustentar esas afirmaciones se requieren estudios con participantes adecuados, condiciones comparables, datos registrados y validación de seguridad e interoperabilidad.

**Riesgos y próximos pasos**

- Integrar y desplegar los cambios de trazabilidad y cierre seguro que continúan en Pull Requests.
- Completar la instrumentación de eventos y la medición de métricas.
- Ejecutar los experimentos pendientes con datos sintéticos y participantes identificados por rol.
- Validar seguridad, privacidad, interoperabilidad y condiciones de adopción con instituciones de salud.
- Confirmar la rúbrica GEES del curso y reorganizar este resumen según sus dimensiones oficiales.

**Estado:** resumen ejecutivo provisional elaborado a partir de la documentación del proyecto; mapeo formal al *Gees Framework* pendiente de la definición oficial utilizada en el curso.
