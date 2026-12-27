# ADR 0004 - Corte de jornada clínica vs día calendario (asignación de recambios)

## Estado

Aceptada e implementada — Opción C: Modelo de fecha clínica con corte inteligente a las 02:00 AM e indicador visual de cambio nocturno.

## Contexto

### El problema real

En diálisis peritoneal domiciliaria, los pacientes realizan típicamente 4 recambios (cambios de bolsa) distribuidos a lo largo de las 24 horas. El último recambio de la jornada suele realizarse antes de dormir o durante la madrugada, frecuentemente entre las 22:00 y las 01:00 del día siguiente.

En el **registro físico** (cuaderno/planilla), el paciente o familiar anota los 4 cambios bajo una misma fila de fecha, sin importar que el último cambio haya ocurrido después de medianoche. Ejemplo real de la planilla:

```
┌──────────┬───────┬─────┬─────┬──────┬─────────┬─────────┬───────┐
│  FECHA   │ HORA  │ B   │ CON │ INFO │ DRENAJE │ PARCIAL │ TOTAL │
├──────────┼───────┼─────┼─────┼──────┼─────────┼─────────┼───────┤
│ 27-2-24  │  7:30 │  1  │ 1,5 │ 1500 │  1560   │   -60   │       │
│ Martes   │ 12:00 │  2  │ 1,5 │ 1500 │  1585   │   -85   │       │
│          │ 18:00 │  3  │ 1,5 │ 1500 │  1550   │   -50   │       │
│          │ 00:30 │  4  │ 1,5 │ 1500 │  1575   │   -75   │  -270 │
└──────────┴───────┴─────┴─────┴──────┴─────────┴─────────┴───────┘
```

> El cambio 4 a las **00:30** del 28-2-24 queda correctamente agrupado en el martes 27. El total del día (-270) incluye los 4 cambios como una unidad clínica coherente.

### Cómo funciona hoy el sistema

El sistema actual usa estrictamente `LocalDate` (00:00–23:59) para agrupar sesiones. La entidad `Session` almacena:

- `date` (`LocalDate`) — la fecha calendario que el paciente selecciona o que se asigna automáticamente.
- `hour` (`LocalTime`) — la hora del recambio.

El campo `date` es la clave de agrupación en:
- Consulta por día: `findByPatientIdAndDateOrderByHourDesc`
- Consulta por rango: `findByPatientIdAndDateBetweenOrderByDateDescHourDesc`
- Resumen diario: `summarizeSessionsByDay`
- Resumen mensual: `summarizeSessionsByMonth`
- PDF (4 semanas y mensual): `_groupByDate()`

### Consecuencia del diseño actual

Si el paciente registra el cambio 4 a las 00:30 y el sistema asigna `date = 2024-02-28`:

1. **Martes 27** queda con 3 cambios → el total diario no refleja la jornada clínica completa.
2. **Miércoles 28** inicia con 1 cambio fantasma (bolsa 4 del día anterior) → distorsiona el conteo y el balance.
3. **Reportes PDF** muestran una distribución que no coincide con la planilla física → el médico pierde confianza en la herramienta.

---

## Análisis de las opciones originales

### Opción A — Ventana horaria configurable (corte automático)

**Descripción:** Todo recambio registrado entre 00:00 y una hora configurable (ej. 06:00) se asigna automáticamente a la jornada clínica del día anterior.

**Ventajas:**
- Totalmente automático: el paciente no tiene que pensar ni decidir nada.
- Simple de implementar: `if (hour < CUTOFF) then clinicalDate = date - 1`.
- Predecible y consistente en todos los reportes.

**Desventajas y riesgos críticos:**
- ⚠️ **Rigidez peligrosa.** Si el corte es a las 06:00 y un paciente hace su primer cambio a las 05:30 (porque se levantó temprano), ese cambio se asigna al día anterior. Un cambio legítimo del día nuevo se "come" la jornada vieja.
- ⚠️ **No hay hora universal.** Cada paciente tiene su propio ritmo. Un corte a las 02:00 puede ser correcto para un paciente y absurdo para otro.
- ⚠️ **Configurable por quién.** Si lo configura el paciente, agrega complejidad a usuarios que pueden ser ancianos. Si lo configura el médico, requiere conocimiento del horario del paciente.
- ⚠️ **Invisibilidad.** El paciente no percibe que su cambio fue reasignado. Puede generar confusión al revisar los registros ("registré a las 00:30 pero no aparece hoy").

**Veredicto:** Resuelve el caso común pero falla silenciosamente en casos borde. No es confiable como única estrategia.

---

### Opción B — Asignación manual en madrugada (pregunta explícita)

