# Plan de pruebas

> Documento de referencia para la sección 6.1 del Capítulo 6 de la tesis.
> Estructura basada en IEEE 829 (simplificada).

## Objetivo

Verificar que el prototipo funcional de RenApp cumple con los requisitos funcionales, de seguridad y de usabilidad definidos durante el desarrollo. Los tests deben:

1. Validar que los casos de uso principales operan correctamente.
2. Demostrar que el sistema protege los datos de salud según el modelo de ownership y roles.
3. Proveer evidencia reproducible para las evaluaciones del Capítulo 6 de la tesis.

## Alcance

### Incluido

- **Backend**: endpoints REST (auth, pacientes, sesiones, doctores), lógica de negocio (cálculos de parcial, jornada clínica, concentraciones), y autorización (ownership, roles, cruce de roles).
- **Frontend**: evaluación manual de usabilidad (heurísticas de Nielsen) y evaluación comparativa (papel vs digital).

### Excluido

- Tests de carga/performance.
- Tests de UI automatizados (Flutter widget/golden tests).
- Tests de infraestructura (CI/CD, Docker).
- Modo offline (no implementado en esta versión).

## Estrategia de pruebas

### Pirámide de testing

```
                    ┌─────────────────────┐
                    │   E2E / Manual      │  ← Evaluación comparativa + usabilidad
                    │   (Tesis Cap. 6)    │     (papel vs digital, heurísticas Nielsen)
                    ├─────────────────────┤
                    │   Integración       │  ← API tests con MockMvc + Spring Security Test
                    │   (Backend API)     │     (Auth, Sesiones, Ownership, Roles)
                    ├─────────────────────┤
                    │   Unitarios         │  ← Service layer con mocks
                    │   (Lógica negocio)  │     (cálculo partial, normalización email,
                    └─────────────────────┘      validación concentraciones)
```

### Tipos de prueba

| Tipo | Nivel | Herramienta | Qué verifica |
|------|-------|-------------|--------------|
| Unitario | Service | JUnit 5 + Mockito | Lógica de negocio aislada |
| Integración | Controller | MockMvc + Spring Security Test | Endpoints HTTP, validación, auth |
| Manual funcional | Sistema | Navegador / App Flutter | Flujos completos de usuario |
| Heurístico | UI/UX | Evaluador humano | Usabilidad (Nielsen) |
| Comparativo | Sistema | Usuarios simulados | Papel vs digital |

## Entorno de pruebas

### Automatizados (Backend)

- **Java**: 21+
- **Spring Boot**: 3.4.3
- **JUnit**: 5 (via spring-boot-starter-test)
- **Mockito**: 5.x (via spring-boot-starter-test)
- **Spring Security Test**: para simulación de autenticación con `@WithMockUser`
- **Build tool**: Maven 3.9.11 (wrapper)
- **Ejecución**: `./mvnw test`

### Manuales (Frontend)

- Flutter app ejecutada contra backend en entorno de staging.
- Dispositivo: Android emulador + navegador web.

## Estructura de tests automatizados

```
src/test/java/com/agustin/backend_dialysis_record/
├── auth/                          ← Autenticación
│   ├── AuthControllerTest.java          # Endpoints de registro
│   └── AuthServiceTest.java            # Lógica de registro y normalización
│
├── session/                       ← Sesiones de diálisis
│   └── SessionServiceTest.java          # Cálculo partial, concentraciones,
│                                        # jornada clínica, consultas, resúmenes
│
├── authorization/                 ← Ownership y roles
│   ├── PatientOwnershipTest.java        # Paciente solo ve sus datos
│   ├── DoctorAccessTest.java            # Doctor solo ve pacientes asociados
│   └── CrossRoleAccessTest.java         # Cruce de roles + admin
│
├── doctor/                        ← Flujo del doctor
│   └── DoctorPatientLinkTest.java       # Asociar/desasociar pacientes
│
├── invitation/                    ← Invitaciones
│   ├── InvitationControllerTest.java    # Endpoint de invitación
│   └── InvitationServiceImplTest.java   # Lógica de invitación
│
└── security/                      ← Protección de endpoints
    └── EndpointProtectionTest.java      # Auth requerida, endpoints públicos
```

## Criterios de entrada

- Backend compilando sin errores (`./mvnw compile`).
- Base de datos no requerida (tests usan mocks).
- Todos los DTOs y entidades disponibles.

## Criterios de aceptación

- **Funcional**: ≥ 90% de los casos de prueba pasan.
- **Seguridad**: 100% de los casos de ownership y roles pasan.
- **No hay defectos bloqueantes**: ningún defecto de severidad "Catastrófico" sin resolver.

## Criterios de salida

- Todos los tests automatizados pasan (`./mvnw test` verde).
- Resultados documentados en las tablas de [Evaluacion funcional](../evaluacion/Evaluacion%20funcional.md) y [Evaluacion de seguridad](../evaluacion/Evaluacion%20de%20seguridad.md).
- Defectos encontrados registrados con severidad.

## Trazabilidad

Cada test automatizado referencia el ID del caso de prueba de la tesis (F-xx, S-xx) mediante JavaDoc. La tabla completa de trazabilidad está en [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md).

## Riesgos y mitigación

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Tests dependen de mocks que no reflejan el comportamiento real de la DB | Medio | Validación manual contra entorno de staging |
| Persistencia temporal de Access Token JWT tras logout remoto (arquitectura stateless) | Bajo | Documentado en la evaluación de seguridad; mitigado mediante expiración acotada en Supabase Auth |
| Convención clínica UF/balance (`infusion - drainage`) | Resuelto | Validado con especialistas del Hospital Penna y fijado en [ADR 0011](../arquitectura/adr/ADR%200011%20Convencion%20clinica%20validada%20UF%2C%20concentraciones%20y%20auditoria%20Hospital%20Penna.md) |

## Ver también

- [Matriz de trazabilidad](Matriz%20de%20trazabilidad.md)
- [Evaluacion funcional](../evaluacion/Evaluacion%20funcional.md)
- [Evaluacion de seguridad](../evaluacion/Evaluacion%20de%20seguridad.md)
- [Evaluacion de usabilidad](../evaluacion/Evaluacion%20de%20usabilidad.md)
- [Evaluacion comparativa](../evaluacion/Evaluacion%20comparativa.md)
