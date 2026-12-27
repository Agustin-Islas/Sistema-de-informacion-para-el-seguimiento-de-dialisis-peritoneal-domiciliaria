# Evaluacion comparativa

> Corresponde a la seccion 6.5 del Capitulo 6 de la tesis.

## Objetivo

Comparar cuantitativa y cualitativamente el flujo digital en **RenApp** frente al registro tradicional en **soporte papel** (planilla física preimpresa) en diálisis peritoneal continua ambulatoria (DPCA), evaluando tiempo de carga, errores de transcripción, eficiencia de consulta (balance diario y ultrafiltración semanal) y el impacto del deterioro físico y temporal del papel.

## Diseño del estudio

### Metodología y Participantes ($N = 2$)
Estudio comparativo experimental controlado intra-sujeto (*within-subjects*) con orden contrabalanceado para mitigar efectos de aprendizaje:

- **P1 (Grupo A: Papel $\rightarrow$ RenApp)**: Adulto de 38 años con familiaridad tecnológica media/alta (simula el perfil de paciente joven o cuidador familiar).
- **P2 (Grupo B: RenApp $\rightarrow$ Papel)**: Adulto de 67 años con baja familiaridad digital (perfil prevalente en pacientes de DPCA).

> [!NOTE]
> **Premisa metodológica del papel (Best-Case Scenario)**: Se provee una fotocopia estándar en blanco con cuadrícula predefinida. No se computa el tiempo previo de dibujar tablas a mano con regla en cuadernos (que añade entre 5 y 10 minutos semanales cuando faltan fotocopias hospitalarias), evaluando así al papel en su condición más favorable.
> 
> **Protocolo de medición y cronometraje**: Las mediciones temporales se registraron mediante cronómetro digital de precisión. El cómputo inició en el instante en que el facilitador finalizó la lectura de la consigna experimental y concluyó cuando el participante confirmó la acción en la interfaz (presionando «Guardar» en el formulario en E1) o verbalizó en voz alta la respuesta requerida (en E2, E3 y búsqueda histórica). Para el registro en papel se permitió el uso opcional de calculadora del teléfono celular (empleada por P1 en E3) y se suministró una carpeta de archivo simulada con planillas de las cuatro semanas previas para el ensayo retrospectivo.

---

## Escenarios de prueba

1. **E1: Carga de jornada clínica típica (4 recambios)**:
   Registro de los 4 recambios del día (07:30, 12:00, 18:00 y nocturno post-medianoche a las 00:30; 1500 ml de infusión, 1.5% glucosa, drenajes entre 1550 y 1585 ml).
   - *Papel*: Transcripción manual en la planilla fotocopiada en blanco.
   - *RenApp*: Carga asistida mediante selectores de concentración, fecha y teclado numérico validado.

2. **E2: Consulta de indicador diario (Balance total)**:
   Consigna: *"¿Cuál fue el balance total del martes pasado?"*.
   - *Papel*: Búsqueda en la planilla semanal y cálculo aritmético manual (Infusión total − Drenaje total, o resta de volúmenes acumulados).
   - *RenApp*: Navegación al día; el balance (−270 ml) se exhibe precalculado y diferenciado por color (remoción efectiva) en la cabecera.

3. **E3: Agregación clínica periódica (Ultrafiltración semanal)**:
   Consigna: *"¿Cuál fue la ultrafiltración total acumulada de la última semana (últimos 7 días)?"*.
   - *Justificación clínica*: En la práctica habitual, la UF semanal suele ser calculada por el personal de enfermería durante la consulta médica a partir de la planilla, aunque algunos pacientes metódicos la computan previamente para su propio seguimiento. Al involucrar la suma algebraica de 7 jornadas (hasta 28 recambios con balances positivos y negativos), es un cálculo altamente propenso a errores si no lo realiza personal calificado, e insume valiosos minutos de atención en el control clínico.
   - *Papel*: Suma manual de los 7 balances diarios con lápiz o calculadora.
   - *RenApp*: Consulta inmediata en la sección de Historial / Resumen semanal donde el sistema consolida el total de forma automática.

4. **Eje transversal: Accesibilidad y degradación temporal**:
   Comparación del tiempo de búsqueda entre la **última semana** y el **mes anterior** (30 días atrás), analizando la pérdida de legibilidad en papel (desgaste físico por manipulación continua, hojas dobladas, tachaduras sobre casilleros reducidos y caligrafía nocturna apresurada) frente a la estabilidad del registro digital.

---

## Resultados de la simulación controlada ($N = 2$)

A continuación se exponen los hallazgos empíricos obtenidos en las simulaciones controladas. Para favorecer la claridad pedagógica y mantener el rigor metodológico, la presentación de los resultados se articula en dos niveles complementarios: en primer lugar, se expone el desempeño individual desagregado de cada participante (Sección 1), permitiendo contrastar el comportamiento de perfiles disímiles (usuario joven con familiaridad tecnológica previa frente a adulto mayor con baja destreza digital); en segundo lugar, se sintetizan las métricas cuantitativas consolidadas en una matriz comparativa transversal (Sección 2), desglosando los cuatro escenarios evaluados (carga diaria E1, consulta puntual de balance E2, cálculo agregado de ultrafiltración semanal E3 y búsqueda retrospectiva sujeta a degradación física). Este esquema preserva la trazabilidad experimental y proporciona una lectura didáctica e integrada de las ventajas operativas del soporte digital frente al analógico.