**Descripción:** Si el paciente registra un cambio entre las 00:00 y las 04:00, el sistema muestra un diálogo: "¿Este recambio pertenece a la sesión de ayer?"

**Ventajas:**
- Respeta la intención del paciente: es él quien decide.
- Flexible para cualquier horario.

**Desventajas y riesgos críticos:**
- ⚠️ **Fricción y confusión.** Un paciente anciano a las 00:30, con sueño, debe interpretar una pregunta abstracta sobre "jornada clínica". ¿Qué significa "sesión de ayer"? ¿Ayer cuándo?
- ⚠️ **Error humano frecuente.** El paciente puede responder mal por apuro, cansancio o confusión. Una mala respuesta corrompe los totales silenciosamente.
- ⚠️ **Inconsistencia.** Si un día responde "sí" y al siguiente "no" por la misma situación, los datos quedan incoherentes.
- ⚠️ **Interrupción del flujo.** En el registro físico el paciente simplemente anota; no hay pregunta que responder. La app debería ser igual de directa.
- ⚠️ **Ventana arbitraria.** ¿Por qué 00:00–04:00? Si el corte es a las 04:00, un cambio a las 04:01 no recibe la pregunta pero podría necesitarla.

**Veredicto:** Traslada la complejidad al paciente en el peor momento posible (madrugada, cansancio). No es aceptable para la población objetivo.

---

## Propuesta: Opción C — Modelo de fecha clínica con corte inteligente + indicador visual

### Filosofía

> Replicar fielmente el comportamiento de la planilla física: el paciente anota la hora real, y los cambios de una misma "jornada de tratamiento" quedan agrupados bajo un solo día, incluso si el último cruzó la medianoche. **Sin preguntas**, **sin configuración**, **sin sorpresas**.

### Diseño del modelo

#### 1. Nuevo campo: `clinicalDate`

Agregar un campo `clinicalDate` (`LocalDate`) a la entidad `Session`, calculado automáticamente por el backend al crear o actualizar una sesión.

```
clinicalDate = (hour < CLINICAL_CUTOFF) ? date.minusDays(1) : date
```

Donde `CLINICAL_CUTOFF` es una constante del sistema: **02:00 AM** (actualizada desde el 05:00 AM inicial).

**Justificación del valor 02:00:**
- En la práctica de diálisis peritoneal, el primer cambio del día ocurre típicamente entre las 06:00 y las 08:00 (al despertar).
- Es extremadamente raro que un último cambio de la jornada ocurra después de las 03:00–04:00 AM.
- El rango 00:00–04:59 cubre los escenarios más comunes de "último cambio nocturno" con margen de seguridad razonable.
- Valor más conservador que 06:00: reduce el riesgo de capturar accidentalmente el primer cambio legítimo del nuevo día.
- Pendiente de confirmación con criterio médico.

#### 2. Regla de persistencia

| Campo | Semántica | Quién lo define | Ejemplo |
|-------|-----------|-----------------|---------|
| `date` | Fecha calendario real del registro (timestamp) | Sistema / Paciente | `2024-02-28` |
| `hour` | Hora real del recambio | Paciente | `00:30` |
| `clinicalDate` | Jornada clínica a la que pertenece el recambio | Backend (calculado) | `2024-02-27` |

- `date` y `hour` nunca se alteran: son la marca de tiempo real.
- `clinicalDate` es derivado y se usa para **agrupar, totalizar y reportar**.
- Si se modifica `date` u `hour` (edición), se recalcula `clinicalDate`.

#### 3. Regla de cálculo (pseudocódigo backend)

```java
private static final LocalTime CLINICAL_CUTOFF = LocalTime.of(2, 0);

@PrePersist
@PreUpdate
public void computeClinicalDate() {
    if (this.hour != null && this.hour.isBefore(CLINICAL_CUTOFF)) {
        this.clinicalDate = this.date.minusDays(1);
    } else {
        this.clinicalDate = this.date;
    }
}
```

#### 4. Impacto en queries

Todas las consultas que agrupan por día deben usar `clinicalDate` en lugar de `date`:

| Operación | Actual | Propuesto |
|-----------|--------|-----------|
| Sesiones del día | `findByPatientIdAndDate` | `findByPatientIdAndClinicalDate` |
| Resumen diario | `summarizeSessionsByDay(date)` | `summarizeSessionsByDay(clinicalDate)` |
| Rango mensual | `dateBetween(start, end)` | `clinicalDateBetween(start, end)` |
| PDF agrupación | `_groupByDate()` en frontend | `_groupByClinicalDate()` |

#### 5. Indicador visual: "cambio nocturno"

Para que el usuario entienda que un cambio fue registrado después de medianoche pero pertenece a la jornada del día anterior, se agrega un **indicador visual sutil** en la UI y en los reportes PDF:

