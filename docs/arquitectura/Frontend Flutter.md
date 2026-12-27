# Frontend Flutter

## Ubicacion

`../../frontend/`

## Stack Actualizado

- Flutter & Dart (Material 3).
- Riverpod (Gestión de estado).
- GoRouter (Navegación declarativa).
- Dio (Networking) & Flutter Secure Storage.
- Google Fonts (Inter) & Phosphor Icons.
- UI Helpers: Skeletonizer, Flutter Animate, Responsive Framework.
- Gráficos: Syncfusion Flutter Charts.
- Otros: universal_html, intl, pdf, share_plus.

> **Nota de Diseño:** Todo el desarrollo del frontend se rige por los Principios de Diseño UI-UX, priorizando la claridad y confiabilidad médica.

## Features

### Auth

- Login.
- Registro paciente.
- Registro doctor.
- SessionGate por rol.

### Patients

- Home paciente.
- Hoy.
- Historial.
- Perfil editable.
- API/controller de pacientes.

### Doctors

- Home doctor (`doctor_home_screen.dart`).
- Lista de pacientes asociados (`doctor_patients_screen.dart`).
- Selector de pacientes existentes (`allPatientsProvider`, `addPatient`).
- Panel mensual de detalle del paciente (`patient_detail_for_doctor_screen.dart`):
  - Navegación temporal mes a mes y selector modal de mes/año (`_MonthYearPickerDialog`).
  - Tarjeta de resumen mensual (`_PatientMonthPanel`): `Cambios diarios` y **`UF mensual`** (o `Retención mensual`, incorporada a pedido de los nefrólogos del Hospital Penna) al mismo nivel visual superior, junto con la matriz de ultrafiltración de 4 semanas (`_DoctorWeeklyUfTile`).
  - Visualización analítica interactiva (`Syncfusion Flutter Charts` con `SegmentedButton`):
    - **Evolución de Balance Diario** (`_DailyUltrafiltrationChart`): gráfico mixto con columnas de balance diario (verde ultrafiltración / rojo retención), línea discontinua de media mensual, trackball interactivo con tooltip dual, y comportamiento *drill-down* interactivo (al tocar una barra, el scroll salta al acordeón del día y lo expande).
    - **Carga de Glucosa** (`_GlucoseDistributionChart`): gráfico de dona con total de bolsas infundidas, desglose por concentración (1.5% amarillo, 2.3% verde, 4.25% rojo), y tarjetas inferiores con conteo y balance parcial promedio por concentración (`Rendimiento: ±X ml/bolsa`) para monitorizar la respuesta osmótica de la membrana peritoneal.
  - Historial mensual estructurado por día con tarjetas expandibles de cambios individuales.
  - Panel lateral de línea de tiempo de observaciones clínicas (`ObservationsTimelinePanel`).
  - Exportación de reportes clínicos estandarizados en PDF («Reporte de este mes» y «Reporte por Rango Personalizado» mediante `ReportDateRangeSheet`).
- Gestión de estado reactiva con Riverpod (`doctorPatientsProvider`, `monthSessionsProvider.autoDispose.family`).
- Ver documentación detallada en Panel médico y visualización clínica.

### Sessions

- DTOs de sesion (`SessionDto`).
- Formulario bottom sheet modal.
- Resumen diario y mensual.
- Cálculo de ultrafiltración acumulada (`MonthlyUltrafiltrationCalculator`, `CustomRangeUltrafiltrationCalculator`) y rendimiento osmótico (`GlucoseLoadCalculator`).

### Reports

- PDF del mes calendario (`MonthlyDialysisPdfService`, «Reporte de este mes» con `UF mensual` destacada).
- PDF por rango personalizado (`CustomRangeDialysisPdfService` + `ReportDateRangeSheet`, con atajos y calendario inline, «UF del período» y hasta 4 semanas por fila).

## Flujo de red

`DioClient` agrega bearer token a requests protegidos. Si recibe `401` en endpoint no-auth, intenta refresh con `/auth/refresh`.

## Riesgos pendientes

- Tokens web en localStorage.
- Falta de tests de widgets.
- No hay offline mode (planeado: ver ADR 0005 Modo offline con Drift y sincronizacion).

## Proximas tareas recomendadas

- Configuración de alertas clínicas personalizadas por médico (umbrales de UF).
- Agregar notificaciones locales y push.
- Agregar tests de widgets en `patient_detail_for_doctor_screen.dart`.
- Mejorar errores por campo en formularios de registro.
- Implementar modo offline con Drift (ver Plan de implementacion modo offline).
