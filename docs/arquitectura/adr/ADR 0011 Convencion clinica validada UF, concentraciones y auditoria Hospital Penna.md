# ADR 0011 - Convención Clínica Validada de UF, Concentraciones Locales y Trazabilidad Temporal (Hospital Penna)

## Estado

**Aprobada por validación clínica (2026-12-02) — Implementado en código el Bloque A completo (Pasos 1, 2, 3, 3B y rendimiento osmótico `GlucoseLoadCalculator`); formalmente diferidos a trabajo futuro post-tesis `created_at` (Paso 4) y grupos por empresa `Nefra/Baxter` (Paso 5) (cierre 2026-12-08)**

> Supersede parcialmente al ADR 0005 y cierra definitivamente la pregunta clínica de ADR 0003 con evidencia empírica de especialistas nefrólogos del Hospital Penna.

---

## Contexto

Durante el desarrollo previo de RenApp coexistieron dos criterios sobre la expresión matemática y visual de la Ultrafiltración (UF):
1. En el ADR 0003 se dejó abierto si el cálculo base debía ser `infusion - drainage` (convención de balance) o `drainage - infusion` (convención ISPD).
2. En el ADR 0005 se mantuvo `infusion - drainage` en los cambios individuales, pero en las tarjetas de resumen semanal (`MonthlyUltrafiltrationCalculator` y `FourWeeksUltrafiltrationCalculator`) se ocultó el signo mediante `sum.abs()` (e inicialmente se mostraba `+` en UF), provocando una **inversión de signo** respecto del balance diario.
3. En paralelo, las concentraciones de dextrosa mostraban inconsistencias entre pantallas (`Verde 2,4%` desactualizado en el perfil del paciente, `3,8%` en el formulario y backend cuando la bolsa roja vigente es `4,25%`).
4. Finalmente, el modelo `Session` carecía de marca temporal inmutable del servidor (`created_at`), impidiendo distinguir cargas en tiempo real de cargas retrospectivas asincrónicas.

En la reunión de validación clínica del **02/12/2026** con el equipo de nefrólogos del Hospital Interzonal Dr. José Penna (ver [Validación Clínica Hospital Penna](../../evaluacion/Validacion%20clinica%20Hospital%20Penna%202026-12-02.md)), se definieron las convenciones oficiales para la práctica clínica local.

---

## Decisiones Adoptadas

### 1. Convención Unificada de Balance, UF y Promedios de Rango
- **Fórmula base inmutable:** Se confirma oficialmente la convención de balance:
  $$\text{Parcial} = \text{Infusión} - \text{Drenaje}$$
  - **Total diario negativo ($\sum \text{Parcial} < 0$):** Extracción neta de líquido corporal (**UF**).
  - **Total diario positivo ($\sum \text{Parcial} > 0$):** Acumulación / **Retención** de líquido.
- **Promedio de rango (semanal, 4 semanas o mensual):**
  $$\text{Promedio} = \frac{\sum_{d \in \text{días}} \text{Total}_d}{N}$$
  - Se **elimina la supresión/inversión de signo (`abs()` / `+` en UF)** en `MonthlyUltrafiltrationCalculator`, `FourWeeksUltrafiltrationCalculator`, `WeeklyFluidSummaryItem` y reportes PDF.
  - Un **promedio negativo** (ej. `-480 ml/día`) indica **UF** (el paciente extrajo más líquido del que infundió).
  - Un **promedio positivo** (ej. `+150 ml/día`) indica **Retención**.
  - Se mantiene la codificación cromática clínica (verde para extracción/UF, terracota/rojo para retención) y los tooltips educativos, alineando el signo mostrado en tarjetas semanales, resumen mensual, gráfico diario y PDFs.
- **Línea de referencia cero en gráfico diario:** En `_DailyUltrafiltrationChart` se incorporará una **línea continua horizontal en `Y = 0`** para delimitar inequívocamente la zona positiva (retención) de la negativa (UF).

### 2. Esquema de Concentraciones Locales (Nefra Actual / Baxter Futuro)
- **Esquema vigente único en RenApp (Nefra):**
  - **Amarillo:** `1,5%`
  - **Verde:** `2,3%`
  - **Rojo:** **`4,25%`** *(siempre `4,25%`; se reemplaza el `3,8%` previo en código, validaciones y documentación)*.
- **Diferenciación futura por empresa (fuera del alcance inmediato):**
  - **Nefra:** Amarillo `1,5%` · Verde `2,3%` · Rojo `4,25%`.
  - **Baxter:** Amarillo `1,5%` · Verde `2,5%` · Rojo `4,25%` *(no se incorpora por el momento; se implementará en el futuro mediante grupos diferenciados por empresa).*
