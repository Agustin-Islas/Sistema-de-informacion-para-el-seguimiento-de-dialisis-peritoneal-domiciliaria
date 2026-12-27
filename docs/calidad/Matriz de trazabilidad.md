# Matriz de trazabilidad

> Mapeo entre los casos de prueba de la evaluación (Capítulo 6 de la tesis)
> y los tests automatizados del backend. Cada test incluye en su JavaDoc
> el ID del caso (F-xx, S-xx) como referencia cruzada.

## Evaluación funcional → Tests automatizados

| ID Tesis | Caso de prueba | Test automatizado | Tipo | Paquete |
|----------|---------------|-------------------|------|---------|
| F-01 | Registro de paciente con datos válidos | `AuthControllerTest#registroPacienteExitoso_retorna200` | Integración | `auth` |
| F-01b | Registro de paciente duplicado | `AuthControllerTest#registroPacienteDuplicado_retorna409` | Integración | `auth` |
| F-01 | Lógica de registro: email normalizado, entidades creadas | `AuthServiceTest#registroExitoso_creaEntidades` | Unitario | `auth` |
| F-01 | Registro con authId duplicado | `AuthServiceTest#authIdDuplicado_lanzaConflict` | Unitario | `auth` |
| F-01 | Email existente → relink de authId | `AuthServiceTest#emailExistente_revinculaAuthId` | Unitario | `auth` |
| F-02 | Registro de doctor con datos válidos | `AuthControllerTest#registroDoctorExitoso_retorna200` | Integración | `auth` |
| F-02b | Registro de doctor duplicado | `AuthControllerTest#registroDoctorDuplicado_retorna409` | Integración | `auth` |
| F-02 | Lógica de registro doctor: entidades creadas | `AuthServiceTest#registroExitoso_creaEntidades` (Doctor) | Unitario | `auth` |
| F-09 | Crear sesión con concentración fija | `SessionServiceTest#concentracionesFijas_aceptadas` (1.5, 2.3, 4.25) | Unitario | `session` |
| F-10 | Crear sesión con concentración personalizada | `SessionServiceTest#concentracionPersonalizada_aceptada` | Unitario | `session` |
| F-11 | Rechazar concentración no permitida | `SessionServiceTest#concentracionNoPermitida_rechazada` | Unitario | `session` |
| F-14 | Cálculo automático de parcial | `SessionServiceTest#partialSeCalculaCorrectamente` | Unitario | `session` |
| F-14 | Partial positivo, negativo y cero | `SessionServiceTest#partialPositivo`, `#partialCero` | Unitario | `session` |
| F-15 | Sesión post-medianoche → día anterior | `SessionServiceTest#sesionPostMedianoche_diaAnterior` | Unitario | `session` |
| F-15 | Sesión 01:59 → día anterior | `SessionServiceTest#sesionAntesDelCorte_diaAnterior` | Unitario | `session` |
| F-15 | Sesión 02:00 → mismo día | `SessionServiceTest#sesionEnElCorte_mismoDia` | Unitario | `session` |
| F-16 | Sesión diurna: clinicalDate = date | `SessionServiceTest#sesionDiurna_mismoDia` | Unitario | `session` |
| F-17/F-18 | Ver/navegar sesiones por día | `SessionServiceTest#consultaPorDia_retornaLista` | Unitario | `session` |
| F-20 | Filtrar historial por rango | `SessionServiceTest#consultaPorRango_retornaLista` | Unitario | `session` |
| F-21 | Resumen de UF mensual | `SessionServiceTest#resumenMensual_calculaTotales` | Unitario | `session` |
| F-28 | Ver lista de pacientes asociados | `DoctorPatientLinkTest#listarPacientes_retornaLista` | Integración | `doctor` |
| F-29 | Vincular paciente mediante invitación consentida | `InvitationControllerTest#testCreateInvitation` / `InvitationServiceImplTest` (y bloqueo directo en `DoctorPatientLinkTest#agregarPacienteDirecto_rechazado`) | Integración / Unitario | `invitation` / `doctor` |
| F-31 | Desasociar paciente | `DoctorPatientLinkTest#desasociarPaciente_retorna204` | Integración | `doctor` |

## Evaluación de seguridad → Tests automatizados

| ID Tesis | Caso de prueba | Test automatizado | Tipo | Paquete |
|----------|---------------|-------------------|------|---------|
| S-01 | Paciente A ve sesiones de Paciente B → rechazado | `PatientOwnershipTest#pacienteAccedeSesionDeOtro_rechazado` | Unitario | `authorization` |
| S-05 | Paciente accede a su propio perfil → permitido | `PatientOwnershipTest#pacienteAccedeSuPerfil_permitido` | Unitario | `authorization` |
| S-06 | Paciente A accede a perfil de Paciente B → rechazado | `PatientOwnershipTest#pacienteAccedePerfilDeOtro_rechazado` | Unitario | `authorization` |
| S-07 | Doctor accede a paciente asociado → permitido | `DoctorAccessTest#doctorAccedePacienteAsociado_permitido` | Unitario | `authorization` |
| S-08 | Doctor accede a paciente NO asociado → rechazado | `DoctorAccessTest#doctorAccedePacienteNoAsociado_rechazado` | Unitario | `authorization` |
| S-07b | Doctor accede a sesión de paciente asociado | `DoctorAccessTest#doctorAccedeSesionDePacienteAsociado_permitido` | Unitario | `authorization` |
| S-08b | Doctor accede a sesión de paciente NO asociado | `DoctorAccessTest#doctorAccedeSesionDePacienteNoAsociado_rechazado` | Unitario | `authorization` |
| S-11 | Doctor accede a recurso de otro doctor → rechazado | `DoctorAccessTest#doctorAccedeRecursoDeOtro_rechazado` | Unitario | `authorization` |
| S-12 | Paciente accede a endpoint de doctor → rechazado | `CrossRoleAccessTest#pacienteNoAccedeDoctor` | Unitario | `authorization` |
| S-12 | Paciente accede a GET /api/sessions (ADMIN only) → 403 | `EndpointProtectionTest#pacienteAccedeEndpointAdmin_retorna403` | Integración | `security` |
| S-13 | Doctor sin asociación no accede a paciente | `CrossRoleAccessTest#doctorSinAsociacionNoAccedePaciente` | Unitario | `authorization` |
| S-14 | Sin auth → canAccessPatient/Doctor/Session = false | `CrossRoleAccessTest#sinAuth_canAccess*_false` | Unitario | `authorization` |
| S-14/S-21 | Sin auth → endpoints protegidos retornan 401 | `EndpointProtectionTest#*SinAuth_retorna401` (5 tests) | Integración | `security` |
| S-15 | Sin auth → /ping retorna 200 | `EndpointProtectionTest#pingSinAuth_retorna200` | Integración | `security` |

