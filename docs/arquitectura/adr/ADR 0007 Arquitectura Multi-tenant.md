# ADR 0007 - Arquitectura Multi-tenant (Base de datos única con Row-Level Security)

## Estado

Aceptada.

## Contexto

El sistema está evolucionando para ser ofrecido como un SaaS a múltiples clínicas y centros de diálisis. Es fundamental asegurar que los datos de pacientes y médicos de una clínica estén completamente aislados de los de otra clínica, por razones de privacidad y seguridad médica.

Se evaluaron tres opciones de arquitectura multi-tenant:
1. Base de datos única, tablas compartidas con separación a nivel de fila (Row-Level Security).
2. Base de datos única, esquemas separados (un schema por clínica).
3. Bases de datos completamente separadas (Database-per-tenant).

## Decisión

Se decide implementar la **Opción 1: Base de datos única con Row-Level Security (RLS)** utilizando Supabase/PostgreSQL.

Esto implica:
- Agregar una columna `clinic_id` (o equivalente) a todas las tablas relevantes (usuarios/médicos, pacientes, sesiones de diálisis, etc.).
- Configurar políticas RLS en PostgreSQL para asegurar que las consultas (SELECT, INSERT, UPDATE, DELETE) solo puedan acceder a las filas donde el `clinic_id` coincida con el `clinic_id` asignado al usuario autenticado.

## Consecuencias

Ventajas:
- **Costo y Mantenimiento:** Permite iterar rápidamente y mantener los costos de infraestructura al mínimo, al gestionar una única base de datos y un único esquema (las migraciones aplican para todos).
- **Seguridad robusta:** Al delegar la seguridad a la base de datos mediante RLS (Row-Level Security) en lugar de depender exclusivamente de los filtros lógicos en el backend o frontend, se mitiga el riesgo de fugas de datos.
- **Escalabilidad:** Soporta eficientemente el crecimiento inicial.

Costos y Riesgos:
- Es crucial diseñar y probar rigurosamente las políticas RLS en Supabase. Un error de configuración a este nivel podría ser catastrófico.
- A muy largo plazo o bajo regulaciones extremadamente estrictas que varíen por región, podría llegar a requerirse Database-per-tenant, pero no es necesario para la etapa de validación y crecimiento temprano.

## Acciones pendientes

- [ ] Diseñar la estructura de la tabla `clinics` (o entidad que represente al tenant).
- [ ] Generar migración para agregar `clinic_id` a las entidades principales (`patients`, tabla de perfiles de usuario, etc.).
- [ ] Implementar y testear las políticas RLS en Supabase.
- [ ] Modificar el flujo de registro o asignación para que los usuarios (médicos) queden vinculados a su clínica correspondiente.