### 1. Desempeño individual de los participantes

| Participante | Soporte | Tiempo E1 (s) | Errores E1 | Tiempo E2 (s) | Éxito E2 | Tiempo E3 (s) | Éxito E3 | Búsqueda Mes Anterior (s) | Satisfacción (1–5) | Observaciones cualitativas |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|---|
| **P1** (38a, tecno-familiar) | **Papel** | 175 | 0 | 52 | Sí | 95 | Sí | 55 | 2.8 | Escribió rápido. Requirió calculadora del teléfono para E3. Hojear hojas sueltas le insumió tiempo. |
| **P1** (38a, tecno-familiar) | **RenApp** | 85 | 0 | 7 | Sí | 6 | Sí | 9 | 4.8 | Carga táctil fluida. Destacó la inmediatez de la UF semanal en pantalla sin hacer cuentas. |
| **P2** (67a, adulto mayor) | **RenApp** | 120 | 0 | 12 | Sí | 9 | Sí | 14 | 4.5 | Inició en la app; los botones grandes y validaciones evitaron errores de horario y volumen. |
| **P2** (67a, adulto mayor) | **Papel** | 240 | 2 | 78 | Sí | 145 | No | 85 | 3.0 | Omitió concentración; en E2 calculó bien el balance pero le tomó 78s; en E3 erró la suma semanal. |

### 2. Resumen comparativo de métricas

| Métrica evaluada | Papel (Promedio) | RenApp (Promedio) | Diferencia | Mejora (%) |
|---|:---:|:---:|:---:|:---:|
| **Tiempo de carga 4 recambios (E1)** | 207.5 s (~3m 28s) | 102.5 s (~1m 42s) | -105.0 s | **-50.6% (2x más rápido)** |
| **Errores de transcripción (E1)** | 1.0 error (4.2%) | 0.0 error (0.0%) | -1.0 error | **-100% (eliminación de errores)** |
| **Tiempo consulta balance diario (E2)** | 65.0 s | 9.5 s | -55.5 s | **-85.4% (casi 7x más rápido)** |
| **Precisión balance diario (E2)** | 100.0% (2/2) | 100.0% (2/2) | 0.0% | **Equivalente (100% precisión)** |
| **Tiempo cálculo UF semanal (E3)** | 120.0 s (2m 00s) | 7.5 s | -112.5 s | **-93.8% (16x más rápido)** |
| **Precisión cálculo UF semanal (E3)** | 50.0% (1/2) | 100.0% (2/2) | +50.0% | **+50.0% fiabilidad médica** |
| **Búsqueda histórica (Mes anterior)** | 70.0 s (~1m 10s) | 11.5 s | -58.5 s | **-83.6%** |
| **Satisfacción global (Likert 1–5)** | 2.90 | 4.65 | +1.75 | **+60.3%** |

### 3. Impacto de la degradación temporal y legibilidad

Al contrastar la consulta reciente (**última semana: E2**) contra la retrospectiva (**mes anterior**):
- **En papel**: El tiempo de localización retrospectiva demanda 70.0 s (~1m 10s), viéndose ralentizado por la búsqueda física en planillas archivadas, el hojeo manual y la variabilidad caligráfica. En adultos mayores (P2), encontrar registros archivados insumió 85 s frente a los 55 s del usuario joven.
- **En RenApp**: El acceso histórico es prácticamente **invariable** (de 9.5 s a 11.5 s, apenas $+2.0\text{ s}$), garantizando legibilidad tipográfica uniforme e indexada en cualquier período temporal (reducción del 83.6% frente al soporte físico).

---

## Discusión de resultados

1. **Eficiencia y prevención de errores en la carga**: Aún bajo la condición más benévola para el papel (disponibilidad de planilla preimpresa), RenApp reduce el tiempo a la mitad (102.5 s vs. 207.5 s) y erradica los errores de transcripción mediante chips de concentración precargados y validación de rangos numéricos.
2. **Automatización de la UF semanal y optimización de la consulta**: Aunque la UF semanal suele ser calculada por la enfermera en la consulta clínica (o por pacientes especialmente rigurosos), el método manual en papel demostró ser lento (2 minutos, 120 s) y muy propenso a errores aritméticos cuando no interviene personal calificado (50% de error en la prueba). RenApp aporta un doble beneficio: otorga al paciente visibilidad instantánea (7.5 s) sin esfuerzo de cálculo, y ahorra al equipo de enfermería el tiempo de sumar manualmente planillas, eliminando el riesgo de errores en la consulta médica.
3. **Persistencia temporal sin degradación**: La ventaja del soporte digital se amplifica con el transcurso de las semanas. Mientras el papel sufre desgaste físico por manipulación y pérdida de legibilidad que dificulta auditar datos antiguos, RenApp proporciona trazabilidad limpia, consultas inmediatas y exportación de reportes PDF mensuales y por rango personalizado.
4. **Costo operativo de la fotocopia**: Si se añade la sobrecarga real de diseñar tablas a mano con regla en cuadernos cuando escasean las fotocopias hospitalarias, el ahorro operativo de la aplicación digital resulta aún más concluyente.

---

## Ver tambien

- [Evaluacion funcional](Evaluacion%20funcional.md)
- [Evaluacion de seguridad](Evaluacion%20de%20seguridad.md)
- [Evaluacion de usabilidad](Evaluacion%20de%20usabilidad.md)
- [Resultados y discusion](Resultados%20y%20discusion.md)
