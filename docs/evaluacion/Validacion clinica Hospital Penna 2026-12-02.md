# Validación Clínica con Nefrólogos — Hospital Penna (2026-12-02)

> **Fecha de la reunión:** 2026-12-02  
> **Institución:** Hospital Interzonal General de Agudos Dr. José Penna (Bahía Blanca) — Equipo de Nefrología  
> **Participantes:** Grupo de médicos nefrólogos especialistas en Diálisis Peritoneal y Agustín Islas (autor/desarrollador)  
> **Estado:** Relevamiento aprobado y consolidado para correcciones de código, evolución de producto y redacción de tesis (§6.6, Cap. 4 y Cap. 7).

---

## Resumen Ejecutivo de Validación

El equipo de nefrólogos del Hospital Penna evaluó el prototipo funcional de **RenApp** y:

1. **Validó la utilidad práctica clínica** del sistema para el seguimiento ambulatorio de pacientes en Diálisis Peritoneal Continua Ambulatoria (DPCA), destacando positivamente la legibilidad, el enfoque móvil y la capacidad de concentrar la información longitudinal.
2. **Resolvió dudas de cálculo y convención médica** que se encontraban abiertas desde etapas previas del desarrollo (signo de la Ultrafiltración y promedios de rango, fórmula base `infusión - drenaje`, codificación de concentraciones por proveedor comercial en Argentina).
3. **Detectó inconsistencias puntuales en la implementación actual** (signo invertido / suprimido en promedios semanales, porcentajes desactualizados en el perfil del paciente, ausencia de línea continua en cero en el gráfico de balance diario).
4. **Aportó nuevas funcionalidades de alto valor asistencial y logístico** no contempladas originalmente en el prototipo base (auditoría de fecha real de creación para detectar carga asincrónica/inventada, gestión integral de stock de bolsas por concentración, ampliación del reporte mensual médico con signos vitales y firma electrónica inter-clínicas, y adjunción de fotografía de la bolsa drenada para tamizaje visual de peritonitis).

---

## Detalle Punto por Punto (Toma de Notas, Impacto en Código y Aporte a Tesis)

### Punto 1 — Concentraciones por Marca Comercial en Argentina y Desactualización en Perfil

#### Nota de la reunión y precisión de alcance (actualizada 2026-12-05)
- En Argentina coexisten **dos empresas/marcas principales** de soluciones de diálisis peritoneal: **Nefra** *(red/insumos actualmente contemplados, línea Fresenius)* y **Baxter**. Ambas **comparten el código de colores de las bolsas** (Amarillo, Verde, Rojo), pero **difieren en el porcentaje de la bolsa verde**:
  - **Nefra (actualmente vigente en RenApp):** Amarillo **`1,5%`**, Verde **`2,3%`**, Rojo **`4,25%`**.
  - **Baxter (planificada a futuro por grupos de empresa):** Verde **`2,5%`**.
- **Corrección crítica de dominio (2026-12-05):** La bolsa roja es siempre **`4,25%`** (se corrige el `3,8%` previo en frontend, backend y documentación). Asimismo, en la pantalla de **Perfil del Paciente** había quedado una etiqueta desactualizada (`Verde 2,4%`).

#### Estado en el código fuente
1. **Corregido en Bloque 1:**
   - Se actualizó `Verde 2,4%` → `Verde 2,3%` y `Rojo 3,8%` → `Rojo 4,25%` en `frontend/lib/features/patients/views/patient_profile_screen.dart`.
   - Se unificaron los selectores, tarjetas, formateo decimal y gráfico de torta (`session_create_bottom_sheet.dart`, `session_create_bottom_sheet_v2.dart`, `custom_concentrations_editor.dart`, `session_expansion_card.dart`, `_ConcentrationPieChart` en `patient_detail_for_doctor_screen.dart` y reportes PDF) para contemplar estrictamente **`1.5` (Amarillo), `2.3` (Verde) y `4.25` (Rojo)**, preservando el formato `4,25%`.
   - En backend (`SessionServiceImpl.java` y `PatientServiceImpl.java`), `FIXED_CONCENTRATIONS` se actualizó a `{1.5f, 2.3f, 4.25f}` (junto con `DataMigrationRunner.java` para migrar cualquier registro previo de `3.8` a `4.25`).
