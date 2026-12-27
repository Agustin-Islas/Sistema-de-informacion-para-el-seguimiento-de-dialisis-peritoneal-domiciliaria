# Evaluacion de usabilidad

> Corresponde a la seccion 6.4 del Capitulo 6 de la tesis.

## Objetivo

Evaluar la calidad de la interfaz del sistema mediante una evaluacion heuristica y/o pruebas con usuarios simulados. El foco esta en medir la claridad de la interfaz, el tiempo de carga de un cambio de dialisis, los errores observados y la satisfaccion general.

Al tratarse de una aplicacion medica de uso diario, la usabilidad es critica: un paciente que no puede cargar un recambio rapidamente o que comete errores por una interfaz confusa pierde confianza en la herramienta y vuelve al papel.

## Metodología Aplicada

Para garantizar resultados con alto valor cualitativo y representatividad clínica, se optó por un enfoque mixto (Estudio de Caso):
1. **Prueba con Usuario Real (Piloto):** Se observó a un paciente real de diálisis peritoneal domiciliaria interactuando con la aplicación utilizando el protocolo de "pensamiento en voz alta" (think-aloud). Se definieron tareas concretas (carga de recambios, edición, consulta y exportación).
2. **Evaluación Heurística:** En paralelo a la prueba empírica, el evaluador analizó las fricciones del usuario mapeándolas contra las 10 heurísticas de Nielsen adaptadas al contexto médico.

### Heurísticas Evaluadas (Basadas en Nielsen)

| # | Heurística | Descripción contextualizada |
|---|------------|-----------------------------|
| H-01 | Visibilidad del estado del sistema | ¿El paciente sabe si su cambio se guardó? ¿Los avisos visuales (banners, snackbars) son claros? |
| H-02 | Correspondencia con el mundo real | ¿Los términos (recambio, infusión, UF, jornada clínica) coinciden con el dominio médico? |
| H-03 | Control y libertad del usuario | ¿Puede editar o deshacer un error fácilmente? |
| H-04 | Consistencia y estándares | ¿Sigue las convenciones del Design System? |
| H-05 | Prevención de errores | ¿Hay validaciones numéricas en los formularios? |
| H-06 | Reconocimiento en lugar de memoria | ¿El paciente necesita recordar datos o la interfaz se los muestra? |
| H-07 | Flexibilidad y eficiencia de uso | ¿Puede registrar cambios rápidamente, incluso cargas asincrónicas (días anteriores)? |
| H-08 | Diseño estético y minimalista | ¿La interfaz resalta los datos clínicos críticos sin sobrecarga? |
| H-09 | Ayuda para recuperar errores | ¿Los mensajes de error guían a la solución? |
| H-10 | Ayuda y documentación | ¿Hay explicaciones o ayuda para conceptos técnicos? |

### Escala de Severidad

Para clasificar los hallazgos encontrados durante la prueba piloto se utilizó la siguiente escala:
* **1 - Menor:** Problema cosmético, sugerencia de mejora de UX.
* **2 - Moderado:** Fricción leve, requiere un par de intentos pero no bloquea la tarea.
* **3 - Mayor:** Problema importante que afecta la experiencia o el modelo mental clínico.
* **4 - Catastrófico:** Impide por completo completar la tarea médica.

---

## Resultados del Estudio de Caso (Prueba Piloto)

Se realizó una prueba piloto cualitativa con un paciente real de diálisis peritoneal domiciliaria, utilizando el protocolo de "pensamiento en voz alta" (think-aloud protocol) basado en tareas reales del dominio clínico. 

Esta prueba permitió validar las decisiones arquitectónicas de UX y descubrir oportunidades de mejora inmediatas antes del despliegue en producción.

### 1. Desempeño en las Tareas Simuladas

A continuación se resumen los resultados de la observación pasiva mientras el usuario completaba las tareas fundamentales:

