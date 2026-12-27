# ADR 0006: Migración de Autenticación de Spring Boot a Supabase Auth

## 1. Contexto

El backend actual (*Spring Boot*) ha implementado un sistema de JWT manual (`JwtService`, `JwtAuthFilter`, `RefreshTokenService`). Si bien este sistema funciona para credenciales tradicionales (Email y Contraseña), resulta complejo y frágil al intentar extenderlo a **OAuth2 (Google/Apple Sign-In)** y a la validación de correos por **OTP**.

Para evitar construir infraestructura crítica de ciberseguridad desde cero (envío de correos transaccionales, expiración de OTPs, validación de firmas de Google/Apple), se decide delegar esta responsabilidad.

## 2. Decisión

Se migrará la autenticación 100% a **Supabase Auth**.
- **El Frontend (Flutter)** se comunicará directamente con Supabase para registrar usuarios, hacer login con Google/Apple y validar OTPs.
- **El Backend (Spring Boot)** dejará de emitir tokens. Se convertirá en un **OAuth2 Resource Server** que confiará en los JWTs emitidos por Supabase.

### Cambios Arquitectónicos Clave:
1. **Spring Boot Security:** Se eliminará el filtro JWT manual. Se usará `spring-boot-starter-oauth2-resource-server` que, mediante un `Issuer-Uri`, descargará las llaves públicas de Supabase para validar los tokens entrantes de forma nativa.
2. **Modelo de Datos:** La entidad `UserAccount` perderá su columna `passwordHash` y ganará una columna `authId` (UUID). El registro de usuarios será un proceso de dos pasos: el cliente se autentica en Supabase, y luego llama al backend para crear el perfil (`Patient`/`Doctor`) vinculándolo a su UUID.
3. **Flutter:** Supabase se encargará del refresco automático de tokens en segundo plano. El interceptor de *Dio* simplemente adjuntará el token de Supabase a todas las peticiones dirigidas al backend.

## 3. Consecuencias

### Positivas
- **Reducción de Código Crítico:** Se elimina el riesgo de implementar mal la rotación de Refresh Tokens o el hashing de contraseñas.
- **Aceleración del Desarrollo:** La integración de Google/Apple Sign-In toma horas en lugar de semanas.
- **Ecosistema Spring Boot:** Usar el `ResourceServer` nativo de Spring Security es el estándar de facto de la industria, haciendo que el backend sea más robusto.

### Negativas / Esfuerzo
- Hay que borrar código funcional en el que se había invertido tiempo (`JwtService`, `RefreshTokenService`).
- El flujo de registro cambia: la creación de perfiles médicos ahora depende de que el usuario haya completado exitosamente su registro en Supabase.