2. **Evolución futura (Bloque 2 — Paso 5):**
   - Por el momento **no se incorpora Baxter (`2,5%`)**, manteniéndose exclusivamente `1,5%`, `2,3%` y `4,25%`.
   - A futuro se implementará un esquema de **grupos de concentraciones diferenciados por empresa: `Nefra` (`1,5% / 2,3% / 4,25%`) y `Baxter` (`1,5% / 2,5% / 4,25%`)**, asociable al paciente/clínica.

---

### Punto 2 — Enriquecimiento Clínico del Reporte / Historia Clínica Mensual y Firma Electrónica

#### Nota de la reunión
Los nefrólogos identificaron datos clínicos adicionales que el médico debe poder aportar o consolidar en el **reporte o historia clínica mensual** del paciente:
1. **Peso** del paciente (peso registrado en control / comparación con peso seco).
2. **Presión arterial (PA)** (sistólica/diastólica).
3. **UF mensual** (**calculada automáticamente** por el sistema a partir de los intercambios del período).
4. **Anotaciones clínicas** del médico asociadas al período mensual.
5. **Firma electrónica del profesional** para poder **validar y compartir el documento entre distintas clínicas o centros de atención**.

#### Estado verificado actualmente en el código fuente
- Los servicios `MonthlyDialysisPdfService` y `FourWeeksDialysisPdfService` generan actualmente un PDF con cabecera básica (nombre, DNI, médico), promedio diario de cambios, tarjetas semanales y tabla diaria de recambios.
- No incluyen campos médicos mensuales de evolución (peso, PA, anotaciones del nefrólogo), no muestran una métrica consolidada explícita de **UF mensual automática** (aunque el endpoint `/api/patients/{id}/sessions/summary/month` ya calcula `totalInfusion`, `totalDrainage` y `totalBalance`), ni disponen de bloque de firma electrónica o sello institucional verificable.

#### Acciones requeridas
- Modelar entidad/registro de **evaluación clínica mensual médica** (`MonthlyClinicalEvaluation` o extensión del reporte mensual) vinculada a paciente, médico y mes (`YYYY-MM`), con: `weightKg`, `bloodPressureSystolic`, `bloodPressureDiastolic`, `clinicalNotes`, `doctorSignatureMetadata` / hash de verificación y datos de matrícula/clínica.
- Exponer métrica automática de **UF mensual** (total acumulado y promedio diario mensual con signo clínico correcto según Punto 7) en el panel médico y en el PDF mensual.
- Integrar la firma electrónica / validación digital en el reporte PDF mensual para interoperabilidad documental entre clínicas (en sinergia con [ADR 0007](../arquitectura/adr/ADR%200007%20Arquitectura%20Multi-tenant.md)).

---

### Punto 3 — Control de Stock de Bolsas del Paciente por Concentración

#### Nota de la reunión
Para el equipo médico y la logística asistencial del hospital/clínica resulta prioritario conocer **cuántas bolsas tiene el paciente en su domicilio en todo momento** para anticipar cuándo gestionar el envío de reposición.
- **Flujo operativo propuesto:**
  1. El paciente recibe su pedido mensual de bolsas junto con un recibo/remito que detalla las cantidades entregadas.
  2. El paciente carga en la app cuántas bolsas recibió, **diferenciado por concentración** (Amarilla, Verde, Roja / personalizada).
  3. Cada vez que el paciente registra un **cambio de diálisis**, la aplicación **descuenta automáticamente 1 bolsa** de la concentración correspondiente.
  4. Debe existir también la posibilidad de **ajuste manual** (correcciones de inventario, bolsas rotas, descartadas o contaminadas, o reposiciones extraordinarias).
  5. Posibilidad de emitir **alertas de bajo stock hacia los doctores / clínica** cuando las existencias caigan por debajo de un umbral mínimo o queden pocos días de cobertura.

