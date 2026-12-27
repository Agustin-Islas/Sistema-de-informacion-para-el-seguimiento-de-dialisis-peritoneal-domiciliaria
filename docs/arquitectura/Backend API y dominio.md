# Backend API y dominio

## Ubicacion

`../../backend/`

## Stack

- Java 21.
- Spring Boot 3.4.3.
- Spring Security (OAuth2 Resource Server con validación JWT ES256 mediante `supabase-jwk.json`).
- Spring Data JPA.
- PostgreSQL.
- Lombok.

## Entidades

### Núcleo de Identidad y Actores

#### UserAccount
- `id`: UUID;
- `email`: normalizado;
- `authId`: UUID criptográfico emitido por Supabase Auth (IDaaS);
- `role`: `ROLE_PATIENT`, `ROLE_DOCTOR`, `ROLE_ADMIN`;
- `enabled`: boolean;
- `doctor` o `patient` asociado (restricción de exclusividad estricta XOR).

#### Patient
- datos personales (nombre, apellido, DNI, fecha de nacimiento, dirección, teléfono);
- `clinicId`: aislamiento multi-tenant;
- `sessions`: historial de cambios de diálisis asociados;
- `customConcentrations`: concentraciones personalizadas de dextrosa (`patient_custom_concentration`);
- `active`: soft delete.

#### Doctor
- datos personales (nombre, apellido);
- `clinicId`: aislamiento institucional;
- `active`: soft delete.

### Núcleo Clínico Operativo

#### Session (Cambio de Diálisis)
- `date` y `hour`: fecha y hora del procedimiento;
- `clinicalDate`: fecha de la jornada clínica atribuida (corte a las 02:00 hs para inversión de paradigma, abarcando el cambio nocturno/madrugada como cierre del día clínico en correspondencia con el modelo mental del paciente);
- `bag`: número de cambio del día;
- `concentration`: concentración de dextrosa (1.5%, 2.3%, 4.25% o personalizada);
- `infusion`: volumen infundido en ml (rango válido: 0 a 5.000 ml);
- `drainage`: volumen drenado en ml (rango válido: 0 a 5.000 ml);
- `partial`: balance parcial neto (`infusion - drainage`);
- `observations`: notas clínicas cualitativas;
- `severityLevel`: inferencia automática de severidad (1: Crítico/Infección, 2: Mecánico/Advertencia, 3: Informativo);
- `patient`: paciente asociado;
- `active`: soft delete.

### Núcleo de Vinculación, Seguridad y Multitenancy

#### Clinic
- `id`: UUID;
- `name`: nombre institucional;
- `active`: boolean;
- `createdAt`: fecha de alta. Base del modelo multi-tenant (*Default Tenant*, ADR 0007).

#### DoctorPatientAccess
- `id`: UUID;
- `doctor`: profesional autorizado;
- `patient`: paciente asignado;
- `grantedAt`: marca temporal de concesión del acceso clínico.

#### PatientInvitation
- `id`: UUID;
- `doctor`: médico emisor;
- `patientDni` / `patientEmail`: datos del destinatario;
- `patient`: paciente vinculado;
- `status`: `PENDING`, `ACCEPTED`, `REJECTED`, `EXPIRED`;
- `createdAt` y `expiresAt`: período de vigencia (7 días para consentimiento informado).

#### LinkAudit
- `id`: UUID;
- `invitation`: invitación vinculada;
- `action`: `INVITATION_CREATED`, `INVITATION_ACCEPTED`, `INVITATION_REVOKED`, `INVITATION_EXPIRED`;
- `actorId`: usuario ejecutor;
- `timestamp`: marca temporal inmutable de auditoría.

## Endpoints mas usados

Auth:

- `POST /auth/login`
- `POST /auth/refresh`
- `POST /auth/register/patient`
- `POST /auth/register/doctor`
- `GET /ping` (healthcheck para despertar servidor)

Paciente:

- `GET /api/patients/me`
- `GET /api/patients/{patientId}/sessions`
- `GET /api/patients/{patientId}/sessions/day/{day}`
- `GET /api/patients/{patientId}/sessions/summary/month`

Doctor:

- `GET /api/doctors/me`
- `GET /api/doctors/me/patients`
- `DELETE /api/doctors/me/patients/{patientId}`
*(Nota: la asociación de pacientes se realiza exclusivamente mediante invitaciones consentidas `POST /api/invitations` y aceptación en `POST /api/invitations/{invitationId}/accept`; se eliminó el endpoint directo `POST /api/doctors/me/patients/{patientId}`.)*

## Reglas actuales

- Los emails se normalizan con `trim().toLowerCase()`.
- El rol vive en claim JWT `role`.
- `AuthzService` valida ownership.
- Las concentraciones permitidas son fijas + personalizadas.
- `partial` se recalcula en JPA.

## Riesgos pendientes / trabajo futuro

- `ddl-auto=update` (migrar a esquema versionado con Flyway/Liquibase en despliegue productivo).
- Paginación server-side para listados extensos.
- Endpoint agregado específico para dashboard médico.

*(Nota: la gestión de secretos mediante variables de entorno, la autenticación delegada en Supabase Auth y el consentimiento médico-paciente mediante `PatientInvitation` y `LinkAudit` ya se encuentran implementados en esta versión).*
