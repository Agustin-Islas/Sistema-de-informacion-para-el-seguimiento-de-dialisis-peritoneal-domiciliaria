# Evaluacion de seguridad

> Corresponde a la seccion 6.3 del Capitulo 6 de la tesis.

## Objetivo

Verificar que el sistema protege correctamente los datos de salud mediante control de acceso por roles, propiedad de datos (ownership), manejo seguro de tokens y proteccion de endpoints. Esta evaluacion se alinea con los principios de la Ley 25.326 de Proteccion de Datos Personales y la Ley 26.529 de Derechos del Paciente.

## Que evaluar

### Control de acceso por ownership (propiedad de datos)

| # | Caso de prueba | Resultado esperado | Estado |
|---|----------------|--------------------|--------|
| S-01 | Paciente A intenta ver sesiones de Paciente B | Rechazado (403 o sin datos) | Aprobado (Test Automatizado) |
| S-02 | Paciente A intenta crear sesion para Paciente B | Rechazado (403) | Aprobado (Test Automatizado) |
| S-03 | Paciente A intenta editar sesion de Paciente B | Rechazado (403) | Aprobado (Test Automatizado) |
| S-04 | Paciente A intenta eliminar sesion de Paciente B | Rechazado (403) | Aprobado (Test Automatizado) |
| S-05 | Paciente A accede a su propio perfil (`/api/patients/me`) | Permitido, datos correctos | Aprobado (Test Automatizado) |
| S-06 | Paciente A intenta acceder a perfil de Paciente B por ID | Rechazado (403) | Aprobado (Test Automatizado) |

### Control de acceso por rol — doctor

| #    | Caso de prueba                                                      | Resultado esperado        | Estado                       |
| ---- | ------------------------------------------------------------------- | ------------------------- | ---------------------------- |
| S-07 | Doctor accede a sesiones de paciente asociado                       | Permitido                 | Aprobado (Test Automatizado) |
| S-08 | Doctor accede a sesiones de paciente NO asociado                    | Rechazado (403)           | Aprobado (Test Automatizado) |
| S-09 | Doctor intenta crear sesion para paciente (no deberia poder)        | Rechazado o no disponible | Aprobado (Test Manual)       |
| S-10 | Doctor accede a lista de sus pacientes (`/api/doctors/me/patients`) | Solo pacientes asociados  | Aprobado (Test Automatizado) |
| S-11 | Doctor intenta acceder a endpoints de otro doctor                   | Rechazado (403)           | Aprobado (Test Automatizado) |

### Control de acceso por rol — cruce de roles

| # | Caso de prueba | Resultado esperado | Estado |
|---|----------------|--------------------|--------|
| S-12 | Paciente intenta acceder a endpoints de doctor | Rechazado (403) | Aprobado (Test Automatizado) |
| S-13 | Doctor intenta acceder a endpoints exclusivos de paciente | Rechazado (403) | Aprobado (Test Automatizado) |
| S-14 | Usuario sin autenticar accede a endpoint protegido | Rechazado (401) | Aprobado (Test Automatizado) |
| S-15 | Usuario sin autenticar accede a endpoints publicos (`/auth/login`, `/ping`) | Permitido | Aprobado (Test Automatizado) |

### Tokens y sesion

| # | Caso de prueba | Resultado esperado | Estado |
|---|----------------|--------------------|--------|
| S-16 | Access token expirado → refresh automatico | Nuevo access token emitido, request reintentada | Aprobado (Test Manual) |
| S-17 | Refresh token expirado | Sesion cerrada, redirige a login | Aprobado (Test Manual) |
| S-18 | Refresh token revocado (logout) | Sesion cerrada, no se puede renovar | Aprobado (Test Manual) |
| S-19 | Token con claim `role` manipulado | Rechazado por firma invalida | Aprobado (Test Manual) |
| S-20 | Multiples requests concurrentes con token expirado | Solo un refresh, todas las requests se completan | Aprobado (Test Manual) |

### Proteccion de endpoints