#### Estado verificado actualmente en el código fuente
- Funcionalidad **inexistente** en el modelo de dominio actual (`Patient` y `Session` no gestionan inventario de insumos).

#### Acciones requeridas
- Diseñar módulo de **Inventario Domiciliario de Bolsas (`PatientBagStock` + `BagStockMovement`)** diferenciado por concentración:
  - Registro de **ingreso por pedido/remito** (fecha, número/referencia de recibo opcional, cantidades por concentración).
  - **Descuento automático transaccional** al crear un `Session` (`-1` bolsa en la concentración usada); contemplar también reversión/ajuste si un cambio se edita (cambio de concentración) o se elimina (`delete`).
  - **Ajuste manual** auditado (motivo: reposición extra, bolsa dañada/descartada, conteo físico).
  - **Cálculo de cobertura estimada** (ej. días restantes según prescripción diaria de cambios por concentración) y **alerta de bajo stock** visible en el dashboard médico/clínica.

---

### Punto 4 — Auditoría de Fecha Real de Creación del Cambio (Detección de Carga Asincrónica)

#### Nota de la reunión
Los nefrólogos remarcaron que para el criterio médico es fundamental conocer la **fecha y hora reales en que el cambio fue cargado en el sistema**, diferenciándola de la fecha/hora clínica declarada por el paciente.
- **Motivación clínica:** Si un paciente carga múltiples días de forma asincrónica y retrospectiva (por ejemplo, cargando varios días juntos antes de la consulta), ello puede constituir un indicio de **baja adherencia real o de invención/fabricación de registros** que no se realizaron. Es importante que el médico pueda detectarlo fácilmente.

#### Estado verificado actualmente en el código fuente
- En `Session.java` y la tabla `public.session` existen únicamente `date` (fecha declarada), `hour` (hora declarada) y `clinical_date` (derivada de `date` y `hour`).
- **No existe una columna `created_at` ni `updated_at`** generada por el servidor al momento de persistir el registro. En consecuencia, un registro cargado en tiempo real y un registro cargado con varios días de retraso resultan indistinguibles para el médico.

#### Acciones requeridas
- Incorporar en `Session` una marca temporal **inmutable del servidor**: `created_at` (`OffsetDateTime` / `Instant`, `nullable = false`, `updatable = false`, asignada en backend mediante `@CreationTimestamp` / `Instant.now()` y protegida contra alteración desde el DTO de entrada) y opcionalmente `updated_at`.
- Exponer `createdAt` en `SessionDto` (de solo lectura) y calcular en backend o frontend la **latencia de registro** ($\Delta t = \text{createdAt} - \text{fechaHoraCambio}$).
- Mostrar en el **Panel del Doctor** un indicador discreto (badge/ícono con tooltip: ej. *"Cargado el DD/MM a las HH:mm — X horas/días después"*) cuando el registro supere un umbral de carga diferida (ej. `> 12h` o `> 24h`), así como métricas de puntualidad/asincronía en el resumen del paciente, evitando exponer juicios punitivos en la vista del paciente.

---

### Punto 5 — Alertas Clínicas, Palabras Clave e Imagen de la Bolsa de Drenaje (Peritonitis)

#### Nota de la reunión
1. El equipo mostró **alto interés** en contar con alertas automáticas basadas en:
   - **Rangos anormales** (valores de UF/balance o volúmenes fuera de parámetros esperados).
   - **Tendencias peligrosas** (varios días consecutivos con retención o caída sostenida de la UF).
   - **Observaciones con palabras o frases clave** (síntomas de alarma infecciosa o mecánica).
