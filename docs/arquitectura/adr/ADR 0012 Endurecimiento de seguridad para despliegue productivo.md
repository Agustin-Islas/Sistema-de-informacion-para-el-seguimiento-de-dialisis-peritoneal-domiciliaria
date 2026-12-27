# ADR 0012 - Endurecimiento de Seguridad para Despliegue Productivo Clínico Masivo

## Estado

**Propuesta (Diferida para etapa post-tesis — 2026-12-08)**

> Complementa al [ADR 0006](ADR%200006%20Autenticacion%20Supabase.md) y documenta la hoja de ruta técnica necesaria para evolucionar el prototipo actual hacia un entorno de producción clínica masiva.

---

## Contexto

En el alcance actual de la tesis de grado, la seguridad operativa descansa sobre:
- Delegación de identidad en **Supabase Auth (IDaaS)** (`ADR 0006`).
- Verificación criptográfica de tokens JWT en Spring Security como `Resource Server` (`STATELESS`), autorización declarativa `@PreAuthorize` y control granular de propiedad (`AuthzService`).
- Políticas de **Row Level Security (RLS)** habilitadas en PostgreSQL/Supabase y credenciales de base de datos externalizadas mediante variables de entorno.

No obstante, una auditoría directa sobre el código y la configuración actual evidenció cinco aspectos de endurecimiento operativo pendientes antes de escalar a producción asistencial masiva:

1. **Orígenes CORS hardcodeados para múltiples entornos (`SecurityConfig.java`):** `corsConfigurationSource()` declara en código Java una lista fija compartida entre desarrollo y despliegue que incluye `http://localhost:*`, `http://127.0.0.1:*`, `http://10.0.2.2:8080` y comodines amplios de hosting (`https://*.codemagic.app`, `https://*.web.app`, `https://*.firebaseapp.com`).
2. **Validación JWT contra JWK estático embebido (`SecurityConfig.java` / `application.properties`):** El backend verifica firmas `ES256` leyendo `classpath:supabase-jwk.json` como recurso estático en lugar de resolver dinámicamente el endpoint JWKS del emisor (`issuer-uri`). Si Supabase rotara o agregara claves asimétricas en el proyecto, el backend requeriría redeploy para aceptar tokens nuevos.
3. **Almacenamiento de sesión en navegador Web en `localStorage` (`main.dart` / `token_storage.dart`):** Tanto `supabase_flutter` por defecto como el helper heredado `TokenStorage` almacenan tokens en `window.localStorage` cuando la app corre en navegador Web, frente a una estrategia más defensiva basada en *cookies* `HttpOnly; Secure; SameSite` mediadas por un *Backend-for-Frontend* (BFF) o proxy.
4. **Protección contra contraseñas filtradas (*Leaked Password Protection*):** Función nativa de Supabase Auth (*HaveIBeenPwned* con *k-anonymity*) que requiere **Plan Pro o superior** en Supabase; en el nivel gratuito (*Free Tier*) permanece deshabilitada por restricción de plan.
5. **Observabilidad de seguridad y registro forense (`pom.xml` / `GlobalExceptionHandler.java`):** El backend cuenta con `SLF4J` en `GlobalExceptionHandler` y oculta *stack traces* en respuestas HTTP (`server.error.include-stacktrace=never`), pero carece de `spring-boot-starter-actuator`, métricas operativas, logs estructurados de eventos de acceso denegado (`401`/`403` repetidos) y registro forense de lecturas clínicas autorizadas.

---

## Decisión

Se decide **congelar el prototipo actual para el cierre de la tesis** (considerando suficiente y validado el control preventivo de acceso y RLS para el alcance académico) y **posponer el paquete de endurecimiento productivo** bajo este ADR con las siguientes medidas para la fase de producción:

1. **CORS por perfil y variable de entorno:** Externalizar `ALLOWED_CORS_ORIGINS` en `application.properties` / variables de entorno, restringiendo producción estrictamente al dominio oficial del cliente Web y removiendo orígenes locales y *wildcards* genéricos.
2. **Validación JWT dinámica con JWKS + caché:** Habilitar `spring.security.oauth2.resourceserver.jwt.issuer-uri` (o `jwk-set-uri`) con caché controlada y tolerancia a rotación de `kid`, eliminando la dependencia exclusiva del archivo estático `supabase-jwk.json`.
3. **Habilitación de *Leaked Password Protection*:** Al migrar el proyecto Supabase al **Plan Pro** productivo, activar `Authentication → Sign In / Providers → Email → Prevent use of leaked passwords`.
4. **Protección de sesión Web:** Evaluar un patrón BFF/proxy con *cookies* `HttpOnly; Secure; SameSite=Strict` para el cliente Web, o bien endurecer cabeceras de seguridad (CSP estricta sin *inline scripts*) si se mantiene el flujo directo de SPA.
5. **Observabilidad y trazabilidad de seguridad:** Incorporar `spring-boot-starter-actuator` (exponiendo únicamente `/actuator/health` públicamente), logging estructurado en JSON para eventos `401`/`403` y auditoría forense de consultas clínicas para cumplimiento institucional.

---

## Consecuencias

- **En la tesis (§7.2 y §7.3):** Se refleja con total honestidad técnica qué protecciones ya existen (IDaaS, ownership, RLS) y qué endurecimiento operativo queda proyectado para un entorno clínico masivo, sin sobre-cargar la prosa con nombres de configuración interna.
- **Para despliegue futuro:** Queda una lista de verificación concreta y priorizada previa a abrir la plataforma a hospitales o cohortes reales en producción.

---

## Referencias

- [`SecurityConfig.java`](../../../backend/src/main/java/com/agustin/backend_dialysis_record/security/SecurityConfig.java) · [`application.properties`](../../../backend/src/main/resources/application.properties) · [`GlobalExceptionHandler.java`](../../../backend/src/main/java/com/agustin/backend_dialysis_record/controller/GlobalExceptionHandler.java)
- [`token_storage.dart`](../../../frontend/lib/core/auth/token_storage.dart) · [`main.dart`](../../../frontend/lib/main.dart)
- [ADR 0006 - Autenticación Supabase](ADR%200006%20Autenticacion%20Supabase.md)
