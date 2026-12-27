# Protocolo de Evaluación de Usabilidad (Piloto)

Dado que cuentas con **un solo paciente real**, el enfoque metodológico más sólido para una tesis de licenciatura es tratar esto como un **"Estudio de Caso Cualitativo / Prueba Piloto de Usabilidad"**. En computación aplicada a la salud, probar con un paciente real aporta un inmenso valor cualitativo que ninguna prueba simulada puede igualar.

Sigue este paso a paso durante la sesión.

---

## 1. Preparación (Antes de que llegue el paciente)
- **Dispositivo:** Ten la aplicación instalada y corriendo fluidamente en un teléfono (preferentemente el del propio paciente, o uno tuyo similar al que él usa a diario).
- **Entorno:** Busca un lugar tranquilo, similar a donde haría su diálisis (su casa o una sala de espera silenciosa).
- **Materiales:** Ten a mano papel y lápiz, o la grabadora de voz del celular (solo para grabar audio de sus comentarios, no video, por privacidad).
- **Cuenta:** Crea una cuenta de prueba especial para él (ej. `paciente_piloto@test.com`) para que no ensucie sus datos reales, o permítele usar sus datos reales si él lo prefiere (bajo consentimiento).

---

## 2. Introducción y Consentimiento (5 minutos)
Dile exactamente esto (puedes adaptarlo a tus palabras):
> *"Hola. Estoy probando una aplicación que diseñé para reemplazar la planilla de papel de la diálisis. Quiero pedirte que intentes usarla. **No te estoy evaluando a ti, estoy evaluando a la aplicación.** Si algo es confuso o difícil, es culpa de mi diseño, no tuya. Por favor, sé 100% sincero, la crítica me ayuda a mejorarla."*

- **Instrucción clave (Pensar en voz alta):** Pídele que hable mientras usa la app. *"Mientras la uses, cuéntame qué estás pensando o qué intentas hacer. Por ejemplo: 'ahora busco el botón de guardar' o 'este color me confunde'"*.

---

## 3. Ejecución de Tareas (15 - 20 minutos)
No le expliques cómo usar la app. Solo dale el celular en la pantalla de inicio (Home) y pídele que complete estas tareas una por una. 
**Tu rol:** Observar en silencio. Si se traba por más de 1 minuto, dale una pista, pero anótalo como un "Error / Necesitó ayuda".

| # | Consigna que le darás al paciente | Qué debes medir / observar en silencio |
|---|-----------------------------------|----------------------------------------|
| **T1** | *"Imagina que son las 15:00 horas y acabas de terminar un recambio diurno. Por favor, regístralo. Fue una bolsa amarilla (1.5%), infundiste 2000ml y drenaste 2200ml."* | ¿Encontró el botón "+" fácil? ¿Pudo escribir los números sin problemas? ¿El teclado numérico le resultó cómodo? |
| **T2** | *"Ahora imagina que son las 02:00 AM, de madrugada, y haces tu último recambio antes de ir a dormir. Por favor, regístralo."* | ¿Entiende la Inversión de Paradigma (Jornada Clínica)? ¿Presta atención al banner ámbar? ¿Hace clic en el ícono de ayuda `?` si tiene dudas? |
| **T3** | *"Te diste cuenta de que te olvidaste de registrar un recambio que hiciste hace 3 días atrás al mediodía. Ingresa ese recambio y luego búscalo para verificar que esté guardado."* | ¿Entiende cómo cambiar la fecha en el formulario para registrar asincrónicamente? ¿Sabe navegar hacia atrás en el Home o usar la pestaña Historial para encontrarlo? |
| **T4** | *"Imagina que en el primer recambio de hoy te equivocaste y drenaste 2300ml. Por favor, búscalo y corrígelo."* | ¿Logró encontrar la forma de editar? ¿Le costó borrar y reescribir? |
| **T5** | *"Llegó fin de mes y necesitas enviarle tu reporte mensual al médico por WhatsApp. Genera el PDF."* | ¿Descubrió el botón de PDF? ¿Pudo compartirlo? |

---

## 4. Entrevista Post-Prueba (5 minutos)
Cuando termine, hazle estas 5 preguntas simples (Escala Likert + Abierta):

1. **Del 1 al 5 (donde 1 es muy difícil y 5 es muy fácil), ¿qué tan fácil fue registrar tu sesión?**
2. **¿Hubo algún texto, palabra o color que te resultara confuso?**
3. **¿Te dio confianza saber que tus datos quedaron guardados?**
4. **Si pudieras cambiarle UNA cosa a la aplicación, ¿qué sería?**
5. **¿Preferirías usar esto todos los días o volver a la planilla de papel? ¿Por qué?**

---

## 5. Cómo volcarlo a la Tesis (Análisis de Resultados)
Cuando termines, documentarás esto en tu tesis así:

*Se realizó una prueba piloto de usabilidad guiada por tareas con un paciente real de diálisis peritoneal domiciliaria, utilizando el protocolo de pensamiento en voz alta (think-aloud protocol). Esta técnica cualitativa permitió identificar barreras de adopción inmediatas...*

* **Métricas recolectadas:** Tiempo aproximado por tarea, tasa de éxito (lo logró / no lo logró) y necesidad de asistencia.
* **Problemas de usabilidad detectados (Heurísticas violadas):** (Aquí anotarás las cosas que le costaron. Ej: *"El texto del botón era muy chico (Viola H-08)"* o *"No entendió que el Partial se calculaba solo (Viola H-01)"*).
* **Conclusión cualitativa:** Se cita textualmente lo que dijo el paciente al compararlo con la planilla de papel.
