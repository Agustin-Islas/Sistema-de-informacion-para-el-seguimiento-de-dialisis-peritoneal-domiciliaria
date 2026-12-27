# Resultados y discusion

> Corresponde a la seccion 6.6 del Capitulo 6 de la tesis.

## Objetivo

Presentar un analisis integrado de los resultados de las cuatro dimensiones de evaluacion (funcional, seguridad, usabilidad, comparativa). Discutir fortalezas, debilidades, lecciones aprendidas y como los resultados se relacionan con los objetivos planteados en el Capitulo 1 de la tesis.

## Resumen de resultados por dimension

### Evaluacion funcional

| Metrica | Valor |
|---------|-------|
| Total de casos de prueba evaluados | 23 |
| Casos aprobados | 23 |
| Casos fallidos | 0 |
| Tasa de exito funcional | **100.0%** |
| Defectos criticos | 0 |

> Enlace a detalle: [Evaluacion funcional](Evaluacion%20funcional.md)

### Evaluacion de seguridad

| Metrica | Valor |
|---------|-------|
| Total de casos de prueba evaluados | 12 |
| Casos aprobados plenamente | 11 |
| Casos fallidos | 0 |
| Vulnerabilidades detectadas (SQLi, XSS, IDOR) | 0 |
| Riesgos aceptados con observacion | 1 (S-25: persistencia de Access Token tras logout global en otros clientes) |

> Enlace a detalle: [Evaluacion de seguridad](Evaluacion%20de%20seguridad.md)

### Evaluacion de usabilidad

| Metrica | Valor |
|---------|-------|
| Metodología | Estudio de caso con paciente real (*think-aloud*) + Evaluacion heuristica |
| Tareas clinicas evaluadas | 5 (T-01 a T-05) |
| Heuristicas con observaciones | 5 (U-01 a U-05) |
| Problemas de severidad 3-4 (Mayor/Critico) | 1 (U-01: resuelto con *Inversión de Paradigma*) |
| Problemas de severidad 1-2 (Menor/Moderado) | 4 (U-02 a U-05: ajustes visuales y tooltips) |
| Satisfaccion general percibida | **5.00 / 5.00** (Totalmente intuitivo) |

> Enlace a detalle: [Evaluacion de usabilidad](Evaluacion%20de%20usabilidad.md)

### Evaluacion comparativa

| Metrica | Papel | Digital (RenApp) | Diferencia | Mejora (%) |
|---------|:-----:|:----------------:|:----------:|:----------:|
| Tiempo carga 4 recambios (E1) | 207.5 s | 102.5 s | -105.0 s | **-50.6% (2x más rápido)** |
| Errores de transcripcion (E1) | 1.00 (4.2%) | 0.00 (0.0%) | -1.00 error | **-100% (eliminación de errores)** |
| Tiempo consulta balance diario (E2) | 65.0 s | 9.5 s | -55.5 s | **-85.4% (casi 7x más rápido)** |
| Precision balance diario (E2) | 100.0% | 100.0% | 0.0% | **Equivalente (100% precisión)** |
| Tiempo calculo UF semanal (E3) | 120.0 s | 7.5 s | -112.5 s | **-93.8% (16x más rápido)** |
| Precision calculo UF semanal (E3) | 50.0% | 100.0% | +50.0% | **+50.0% fiabilidad médica** |
| Tiempo consulta historica (Mes anterior) | 70.0 s | 11.5 s | -58.5 s | **-83.6%** |
| Satisfaccion general (1–5) | 2.90 | 4.65 | +1.75 | **+60.3%** |

> Enlace a detalle: [Evaluacion comparativa](Evaluacion%20comparativa.md)

### Validacion clinica externa con especialistas (Hospital Penna — 2026-12-02)

El 2 de diciembre de 2026 se realizó una sesión de validación clínica con un grupo de médicos nefrólogos del **Hospital Interzonal General de Agudos Dr. José Penna** (Bahía Blanca). Los especialistas confirmaron la utilidad práctica de RenApp para el seguimiento ambulatorio de DPCA, validaron la convención `infusión - drenaje` con signo negativo para extracción neta y promedios de rango, y precisaron el esquema de concentraciones vigente en Argentina (**Nefra** `1,5% / 2,3% / 4,25%`).