2. **Nueva propuesta directa de los nefrólogos:** Permitir al paciente **adjuntar una fotografía de la bolsa de drenaje** (efluente peritoneal) dentro del registro del cambio para que el médico pueda **verificar visualmente la presencia de turbidez y sospecha de peritonitis** a distancia.

#### Estado verificado actualmente en el código fuente
- En backend (`Session.java`), `computeSeverityLevel()` ya clasifica las observaciones en Nivel 1 (crítico), Nivel 2 (mecánico) y Nivel 3 (informativo) mediante palabras clave simples, pero **aún no dispara alertas proactivas ni existe motor de alertas de rangos/tendencias**.
- En frontend ya existe `ObservationsTimelinePanel`, pero no hay soporte de adjuntos multimedia (`imageUrl` / almacenamiento de imágenes de efluente) ni filtros/badges por nivel de riesgo en la lista general de pacientes.

#### Acciones requeridas
- Consolidar e implementar el motor de alertas clínicas definido en Estrategia_Alertas_Clinicas y Notificaciones y alertas, calibrado con la convención de signos confirmada en el Punto 7.
- Diseñar e incorporar la capacidad de **adjuntar imagen de la bolsa drenada** en `Session` (ej. carga segura en Supabase Storage con bucket privado, políticas RLS/URLs firmadas temporales y vista en el detalle médico con recomendaciones de iluminación/encuadre para no inducir errores de apreciación cromática).

---

### Punto 6 — Línea Continua en Cero en el Gráfico de Balance Diario Mensual

#### Nota de la reunión
Solicitaron agregar en el gráfico de **balance diario mensual** una **línea continua en el valor cero (`0`)** para delimitar visualmente con total claridad los días con resultado positivo (retención) de los días con resultado negativo (extracción neta / UF).

#### Estado verificado actualmente en el código fuente
- En `_DailyUltrafiltrationChart` (`patient_detail_for_doctor_screen.dart`, líneas 1076–1096), `primaryXAxis` utiliza `crossesAt: 0` con `AxisLine(width: 1.5, color: Colors.grey)`, lo que ubica las etiquetas de días sobre la línea de cero y puede quedar visualmente confuso cuando hay barras hacia arriba y hacia abajo o cuando no hay datos positivos. Además, las líneas de grilla son punteadas (`dashArray: [5, 5]`).

#### Acciones requeridas
- Incorporar explícitamente una **línea de referencia horizontal continua en `Y = 0`** (ej. mediante `PlotBand` en `primaryYAxis` con `start: 0, end: 0, borderWidth: 1.5–2, borderColor` contrastado y sin `dashArray`, separando visualmente la línea base `0` de las etiquetas del eje X ubicadas en la parte inferior del gráfico) para distinguir instantáneamente zona de extracción (negativa, bajo cero) vs. zona de retención (positiva, sobre cero).

---

### Punto 7 — CRÍTICO: Corrección de Signo y Convención Oficial de Ultrafiltración (UF) y Retención

#### Nota de la reunión (transcripción técnica consolidada)
> *"La ultrafiltración y retención se calcula como un promedio de los días del rango que se quiere calcular, por ejemplo semanal. Que los totales de los días sean negativos indica una extracción neta de líquido (`infusión - drenaje`) y un promedio (UF) negativo indica que el paciente extrajo más líquido del que infundió; un promedio positivo indica retención. Hay que ajustar el cálculo actual de esos valores porque tenemos invertido el signo."*

#### Diagnóstico exacto respecto al código actual y ADRs previos
Esta definición clínica **resuelve definitivamente** la incertidumbre histórica documentada en ADR 0003 y **obliga a rectificar la presentación adoptada en ADR 0005**:

