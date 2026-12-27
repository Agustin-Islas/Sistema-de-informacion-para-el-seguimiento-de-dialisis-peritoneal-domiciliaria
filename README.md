# Sistema de información para el seguimiento de diálisis peritoneal domiciliaria (RenApp)

Repositorio de código fuente y documentación técnica correspondiente a la tesis de grado de **Licenciatura en Ciencias de la Computación** (Departamento de Ciencias e Ingeniería de la Computación, Universidad Nacional del Sur).

- **Autor:** Agustín Islas
- **Directora:** Dra. Ana Gabriela Maguitman
- **Año:** 2026

## Descripción general

**RenApp** es un sistema de información multiplataforma orientado al seguimiento ambulatorio de la **Diálisis Peritoneal Continua Ambulatoria (DPCA)**. Provee:

- **Módulo para pacientes:** registro ágil de intercambios diarios (infusión, drenaje, concentración de dextrosa y observaciones), asignación automática de jornada clínica (corte a las `02:00 AM`), historial diario/mensual y exportación de reportes clínicos en PDF (mensuales y por rango personalizado).
- **Módulo para nefrólogos:** gestión de pacientes vinculados mediante invitaciones consentidas, panel analítico longitudinal (evolución de balance diario, ultrafiltración/retención semanal y mensual, distribución de carga de glucosa y línea de tiempo de observaciones) y exportación de reportes PDF.

## Estructura del repositorio

```text
.
├── backend/              # API REST en Java 21 + Spring Boot 3.4.3 + PostgreSQL
├── frontend/             # Aplicación multiplataforma en Flutter / Dart
└── docs/
    ├── arquitectura/     # Diseño de backend, frontend y ADRs principales
    ├── calidad/          # Plan de pruebas y matriz de trazabilidad
    └── evaluacion/       # Evaluaciones funcional, seguridad, usabilidad, comparativa y validación clínica
```

## Requisitos previos

- **Backend:** JDK 21, PostgreSQL en ejecución y base de datos creada (por defecto `dialysis_db`).
- **Frontend:** Flutter SDK (canal estable, Dart `^3.10.7`).

## Puesta en marcha rápida

### 1. Backend
```bash
cd backend
cp .env.example .env   # Completar DB_URL, DB_USER y DB_PASSWORD
./mvnw spring-boot:run # En Windows: .\mvnw.cmd spring-boot:run
```
El servidor inicia por defecto en `http://localhost:8081`. Más detalles en [backend/README.md](backend/README.md).

### 2. Frontend
```bash
cd frontend
flutter pub get
flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8081
```
Más detalles de compilación y parámetros en [frontend/README.md](frontend/README.md).

## Ejecución de pruebas automatizadas

- **Backend (JUnit 5 + Mockito + Spring Security Test):**
  ```bash
  cd backend
  # Suite unitaria y de integración con mocks (sin base de datos requerida):
  ./mvnw test -Dtest=!BackendDialysisRecordApplicationTests
  # Suite completa incluyendo carga de contexto contra PostgreSQL (requiere .env):
  ./mvnw test
  ```
- **Frontend (Flutter Test):**
  ```bash
  cd frontend
  flutter test
  ```

## Documentación técnica y de evaluación

- **Arquitectura y decisiones:** [Backend API y dominio](docs/arquitectura/Backend%20API%20y%20dominio.md) · [Frontend Flutter](docs/arquitectura/Frontend%20Flutter.md)
- **Calidad y trazabilidad:** [Plan de pruebas](docs/calidad/Plan%20de%20pruebas.md) · [Matriz de trazabilidad](docs/calidad/Matriz%20de%20trazabilidad.md)
- **Evaluaciones (Cap. 6 de la tesis):**
  - [Evaluación funcional](docs/evaluacion/Evaluacion%20funcional.md)
  - [Evaluación de seguridad](docs/evaluacion/Evaluacion%20de%20seguridad.md)
  - [Evaluación de usabilidad](docs/evaluacion/Evaluacion%20de%20usabilidad.md)
  - [Evaluación comparativa](docs/evaluacion/Evaluacion%20comparativa.md)
  - [Resultados y discusión](docs/evaluacion/Resultados%20y%20discusion.md)
  - [Validación clínica — Hospital Penna (2026-12-02)](docs/evaluacion/Validacion%20clinica%20Hospital%20Penna%202026-12-02.md)
