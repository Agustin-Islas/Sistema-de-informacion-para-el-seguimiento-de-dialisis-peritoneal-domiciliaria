# Evaluacion funcional

> Corresponde a la seccion 6.2 del Capitulo 6 de la tesis.

## Objetivo

Verificar que los casos de uso principales del sistema operan correctamente en ambos roles (paciente y doctor). Cada caso de prueba se ejecuta contra el prototipo funcional y se documenta su resultado.

## Que evaluar

### Autenticacion

| #    | Caso de prueba                            | Resultado esperado                            | Estado                       |
| ---- | ----------------------------------------- | --------------------------------------------- | ---------------------------- |
| F-01 | Registro de paciente con datos validos    | Cuenta creada, redirige a login               | Aprobado (Test Automatizado) |
| F-02 | Registro de doctor con datos validos      | Cuenta creada, redirige a login               | Aprobado (Test Automatizado) |
| F-03 | Login paciente con credenciales correctas | Accede a home de paciente                     | Aprobado (Test Manual)       |
| F-04 | Login doctor con credenciales correctas   | Accede a home de doctor                       | Aprobado (Test Manual)       |
| F-05 | Login con password incorrecta             | Muestra error, no accede                      | Aprobado (Test Manual)       |
| F-06 | Login con email inexistente               | Muestra error, no accede                      | Aprobado (Test Manual)       |
| F-07 | Renovacion automatica de token expirado   | Sesion continua sin interrupcion              | Aprobado (Test Manual)       |
| F-08 | Logout cierra sesion                      | Vuelve a pantalla de login, tokens eliminados | Aprobado (Test Manual)       |

### Cambios de diálisis (paciente)

| #    | Caso de prueba                                             | Resultado esperado                           | Estado                       |
| ---- | ---------------------------------------------------------- | -------------------------------------------- | ---------------------------- |
| F-09 | Crear cambio con datos completos                           | Cambio guardado, aparece en lista del día    | Aprobado (Test Automatizado) |
| F-10 | Crear cambio con concentración personalizada               | Cambio guardado con concentración custom     | Aprobado (Test Automatizado) |
| F-11 | Crear cambio con concentración no permitida                | Rechazada con mensaje de error               | Aprobado (Test Automatizado) |
| F-12 | Editar cambio existente                                    | Datos actualizados correctamente             | Aprobado (Test Automatizado) |
| F-13 | Eliminar cambio                                            | Cambio desaparece de la lista                | Aprobado (Test Automatizado) |
| F-14 | Cálculo automático de balance parcial (infusión - drenaje) | Valor correcto en el cambio guardado         | Aprobado (Test Automatizado) |
| F-15 | Cambio post-medianoche asignado a jornada clínica correcta | Cambio de 00:30 aparece bajo el día anterior | Aprobado (Test Automatizado) |
| F-16 | Indicador visual de cambio nocturno                        | Cambio muestra badge de turno noche          | Aprobado (Test Manual)       |

### Consulta de historiales (paciente)

| #    | Caso de prueba                  | Resultado esperado                           | Estado                       |
| ---- | ------------------------------- | -------------------------------------------- | ---------------------------- |
| F-17 | Ver cambios del día actual      | Lista con todos los cambios de hoy           | Aprobado (Test Automatizado) |
| F-18 | Navegar a otro día              | Cambios del día seleccionado                 | Aprobado (Test Automatizado) |
| F-19 | Ver historial mensual           | Lista agrupada por día con resumen           | Aprobado (Test Manual)       |
| F-20 | Filtrar historial cambiando mes | Datos del mes seleccionado                   | Aprobado (Test Automatizado) |
| F-21 | Ver resumen de UF semanal       | Gráficos/datos de ultrafiltración por semana | Aprobado (Test Automatizado) |

### Reportes

| #    | Caso de prueba           | Resultado esperado                             | Estado                 |
| ---- | ------------------------ | ---------------------------------------------- | ---------------------- |
| F-22 | Generar PDF mensual      | PDF con tabla de cambios por día, UF calculada | Aprobado (Test Manual) |
| F-23 | Generar PDF por rango personalizado | PDF con datos y promedios del rango seleccionado (hasta 90 días) | Aprobado (Test Manual + Unitario) |
| F-24 | Compartir PDF generado   | Acción de share funciona correctamente         | Aprobado (Test Manual) |

### Perfil de paciente

| #    | Caso de prueba                      | Resultado esperado                           | Estado                 |
| ---- | ----------------------------------- | -------------------------------------------- | ---------------------- |
| F-25 | Ver perfil del paciente             | Datos personales visibles                    | Aprobado (Test Manual) |
| F-26 | Editar datos del perfil             | Cambios guardados y reflejados               | Aprobado (Test Manual) |
| F-27 | Agregar concentración personalizada | Nueva concentración disponible en formulario | Aprobado (Test Manual) |

### Flujo del doctor

| #    | Caso de prueba                       | Resultado esperado                          | Estado                       |
| ---- | ------------------------------------ | ------------------------------------------- | ---------------------------- |
| F-28 | Ver lista de pacientes asociados     | Lista con pacientes del doctor              | Aprobado (Test Automatizado) |
| F-29 | Vincular paciente mediante invitación y aceptación | Invitación emitida (7 días) y vínculo habilitado tras consentimiento | Aprobado (Test Aut.) |
| F-30 | Buscar paciente por nombre/DNI/email | Resultados filtrados correctamente          | Aprobado (Test Manual)       |
| F-31 | Desasociar paciente                  | Paciente desaparece de la lista del doctor  | Aprobado (Test Automatizado) |
| F-32 | Ver detalle mensual de paciente      | Dashboard con datos de cambios del paciente | Aprobado (Test Manual)       |
| F-33 | Generar PDF de paciente asociado     | PDF con datos del paciente seleccionado     | Aprobado (Test Manual)       |

### Diferenciación por roles

| #    | Caso de prueba                                          | Resultado esperado      | Estado                 |
| ---- | ------------------------------------------------------- | ----------------------- | ---------------------- |
| F-34 | SessionGate redirige paciente a home paciente           | Home correcta según rol | Aprobado (Test Manual) |
| F-35 | SessionGate redirige doctor a home doctor               | Home correcta según rol | Aprobado (Test Manual) |
| F-36 | Paciente no accede a rutas de doctor                    | Redirección o error 403 | Aprobado (Test Manual) |
| F-37 | Doctor no accede a rutas de paciente (carga de cambios) | Redirección o error 403 | Aprobado (Test Manual) |

## Como ejecutar

1. Preparar un entorno con backend corriendo y base de datos limpia.
2. Crear usuarios de prueba (al menos 1 paciente, 1 doctor).
3. Ejecutar cada caso de prueba manualmente o con tests automatizados.
4. Registrar resultado en la columna "Estado": `Paso`, `Fallo` o `No ejecutado`.
5. Documentar los defectos encontrados con descripcion y severidad.

## Defectos encontrados

| # | Caso | Descripcion del defecto | Severidad | Estado |
|---|------|------------------------|-----------|--------|
| | | | | |

> Completar durante la ejecucion de las pruebas.

## Ver tambien

- [Plan de pruebas](../calidad/Plan%20de%20pruebas.md)
- [Evaluacion de seguridad](Evaluacion%20de%20seguridad.md)
- [Evaluacion de usabilidad](Evaluacion%20de%20usabilidad.md)
- [Evaluacion comparativa](Evaluacion%20comparativa.md)