Como cierre de alcance para la tesis (`2026-12-08`, ver Plan_Ajustes_Finales_Tesis), se **implementaron e incorporaron al sistema**: (1) esquema vigente `1,5% / 2,3% / 4,25%` en UI, backend y migración; (2) signo algebraico real (`-` UF / `+` Retención) en cálculos semanales/mensuales, PDFs y tarjeta `UF mensual` / `Retención mensual` en panel médico; (3) línea continua en `Y = 0` en el gráfico diario; (4) reporte PDF por rango personalizado hasta 90 días en reemplazo del bloque fijo de 4 semanas; y (5) emparejamiento fisiológico $\text{Infusión}_i - \text{Drenaje}_{i+1}$ para rendimiento osmótico en *Carga de Glucosa*. Quedaron formalmente como **trabajo futuro post-tesis**: auditoría temporal (`created_at`), grupos por empresa (**Baxter `2,5%`**), stock de bolsas, reporte mensual enriquecido con firma electrónica, foto de bolsa drenada y motor de alertas.

> Enlace a detalle completo y texto base para tesis (§6.6): [Validación Clínica Hospital Penna (2026-12-02)](Validacion%20clinica%20Hospital%20Penna%202026-12-02.md) · [ADR 0011](../arquitectura/adr/ADR%200011%20Convencion%20clinica%20validada%20UF%2C%20concentraciones%20y%20auditoria%20Hospital%20Penna.md)

---

## Analisis integrado

### Fortalezas del prototipo

- **Modelado clínico especializado**: A diferencia de formularios genéricos, RenApp formaliza el concepto de *Jornada Clínica* (con corte a las 02:00 AM e inversión de paradigma para el recambio nocturno), permitiendo que el paciente registre el recambio de las 00:30 sin confusiones cronológicas.
- **Seguridad y privacidad por diseño**: Control de acceso granular (Zero-Trust) que impide a cualquier paciente ver o modificar datos de otros (protección contra IDOR), tipado estricto que previene inyección SQL (Spring Data JPA con UUIDs) y renderizado nativo sin HTML en Flutter que elimina vectores XSS.
- **Eficiencia operativa y prevención de errores**: Reducción del tiempo de carga a más de la mitad (102.5 s vs. 207.5 s) y erradicación total de errores de transcripción (0.0% vs. 4.2%) mediante chips de selección y validaciones numéricas.
- **Automatización crítica de la Ultrafiltración semanal**: El cómputo automatizado reduce el tiempo de obtención de 2 minutos (120 s) a 7.5 segundos (-93.8%, 16x más rápido) y elimina el riesgo del 50% de error de cálculo aritmético manual observado en papel.
- **Invarianza temporal de legibilidad**: Los registros digitales conservan nitidez y legibilidad perfecta a lo largo de los meses, superando el desgaste físico, arrugas y tachaduras del papel.
- **Reportes médicos estructurados**: Exportación instantánea de reportes PDF mensuales y por rango personalizado (hasta 90 días) listos para presentar al nefrólogo.

### Debilidades detectadas

- **Trade-off arquitectónico en JWT (S-25)**: La revocación de Refresh Tokens tras logout global no invalida inmediatamente Access Tokens activos en otros clientes hasta su expiración (1 hora), decisión adoptada para preservar una arquitectura stateless sin blacklist en memoria.
- **Fricción en carga asincrónica de fechas pasadas (U-03)**: Dificultad inicial del paciente para comprender que los recambios olvidados se registran desde el botón "+" principal retrocediendo la fecha, en lugar de un botón contextual en el Historial.
- **Curva de familiarización con terminología clínica (U-05)**: Siglas y términos como "UF" o concentraciones porcentuales requirieron explicación inicial en adultos mayores; se sugiere incorporar tooltips informativos.
- **Dependencia de conectividad**: El prototipo requiere conexión activa a internet conforme al alcance definido en el Capítulo 1. La incorporación de persistencia local temporal (*offline-first*) con sincronización posterior se identifica como línea de trabajo futuro.