1. **Confirmación de la fórmula base (`infusión - drenaje`):**
   - Los nefrólogos confirmaron explícitamente la convención ya utilizada en `Session.java` (`partial = infusion - drainage`) y en los totales diarios del gráfico de balance:
     $$\text{Parcial} = \text{Infusión} - \text{Drenaje}$$
     - **Resultado negativo (`< 0`):** Extracción neta de líquido corporal (**UF**).
     - **Resultado positivo (`> 0`):** Acumulación / **Retención** de líquido.
2. **Inversión / supresión de signo detectada en los promedios semanales actuales:**
   - En `MonthlyUltrafiltrationCalculator` y `FourWeeksUltrafiltrationCalculator` (`monthly_ultrafiltration_summary.dart` y `four_weeks_ultrafiltration_summary.dart`), el cálculo actual aplica `sum.abs() / closedDays`, eliminando el signo negativo real del promedio semanal (y en la versión previa al 2/12 de `ADR 0005` incluso anteponía `+` a la UF, invirtiendo el signo respecto de la tabla y el gráfico diario).
   - Asimismo, mientras el gráfico diario (`_DailyUltrafiltrationChart`) y su línea de media mensual muestran valores **negativos** para UF (ej. `-450 ml`), las tarjetas semanales superiores muestran valores positivos o sin signo (`450 ml/día` o `+450 ml/día`), generando una discrepancia directa frente al criterio del nefrólogo.
3. **Regla clínica validada a implementar (ver [ADR 0011](../arquitectura/adr/ADR%200011%20Convencion%20clinica%20validada%20UF%2C%20concentraciones%20y%20auditoria%20Hospital%20Penna.md)):**
   - Para cualquier rango temporal (semanal, 4 semanas o mensual):
     $$\text{Promedio de UF / Retención} = \frac{\sum_{d \in \text{días}} (\text{Infusión}_d - \text{Drenaje}_d)}{N}$$
   - **Promedio negativo (`< 0`, ej. `-480 ml/día`):** Indica **UF** (el paciente extrajo más líquido del que infundió).
   - **Promedio positivo (`> 0`, ej. `+150 ml/día`):** Indica **Retención** (el paciente retuvo líquido).
   - **Promedio igual a cero (`0 ml/día`):** Estado **Neutro**.
   - Se debe revisar la consistencia entre tarjetas semanales, resumen mensual del paciente/médico, gráfico diario y ambos reportes PDF (`MonthlyDialysisPdfService` y `FourWeeksDialysisPdfService`), junto con sus respectivos tests unitarios (`monthly_ultrafiltration_calculator_test.dart`).
   - *Nota metodológica a verificar también en código:* Confirmar si el divisor $N$ debe ser la cantidad de días transcurridos del rango (`closedDays`, ej. 7 días) o la cantidad de días con registros válidos cuando existan días sin carga (en `_DailyUltrafiltrationChart` la `mean` divide por `daysWithData`, mientras que `MonthlyUltrafiltrationCalculator` divide por `closedDays`).

---

## Trazabilidad con el Cuestionario de Entrevista (`Preguntas primera entrevista` / `Preguntas a nefrologos`)

| Tema / Pregunta previa | Estado tras reunión 2026-12-02 | Hallazgo / Confirmación |
| :--- | :---: | :--- |
| **P1 (§1):** ¿Cómo leen el cálculo del parcial (`infusión - drenaje` vs `drenaje - infusión`)? | ✅ **Respondida** | Confirman **`infusión - drenaje`**: negativo = extracción neta (UF); positivo = retención. Promedios de rango conservan ese mismo signo. |
| **P3 / P26 (§6):** ¿Concentraciones disponibles en Argentina y marcas? | ✅ **Respondida y acotada** | Dos empresas principales: **Nefra (`2,3%` verde, `4,25%` roja — esquema actual)** y **Baxter (`2,5%` verde — reservada para grupos futuros)**. |
| **P5 / P36 (§8):** Utilidad de reportes y mejoras al PDF / historia clínica | ✅ **Respondida** | Valoran el formato y solicitan sumar: peso, presión arterial, UF mensual automática, anotaciones médicas y firma electrónica inter-clínicas. |
| **P8 / P49 (§10):** Funcionalidades nuevas más valoradas | ✅ **Respondida** | Stock de bolsas por concentración con descuento automático, fecha real de carga (`created_at`), alertas clínicas y foto de bolsa drenada. |
| **P2, P3, P4 (§1):** Umbrales numéricos exactos de UF baja / días consecutivos | ⏳ **Pendiente (2ª ronda)** | Confirmaron interés en alertas por rangos anormales y tendencias peligrosas; falta definir umbrales numéricos de disparo por paciente/protocolo. |
| **P41–P45 (§9):** Horarios de revisión y flujo con enfermería | ⏳ **Pendiente (2ª ronda)** | A relevar al diseñar el flujo operativo del panel de alertas y stock bajo. |