**En la app (Flutter):**
- En la tarjeta del cambio, si `date != clinicalDate`, mostrar junto a la hora un ícono de luna (🌙) o un badge con el texto "Noche" en color ámbar suave.
- Tooltip o texto secundario: "Registrado el 28/02 a las 00:30".
- El cambio aparece agrupado bajo el día 27/02, exactamente como en la planilla.

**En el PDF:**
- Junto a la hora del cambio nocturno, agregar un asterisco o el símbolo de luna.
- Al pie de la tabla, una nota aclaratoria: `* Cambio registrado después de medianoche, asignado a la jornada del día anterior.`

**Ejemplo visual en la app:**

```
┌─────────────────────────────────────────────┐
│  📅 Martes 27/02/2024                       │
├─────────────────────────────────────────────┤
│  Cambio 1 · 07:30          1500 → 1560  -60 │
│  Cambio 2 · 12:00          1500 → 1585  -85 │
│  Cambio 3 · 18:00          1500 → 1550  -50 │
│  Cambio 4 · 00:30 🌙       1500 → 1575  -75 │
│            (reg. 28/02)                      │
├─────────────────────────────────────────────┤
│  Total del día                         -270  │
└─────────────────────────────────────────────┘
```

**Ejemplo visual en el PDF:**

```
┌──────────┬────────┬─────┬──────┬─────────┬─────────┬───────┐
│  FECHA   │  HORA  │  B  │ INFO │ DRENAJE │ PARCIAL │ TOTAL │
├──────────┼────────┼─────┼──────┼─────────┼─────────┼───────┤
│ 27/02    │  07:30 │  1  │ 1500 │  1560   │   -60   │       │
│ Martes   │  12:00 │  2  │ 1500 │  1585   │   -85   │       │
│          │  18:00 │  3  │ 1500 │  1550   │   -50   │       │
│          │ *00:30 │  4  │ 1500 │  1575   │   -75   │  -270 │
├──────────┼────────┼─────┼──────┼─────────┼─────────┼───────┤
│ * Registrado después de medianoche (28/02)          │       │
└─────────────────────────────────────────────────────┴───────┘
```

### Arquitectura de la solución

#### Backend (Spring Boot / JPA)

1. **Migración de base de datos:** agregar columna `clinical_date` (`DATE`, NOT NULL, con default = `date`).
2. **Migración de datos existentes:** script SQL que recalcula `clinical_date` para registros previos según la regla de corte.
3. **Entidad Session:** nuevo campo `clinicalDate` con `@PrePersist` / `@PreUpdate` para cálculo automático.
4. **Repository:** nuevos métodos de consulta por `clinicalDate`.
5. **Service:** adaptar `summarizeSessionsByDay` y `summarizeSessionsByMonth` para agrupar por `clinicalDate`.
6. **DTO:** agregar campo `clinicalDate` en `SessionDto` para que el frontend sepa si fue reasignado.
7. **Constante de corte:** definida en una clase de configuración, no hardcodeada en la entidad.

#### Frontend (Flutter)

1. **SessionDto:** agregar campo `clinicalDate`.
2. **Agrupación:** toda lógica de `_groupByDate` / `_groupByDay` debe usar `clinicalDate`.
3. **PatientTodayScreen:** la consulta por "hoy" usa `clinicalDate` → un cambio a las 00:30 del día actual aparece en el día anterior.
4. **Indicador visual:** badge/ícono en `SessionExpansionCard` cuando `date != clinicalDate`.
5. **PDF services:** `_groupByDate` → `_groupByClinicalDate`, agregar nota al pie si hay cambios nocturnos.

#### API

- Los endpoints existentes (`/sessions/day/{day}`, `/sessions/summary/month`) reciben el mismo parámetro pero internamente filtran por `clinicalDate`.
- No se necesitan nuevos endpoints.

### Caso borde contemplado: ¿qué pasa si alguien realmente se levanta a las 02:00 a hacer su primer cambio?

Este es el caso borde de la Opción A. Con la Opción C y corte a las 02:00:

- Si un paciente se levanta exactamente a las 02:00 y hace su **primer cambio del día**, un cambio a las 02:00 en punto **no** sería reasignado (porque `02:00 < 02:00` es falso); sí lo sería uno a las 01:59.
- **Mitigación posible (futura):** Si el sistema detecta que ya existen 4 cambios asignados a la jornada clínica anterior, podría interpretar que este nuevo cambio es el primero de una nueva jornada. Esto se puede implementar como mejora posterior si se detecta que ocurre en la práctica.
- **Mitigación inmediata:** El corte a las 02:00 (en lugar de 05:00 o 06:00) reduce aún más este riesgo: es sumamente raro que un primer cambio del día ocurra antes de las 02:00. El paciente siempre puede editar la fecha manualmente si fuera necesario.