- **Corrección implementada:**
  - Corregido `Verde 2,4%` → `Verde 2,3%` y `Rojo 3,8%` → `Rojo 4,25%` en `patient_profile_screen.dart`, `session_create_bottom_sheet.dart`, `session_create_bottom_sheet_v2.dart` y `custom_concentrations_editor.dart`, con formateo decimal `4,25%` vía `concentration_formatter.dart`.
  - Corregido el mapeo cromático de `_ConcentrationPieChart` (`patient_detail_for_doctor_screen.dart`) y `session_expansion_card.dart` para reconocer estrictamente `1.5` (Amarillo), `2.3` (Verde) y `4.25` (Rojo).
  - Actualizados `SessionServiceImpl.FIXED_CONCENTRATIONS`, `PatientServiceImpl.FIXED_CONCENTRATIONS` y `DataMigrationRunner` (`3.8` → `4.25`).

### 3. Auditoría Temporal de Creación (`created_at`) para Detección de Carga Asincrónica
- La entidad `Session` debe persistir una marca temporal inmutable generada exclusivamente en el servidor mediante bean `Clock` UTC (`created_at`, con respaldo en `@PrePersist`), independiente de los campos declarados por el paciente (`date`, `hour`, `clinicalDate`). `updated_at` permanecerá `null` en creación y solo se completará ante ediciones posteriores.
- El análisis temporal (`SessionAuditAnalyzer`, ver Plan de Auditoría Temporal) compara `created_at` normalizado a hora clínica fija (`America/Argentina/Buenos_Aires`, UTC-3) contra la **fecha calendario real** (`date + hour`) para evitar desfases de 24 h en turnos trasnoche, reservando `clinicalDate` para agrupar días distintos en la detección de ráfagas (`≥ 3` días distintos en ventanas de `10 min` con *interval merge*).
- **Supuesto de conectividad:** el diseño actual asume carga **online**; ante una eventual incorporación de modo offline con sincronización diferida, deberá separarse `client_recorded_at` de `server_received_at` para no generar falsas ráfagas al recuperar conectividad.

---

## Impacto en Código y Documentación

1. **Frontend:**
   - `monthly_ultrafiltration_summary.dart` y `four_weeks_ultrafiltration_summary.dart` (signo real negativo para UF y positivo para Retención; revisión de `weeklyUltrafiltration` y `formattedValue`).
   - `monthly_dialysis_pdf_service.dart` y `four_weeks_dialysis_pdf_service.dart` (coherencia de signos y adición futura de UF mensual automática).
   - `patient_profile_screen.dart` (corregir `2,4%` -> `2,3%`).
   - `patient_detail_for_doctor_screen.dart` (línea continua en `0` en `_DailyUltrafiltrationChart`, mapeo estricto `1.5 / 2.3 / 4.25` y rendimiento osmótico `Infusión(i) - Drenaje(i+1)` con ventana `≤24h` vía `GlucoseLoadCalculator` + `nextMonthCarryoverSessionsProvider`, e indicador futuro de carga diferida).
   - `glucose_load_calculator.dart` y `test/glucose_load_calculator_test.dart`.
   - `session_expansion_card.dart` (mapeo estricto `1.5 / 2.3 / 4,25` y formato `4,25%`).
   - `test/monthly_ultrafiltration_calculator_test.dart` y `test/concentration_formatter_test.dart`.
2. **Backend:**
   - `SessionServiceImpl.java`, `PatientServiceImpl.java` y `DataMigrationRunner.java` (`1.5f, 2.3f, 4.25f`).
   - `Session.java`, `SessionDto.java` y migración DB: agregar `created_at` inmutable generado en servidor.
   - Futuro (Paso 5): grupos de concentraciones diferenciados por empresa (**Nefra** `2,3%` y **Baxter** `2,5%`, roja siempre `4,25%`) en `Patient` y `SessionServiceImpl`.
3. **Tesis:**
   - Actualizar Cap. 4, §6.6 y §7.3 reflejando la validación con el Hospital Penna (ver texto sugerido en [Validación Clínica Hospital Penna](../../evaluacion/Validacion%20clinica%20Hospital%20Penna%202026-12-02.md)).

---

## Referencias

- [Validación Clínica Hospital Penna (2026-12-02)](../../evaluacion/Validacion%20clinica%20Hospital%20Penna%202026-12-02.md)
- Plan de Implementación: Auditoría Temporal y Carga en Ráfaga
- ADR 0003 - Convención de balance UF (antecedente)
- ADR 0005 - Convención Semántica previa (superada parcialmente)
- Backlog funcional · Backlog tecnico