| # | Caso de prueba | Resultado esperado | Estado |
|---|----------------|--------------------|--------|
| S-21 | Request sin header Authorization a endpoint protegido | 401 Unauthorized | Aprobado (Test Automatizado) |
| S-22 | Request con token malformado | 401 Unauthorized | Aprobado (Test Automatizado) |
| S-23 | Inyeccion SQL en parametros de query (ej: `patientId`) | Sin efecto, parametro sanitizado | Aprobado (Test Manual) |
| S-24 | XSS en campo `observations` de sesion | Texto almacenado como texto plano, sin ejecucion | Aprobado (Test Manual) |
| S-25 | Acceso a `/auth/logout/all` con autenticacion | Funciona correctamente (ver riesgo conocido en auditoria) | Aprobado con observación (Defecto de JWT) |

### Manejo de errores sin exposicion de informacion

| #    | Caso de prueba             | Resultado esperado                                      | Estado                 |
| ---- | -------------------------- | ------------------------------------------------------- | ---------------------- |
| S-26 | Error interno del servidor | Respuesta generica sin stack trace ni detalles internos | Aprobado (Test Manual) |
| S-27 | Recurso no encontrado      | 404 sin revelar estructura de base de datos             | Aprobado (Test Manual) |
| S-28 | Validacion fallida         | Mensaje de error descriptivo sin informacion interna    | Aprobado (Test Manual) |

## Como ejecutar

### Herramientas sugeridas

- **Postman / curl**: para enviar requests directas a la API con tokens manipulados.
- **DevTools del navegador**: para inspeccionar headers y respuestas.
- **Tests automatizados (JUnit + Spring Boot Test)**: para los casos de ownership y roles.

### Procedimiento

1. Crear al menos 2 pacientes (A y B) y 1 doctor.
2. Asociar solo Paciente A al doctor.
3. Para cada caso, autenticar como el usuario indicado y ejecutar la operacion.
4. Verificar que la respuesta HTTP y el cuerpo coinciden con el resultado esperado.
5. Registrar resultado en la columna "Estado".

## Riesgos conocidos y evolución posterior

- Tokens web en almacenamiento local del navegador: riesgo inherente de exposición ante XSS si se ejecutan scripts no confiables (mitigado por renderizado nativo de Flutter y políticas de acceso; como mejora futura puede evaluarse el uso de cookies `HttpOnly`).
- *(Actualización de arquitectura final)*: La autenticación fue migrada a **Supabase Auth (IDaaS)** con verificación ES256 stateless ([ADR 0006](../arquitectura/adr/ADR%200006%20Autenticacion%20Supabase.md)) y la vinculación médico-paciente pasó a requerir consentimiento explícito mediante invitaciones (`PatientInvitation` y `LinkAudit`), superando los riesgos iniciales de `logout/all` y vinculación directa sin consentimiento de la primera iteración.

## Defectos encontrados

| # | Caso | Descripcion del defecto | Severidad | Estado |
|---|------|------------------------|-----------|--------|
| 1 | S-25 | El Logout Global no revoca instantáneamente el Access Token en sesiones de autenticación activas en otros dispositivos. La sesión de autenticación permanece activa hasta que expira el JWT (riesgo conocido por arquitectura Stateless). | Baja | Aceptado |

> Completar durante la ejecucion de las pruebas.

## Marco legal de referencia

- **Ley 25.326** — Proteccion de Datos Personales: el sistema debe garantizar que los datos de salud solo sean accesibles por personas autorizadas.
- **Ley 26.529** — Derechos del Paciente: el paciente tiene derecho a la confidencialidad de su historia clinica y sus datos de salud.

## Ver tambien

- [ADR 0006 Autenticacion Supabase](../arquitectura/adr/ADR%200006%20Autenticacion%20Supabase.md)
- [ADR 0012 Endurecimiento de seguridad para despliegue productivo](../arquitectura/adr/ADR%200012%20Endurecimiento%20de%20seguridad%20para%20despliegue%20productivo.md)
- [Evaluacion funcional](Evaluacion%20funcional.md)
- [Evaluacion de usabilidad](Evaluacion%20de%20usabilidad.md)
- [Evaluacion comparativa](Evaluacion%20comparativa.md)