### Caso borde contemplado: paciente registra a las 02:00 pero es el primer cambio del día siguiente

- Si el paciente tiene un horario atípico (ej. turno nocturno) donde su primer cambio es a las 02:00, el corte automático lo asignaría al día anterior.
- Este caso es extremadamente infrecuente en diálisis peritoneal domiciliaria (los pacientes están en reposo nocturno).
- Si se confirmara que existe este caso, se puede evaluar en el futuro hacer el corte configurable por paciente como mejora incremental.

---

## Decisiones necesarias

1. **Confirmar hora de corte.** El valor adoptado es **02:00 AM**. Validar con criterio médico que no hay protocolos donde el primer cambio del día ocurre antes de las 02:00.
2. **Confirmar el indicador visual.** ¿El ícono de luna (🌙) y la nota al pie en el PDF son suficientes para comunicar la reasignación?
3. **Estrategia de migración.** ¿Se recalculan todos los registros históricos o solo los nuevos?
4. **Nombre del campo.** ¿`clinicalDate` o `journeyDate` (`fechaJornada`)?

## Riesgos

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| Corte a las 06:00 captura un primer cambio legítimo del día nuevo | Baja | Medio | Edición manual + posible lógica de "jornada completa" futura |
| Paciente no entiende por qué su cambio de las 00:30 aparece en "ayer" | Media | Bajo | Indicador visual de luna + nota aclaratoria |
| Médico cuestiona discrepancia entre hora real y fecha clínica | Baja | Medio | Ambas fechas visibles: `clinicalDate` para agrupar, `date` + `hour` para auditoría |
| Migración de datos existentes corrompe totales históricos | Baja | Alto | Script de migración con dry-run y validación de totales antes/después |

## Estado de Implementación

**Implementada en Julio 2026** aplicando la **Opción C**:
- **Backend**: Campo `clinical_date` añadido a la tabla `session` con cálculo en el ciclo de vida de JPA (`@PrePersist` / `@PreUpdate`). Script de backfill para sesiones históricas integrado en `DataMigrationRunner`. Carga masiva verificada para paciente de prueba (`SamipeDataLoaderRunner`).
- **Frontend**: Añadido getter `effectiveDate` en `SessionDto`. Implementado ícono 🌙 y tooltip en `SessionExpansionCard`. Vistas de historial y reportes PDF (`monthly_dialysis_pdf_service.dart`, `four_weeks_dialysis_pdf_service.dart`) refactorizadas para agrupar por fecha clínica.

### Addendum Octubre 2026: Inversión de Paradigma Frontend

Se detectó un problema de usabilidad: los pacientes ingresan instintivamente la **fecha clínica** en el formulario en lugar de la **fecha calendario**, lo que provocaba que el backend restara un día extra por error.

**Solución Implementada:**
- El formulario del frontend ahora solicita la **Jornada Clínica**.
- El frontend calcula la **fecha calendario real** sumándole un día a la jornada clínica si la hora indicada es previa a `CLINICAL_CUTOFF` (02:00 AM).
- El backend permanece intacto; recibe la fecha calendario real, le resta un día (según la regla original) y lo guarda en la base de datos bajo la fecha clínica original deseada por el paciente.

> **Nota Tesis:** Este problema de UX, el concepto de "doble ajuste" y la solución de "Inversión de Paradigma" en la toma de datos (el Frontend asume el modelo mental y hace la traducción para el Backend) debe ser ajustado y documentado exhaustivamente en el manuscrito de la tesis.

## Apéndice: Resumen comparativo de opciones

| Criterio | Opción A (Corte auto) | Opción B (Pregunta) | **Opción C (Recomendada)** |
|----------|----------------------|--------------------|-----------------------------|
| Esfuerzo del paciente | Ninguno | Alto (decidir, madrugada) | Ninguno |
| Riesgo de error del usuario | Medio (caso borde silencioso) | Alto (respuesta incorrecta) | Bajo (caso borde visible) |
| Fidelidad con planilla física | Alta | Variable | **Máxima** |
| Transparencia | Baja (invisible) | Alta (pero confusa) | **Alta (indicador visual)** |
| Complejidad técnica | Baja | Media | Media |
| Impacto en UI/UX | Nulo | Negativo (modal intrusivo) | Positivo (indicador informativo) |
| Impacto en reportes PDF | Requiere adaptación | Requiere adaptación | Requiere adaptación + nota |
| Adaptable a futuro | Difícil de personalizar | Ya es manual | Extensible (corte por paciente) |