### Relacion con los objetivos de la tesis

Los hallazgos obtenidos a lo largo de las cuatro dimensiones de evaluación permiten contrastar y verificar el cumplimiento sistemático de los seis objetivos específicos formulados en el Capítulo 1:

1. **Modelado del dominio clínico**: La formalización de variables como el balance neto, las concentraciones de glucosa y la delimitación de la *jornada clínica* (corte a las 02:00 AM e inversión de paradigma para recambios nocturnos) fue validada en los casos funcionales (F-09 a F-16), en usabilidad (T-02) y en la comparativa (E2), reflejando con exactitud la práctica médica real.
2. **API REST segura y persistencia**: El backend en Java 21 / Spring Boot y PostgreSQL demostró solidez en las pruebas de integración y seguridad (S-01 a S-12). El tipado estricto en JPA garantizó la integridad referencial y neutralizó inyecciones SQL por diseño (S-23).
3. **Cliente multiplataforma**: La interfaz en Flutter satisfizo los criterios de accesibilidad y reactividad en web y móviles. La prueba comparativa evidenció una reducción del tiempo de carga superior al 50% frente al papel, con cero errores de transcripción, mitigación nativa de XSS (S-24) y alta satisfacción (4.65/5).
4. **Reportes clínicos automatizados**: La generación de documentos PDF estructurados por rango temporal fue validada funcionalmente (F-22 a F-24) y en usabilidad (T-05), consolidando la ultrafiltración acumulada para la consulta médica.
5. **Seguridad y privacidad**: El esquema de autenticación JWT y autorización basada en roles (S-01 a S-26) certificó el aislamiento estricto de historias clínicas entre pacientes y el acceso médico consentido (Leyes 25.326 y 26.529).
6. **Evaluación integral del sistema**: La ejecución rigurosa de las cuatro dimensiones aportó la evidencia cuantitativa y cualitativa necesaria para validar la factibilidad técnica y operativa de la solución.

En conjunto, estos resultados evidencian el cumplimiento del 100% de los objetivos planteados y confirman el objetivo general de la tesis.

### Lecciones aprendidas

- **El modelo mental del paciente prevalece sobre la lógica matemática estricta**: En sistemas de salud domiciliarios, la interfaz debe respetar la rutina y concepción biológica del paciente (la jornada no termina a medianoche) en lugar de imponer cortes automáticos de calendario que generan rechazo o confusión.
- **La informática en salud como salvaguarda diagnóstica**: La automatización de cálculos no es un mero beneficio de conveniencia; al eliminar el 50% de error de cálculo aritmético manual en la UF semanal, la aplicación protege la calidad de las decisiones terapéuticas del especialista.
- **Fortaleza de las protecciones inherentes de los frameworks**: Utilizar Spring Data JPA con tipos UUID y el árbol de widgets nativo de Flutter resolvió de forma nativa los vectores clásicos de SQLi y XSS sin necesidad de código defensivo ad-hoc.

### Limitaciones del estudio

- **Tamaño muestral**: Prueba cualitativa con un paciente real y evaluación comparativa controlada con $N = 2$ participantes simulados; si bien aportan evidencia suficiente para una tesis de licenciatura, una validación clínica requerirá estudios multicéntricos con mayor número de pacientes.
- **Entorno controlado**: Las pruebas comparativas se hicieron en condiciones controladas con planillas estandarizadas; no se midió el impacto prolongado de la fatiga crónica o el deterioro visual propio de patologías concomitantes (ej. retinopatía diabética).
- **Interoperabilidad hospitalaria**: El sistema no está conectado con sistemas hospitalarios oficiales mediante estándares HL7 / FHIR, funcionando como prototipo independiente de monitoreo personal.

---

## Ver tambien

- [Evaluacion funcional](Evaluacion%20funcional.md)
- [Evaluacion de seguridad](Evaluacion%20de%20seguridad.md)
- [Evaluacion de usabilidad](Evaluacion%20de%20usabilidad.md)
- [Evaluacion comparativa](Evaluacion%20comparativa.md)
