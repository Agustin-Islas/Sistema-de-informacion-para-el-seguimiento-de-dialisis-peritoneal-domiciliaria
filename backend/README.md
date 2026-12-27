# RenApp - Backend Service

Servicio backend de **RenApp**, desarrollado como API REST stateless para centralizar la lógica clínica, la persistencia y el control de acceso por roles y propiedad de datos (*ownership*).

## Tecnologías principales

- **Lenguaje:** Java 21
- **Framework:** Spring Boot 3.4.3 (Spring Web MVC, Spring Data JPA, Spring Security, OAuth2 Resource Server)
- **Autenticación:** Verificación de JWT ES256 emitidos por Supabase Auth mediante la clave pública en `src/main/resources/supabase-jwk.json`
- **Base de datos:** PostgreSQL + Hibernate
- **Herramientas:** Lombok, Maven Wrapper (`mvnw` / `mvnw.cmd`)

## Arquitectura por capas

- **Controllers (`controller/`):** exposición de endpoints REST y validación de entrada.
- **Services (`service/`):** reglas de negocio clínicas (cálculo de balance parcial, corte de jornada a las `02:00 AM`, concentraciones válidas, invitaciones consentidas).
- **Repositories (`repository/`):** persistencia con Spring Data JPA.
- **Security (`security/`):** filtros JWT/OAuth2, configuración CORS, `@PreAuthorize` y `AuthzService` para control estricto de propiedad y vínculo médico-paciente.
- **DTOs & Mappers (`dto/`, `mapper/`):** transferencia desacoplada sin exponer entidades internas.

## Configuración y ejecución local

### Prerrequisitos
- JDK 21 instalado.
- Servidor PostgreSQL en ejecución con una base de datos creada (por ejemplo `dialysis_db`).

### Variables de entorno
Copiar `.env.example` como `.env` dentro de `backend/` (o exportar las variables en el entorno):

- `DB_URL` (ej.: `jdbc:postgresql://localhost:5432/dialysis_db`)
- `DB_USER`
- `DB_PASSWORD`

### Ejecutar el servidor
```bash
cd backend

# En Windows:
.\mvnw.cmd spring-boot:run

# En Linux / macOS:
./mvnw spring-boot:run
```

El servidor inicia por defecto en el puerto `8081` (`GET /ping` disponible como healthcheck).

### Ejecutar pruebas automatizadas
```bash
cd backend

# Suite unitaria y de integración con mocks (83 tests, sin base de datos requerida):
./mvnw test -Dtest=!BackendDialysisRecordApplicationTests

# Suite completa (incluye BackendDialysisRecordApplicationTests, requiere .env con PostgreSQL):
./mvnw test
```

## Documentación relacionada

- [Backend API y dominio](../docs/arquitectura/Backend%20API%20y%20dominio.md)
- [Plan de pruebas](../docs/calidad/Plan%20de%20pruebas.md)
- [Matriz de trazabilidad](../docs/calidad/Matriz%20de%20trazabilidad.md)