## Casos cubiertos solo por evaluación manual

Los siguientes casos de la evaluación funcional y de seguridad requieren un entorno completo
(frontend + backend + base de datos) y se ejecutan manualmente:

| ID Tesis | Caso de prueba | Tipo de evaluación |
|----------|---------------|--------------------|
| F-03 | Login paciente redirige a home paciente | Manual - Funcional |
| F-04 | Login doctor redirige a home doctor | Manual - Funcional |
| F-05 | Login con password incorrecta → error | Manual - Funcional |
| F-06 | Login con email inexistente → error | Manual - Funcional |
| F-07 | Renovación automática de token expirado | Manual - Funcional |
| F-08 | Logout cierra sesión | Manual - Funcional |
| F-12 | Editar sesión existente | Manual - Funcional |
| F-13 | Eliminar sesión | Manual - Funcional |
| F-22/F-23 | Generar PDF de este mes / rango personalizado | Manual - Funcional (`CustomRangeUltrafiltrationCalculatorTest`) |
| F-24 | Compartir PDF | Manual - Funcional |
| F-25/F-26 | Ver/editar perfil del paciente | Manual - Funcional |
| F-27 | Agregar concentración personalizada | Manual - Funcional |
| F-30 | Buscar paciente por nombre/DNI/email | Manual - Funcional |
| F-32 | Ver detalle mensual de paciente | Manual - Funcional |
| F-33 | Generar PDF de paciente asociado | Manual - Funcional |
| F-34/F-35 | SessionGate redirige según rol | Manual - Funcional |
| F-36/F-37 | Paciente/Doctor no accede a rutas del otro | Manual - Funcional |
| S-09 | Doctor intenta crear sesión → rechazado | Manual - Seguridad |
| S-16/S-17 | Token expirado → refresh / sesión cerrada | Manual - Seguridad |
| S-18 | Refresh token revocado | Manual - Seguridad |
| S-19 | Token con claim manipulado | Manual - Seguridad |
| S-20 | Requests concurrentes con token expirado | Manual - Seguridad |
| S-23 | Inyección SQL en parámetros | Manual - Seguridad |
| S-24 | XSS en campo observations | Manual - Seguridad |
| S-25 | logout/all con autenticación | Manual - Seguridad |
| S-26/S-27/S-28 | Errores sin exposición de información | Manual - Seguridad |

## Resumen de cobertura

| Dimensión | Total de casos | Automatizados | Manuales |
|-----------|:--------------:|:-------------:|:--------:|
| Funcional (F-xx) | 37 | 21 | 16 |
| Seguridad (S-xx) | 28 | 14 | 14 |
| **Total** | **65** | **35** | **30** |

> **Nota**: Los casos manuales requieren la ejecución del frontend Flutter
> contra el backend en un entorno de staging. Ver procedimiento en
> [Evaluacion funcional](../evaluacion/Evaluacion%20funcional.md#como-ejecutar).

## Tests automatizados de Frontend y validación clínica adicional

Además de los tests Java anteriores y los casos manuales, el frontend Flutter cuenta con suites unitarias y de widget para las reglas de dominio clínico y rango personalizado:

- `frontend/test/monthly_ultrafiltration_calculator_test.dart` (promedios semanales/mensuales con signo real `Infusión - Drenaje` y corte `02:00 AM`).
- `frontend/test/custom_range_ultrafiltration_calculator_test.dart` (partición semanal hacia atrás hasta 90 días y `UF del período` para `F-23`).
- `frontend/test/glucose_load_calculator_test.dart` (emparejamiento fisiológico `Infusión(i) - Drenaje(i+1)` y cruce de mes).
- `frontend/test/concentration_formatter_test.dart` (formateo estricto `1,5% / 2,3% / 4,25%`).
- `frontend/test/report_date_range_sheet_test.dart` (atajos, selector dual `Desde`/`Hasta`, tope de 90 días y selección independiente).
- En backend: `SessionControllerTest` cubre además el límite volumétrico de `5000 ml`.

## Ver también

- [Plan de pruebas](Plan%20de%20pruebas.md)
- [Evaluacion funcional](../evaluacion/Evaluacion%20funcional.md)
- [Evaluacion de seguridad](../evaluacion/Evaluacion%20de%20seguridad.md)