---

## Aporte Estructurado para la Tesis de Grado (Material Base para Redacción)

> [!NOTE]
> **Ubicación sugerida en `Tesis Islas Agustin.docx`:**
> - **Capítulo 6 (§6.6 — Validación con especialistas / Resultados y discusión):** Evidencia cualitativa de validación clínica externa con nefrólogos del Hospital Penna.
> - **Capítulo 4 (Diseño e implementación) / Capítulo 5:** Justificación de la convención de signos adoptada (`infusión - drenaje` con promedio negativo para UF) y corrección de concentraciones por proveedor local.
> - **Capítulo 7 (§7.2 Limitaciones y §7.3 Trabajo futuro):** Incorporación formal de las líneas de evolución clínica validadas por especialistas (stock de insumos, auditoría anti-registro retrospectivo mediante `created_at`, adjuntos fotográficos de efluente peritoneal y firma electrónica interinstitucional).

### Bloque de redacción académica base (estilo `tesis-writer`, tercera persona)

```markdown
#### 6.6.X. Validación Clínica Externa con Especialistas en Nefrología

Con el propósito de contrastar la adecuación clínica del prototipo funcional frente a la práctica médica real en el sistema de salud público argentino, se llevó a cabo una sesión de evaluación y entrevista estructurada con un equipo de médicos nefrólogos del Hospital Interzonal General de Agudos Dr. José Penna de la ciudad de Bahía Blanca (2 de diciembre de 2026). Durante la instancia de validación se presentó la arquitectura operativa de RenApp, los flujos de registro del paciente y el panel analítico longitudinal del profesional.

Los especialistas validaron la pertinencia práctica de la plataforma como instrumento de apoyo al seguimiento ambulatorio de la Diálisis Peritoneal Continua Ambulatoria (DPCA), destacando su capacidad para consolidar tendencias diarias y eliminar errores aritméticos respecto de las planillas manuscritas tradicionales. Asimismo, la interacción permitió precisar convenciones de dominio y detectar oportunidades concretas de mejora clínica y logística:

1. **Rigor en la convención aritmética de la ultrafiltración y promedios de rango:** El equipo médico ratificó la fórmula transaccional basada en el balance hidroelectrolítico ($\text{Infusión} - \text{Drenaje}$), donde los totales diarios negativos expresan una extracción neta efectiva de líquido corporal. Consecuentemente, se estableció que los promedios periódicos (semanales o mensuales) deben preservar dicha convención de signo, de modo que un promedio negativo represente ultrafiltración efectiva y un promedio positivo manifieste retención hídrica, corrigiendo las inconsistencias de signo identificadas en la visualización de resumen semanal del prototipo inicial.
2. **Estandarización de concentraciones según insumos comerciales locales:** Se constató que las dos empresas proveedoras predominantes en el ámbito sanitario local (**Nefra** y **Baxter**) comparten la codificación cromática de las bolsas (amarilla $1,5\%$, verde y roja $4,25\%$), difiriendo en la concentración osmótica de la bolsa intermedia verde ($2,3\%$ en Nefra frente a $2,5\%$ en Baxter). Para la etapa actual se consolidó el esquema vigente (**$1,5\%$, $2,3\%$ y $4,25\%$**), corrigiendo referencias previas inconsistentes ($2,4\%$ y $3,8\%$) y proyectando grupos diferenciados por empresa hacia el trabajo futuro.
3. **Trazabilidad temporal de la carga de datos:** Los nefrólogos señalaron como requisito crítico de confiabilidad clínica el registro inmutable de la fecha y hora reales de creación en servidor, a fin de distinguir los registros ingresados en tiempo real de aquellos cargados de manera asincrónica o retrospectiva, mitigando el riesgo de omisiones encubiertas o datos fabricados.
4. **Control domiciliario de inventario de bolsas:** Se identificó una necesidad operativa no cubierta por las soluciones convencionales de registro: el seguimiento del stock remanente de bolsas en el domicilio del paciente diferenciado por concentración, mediante la carga inicial del remito de entrega mensual y el descuento automático con cada cambio registrado, habilitando alertas tempranas de reposición para el centro tratante.
5. **Ampliación del reporte clínico mensual y tamizaje visual de peritonitis:** Se propuso enriquecer la historia clínica mensual exportable con variables de control presencial (peso corporal, tensión arterial, ultrafiltración mensual calculada automáticamente, anotaciones del especialista y firma electrónica para validación interinstitucional), además de la captura fotográfica del efluente drenado como insumo complementario para la evaluación remota de turbidez ante sospecha de peritonitis.

Tabla 6.X: *Síntesis de hallazgos, validaciones y requerimientos emergentes de la evaluación con especialistas (Hospital Penna).*

| Eje Evaluado | Validación / Hallazgo Clínico | Impacto en el Sistema y Trabajo Futuro |
| :--- | :--- | :--- |
| Convención volumétrica (UF y Retención) | Confirmación de $\text{Infusión} - \text{Drenaje}$; promedio negativo = UF y positivo = retención. | Ajuste del signo en calculadoras semanales, reportes PDF y adición de línea continua en cero en gráfico diario. |
| Concentraciones comerciales | Esquema actual Nefra ($1,5\% / 2,3\% / 4,25\%$); Baxter utiliza verde al $2,5\%$ (futuro). | Corrección de porcentajes en código/UI ($2,3\%$ y $4,25\%$) y grupos futuros por empresa (**Nefra** / **Baxter**). |
| Confiabilidad del dato | Necesidad de distinguir carga en tiempo real vs. carga asincrónica retrospectiva. | Incorporación de marca temporal de servidor inmutable (`created_at`) e indicador médico de carga diferida. |
| Logística domiciliaria de insumos | Necesidad de conocer stock remanente por concentración para planificar envíos. | Módulo de inventario con carga de recibo mensual, descuento por cambio, ajuste manual y alertas de bajo stock. |
| Historia clínica mensual y seguridad diagnóstica | Demanda de peso, PA, UF mensual automática, notas médicas, firma electrónica y foto de bolsa drenada. | Extensión del modelo clínico del reporte mensual (inter-clínicas), motor de alertas y almacenamiento seguro de imágenes. |
```

---

## Referencias Cruzadas en el Vault

- Decisión arquitectónica resultante: [ADR 0011](../arquitectura/adr/ADR%200011%20Convencion%20clinica%20validada%20UF%2C%20concentraciones%20y%20auditoria%20Hospital%20Penna.md)
- Plan de ejecución paso a paso: Plan de Implementación: Validación Hospital Penna
- Antecedentes históricos: ADR 0003 · ADR 0005
- Preguntas de entrevista: Preguntas primera entrevista · Preguntas a nefrologos
- Backlog impactado: Backlog funcional · Backlog tecnico
- Evaluación de tesis: [Resultados y discusion](Resultados%20y%20discusion.md)