| Tarea | Descripción de la prueba | Resultado observado |
|-------|-------------------------|---------------------|
| **T-01** | Carga de recambios diurnos | **Éxito fluido.** El paciente registró cambios fácilmente, y demostró poder editarlos y eliminarlos de forma segura e intuitiva. Pudo detectar y corregir errores de concentración. |
| **T-02** | Carga de recambio nocturno (Madrugada) | **Fricción superada.** Originalmente la automatización de la jornada clínica lo confundía. Tras rediseñar el flujo ("Inversión de Paradigma" donde el usuario mantiene el control de la fecha), logró guardarlo, aunque la advertencia visual no fue leída. |
| **T-03** | Carga asincrónica (Recambio antiguo) | **Con dificultad leve.** El usuario intentó buscar un botón de carga en el Historial. Finalmente comprendió que debía usar el botón "+" principal y retroceder la fecha manualmente. Una vez hecho, comprobó el éxito en el Historial correctamente. |
| **T-04** | Buscar recambios previos | **Éxito.** Pudo encontrar información pasada navegando a la pantalla de Historial sin complicaciones. |
| **T-05** | Generar Reporte Mensual | **Éxito veloz.** La generación del reporte (PDF) se realizó de manera rápida y sin fricciones. |

### 2. Hallazgos Heurísticos y Oportunidades de Mejora

A partir de los errores y confusiones observadas, se documentan las heurísticas violadas y sus recomendaciones de mejora bajo el estándar propuesto:

| # | Heurística violada | Componente | Descripción del problema | Severidad | Recomendación implementada/sugerida |
|---|-------------------|------------|--------------------------|-----------|---------------|
| U-01 | H-02 (Correspondencia con el mundo real) | Registro nocturno | El sistema automatizaba el avance al "día siguiente", pero mentalmente el paciente asocia el recambio de la madrugada a su "jornada clínica anterior". | 3 - Mayor | Se implementó la "Inversión de Paradigma": la app sigue la costumbre del paciente en lugar de automatizarlo de forma estricta. |
| U-02 | H-01 (Visibilidad del estado del sistema) | Banner de advertencia nocturna | El paciente logró guardar el registro, pero ignoró/no leyó el cartel de advertencia de recambio nocturno. | 2 - Moderado | Aumentar el contraste del banner o usar iconografía más llamativa para evitar malinterpretaciones clínicas. |
| U-03 | H-07 (Flexibilidad y eficiencia de uso) | Carga de recambio viejo | Le costó deducir que debía usar el botón "+" de "Hoy" y cambiar la fecha para registrar datos pasados. | 2 - Moderado | Evaluar agregar un botón secundario de "Agregar recambio a este día" directamente en la vista del Historial. |
| U-04 | H-03 (Control y libertad del usuario) | Pantalla de Login | El paciente no puede verificar si escribió correctamente su clave por falta del botón de revelar contraseña. | 1 - Menor | Agregar un ícono "👁️" (`obscureText` toggle) en el input de la contraseña. |
| U-05 | H-10 (Ayuda y documentación) | Textos de la interfaz | Cierta terminología como "Recambio" o "Cálculo de UF" generó dudas iniciales de comprensión. | 1 - Menor | Inyectar *tooltips* o un glosario breve ("?") que aclare qué significan los términos técnicos en la app. |

### 3. Entrevista Post-Prueba y Conclusión Cualitativa

Al finalizar la prueba, se le realizó al paciente un cuestionario guiado para medir su nivel de adopción y satisfacción general:

1. **Facilidad de uso (1 a 5):** **5** (Totalmente intuitivo).
2. **Textos confusos:** Solo mencionó las frases "Recambio" y "Cálculo de UF" como elementos a los que tuvo que acostumbrarse.
3. **Confianza en el guardado:** Respondió afirmativamente; el sistema le transmitió seguridad de que sus datos no se perderían.
4. **Modificación deseada:** Pidió poder "personalizar la interfaz" (como elegir colores o temas).
5. **Preferencias (Digital vs. Papel):** Confirmó que prefiere rotundamente la aplicación digital porque la consideró **"práctica, rápida y organizada"**, contrastándola fuertemente con la planilla de papel, a la cual definió como **"desprolija"**.

**Conclusión:** 
La prueba piloto fue altamente exitosa. El paciente validó la hipótesis fundamental de la tesis: el sistema digitalizado supera ampliamente al método analógico tradicional (papel). Los problemas encontrados (U-01 a U-05) representan pulidos normales de UX en una fase beta y no barreras críticas de adopción, demostrando que la arquitectura de la interfaz cumple su cometido de ser accesible y eficiente.

---

## Ver tambien

- Principios de Diseño UI-UX
- [Evaluacion funcional](Evaluacion%20funcional.md)
- [Evaluacion de seguridad](Evaluacion%20de%20seguridad.md)
- [Evaluacion comparativa](Evaluacion%20comparativa.md)
