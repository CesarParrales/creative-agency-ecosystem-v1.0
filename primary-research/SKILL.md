---
name: primary-research
version: 1.0.0
description: >
  Diseño y análisis de investigación primaria de mercado. Cubre: diseño de
  encuestas cuantitativas, guías de entrevistas en profundidad, moderación
  de focus groups, análisis de resultados cualitativos y cuantitativos, y
  síntesis de hallazgos en insights accionables. Usar cuando el cliente
  necesite: entender a su consumidor más allá de los datos secundarios,
  validar un posicionamiento antes de invertir, explorar percepciones de
  marca, o identificar barreras de compra que las métricas no revelan.
  Complementa a market-intelligence (que trabaja con datos secundarios)
  y alimenta a advertising-insight y brand-strategy con verdades del consumidor
  obtenidas directamente.
---

# Primary Research — Investigación Primaria de Mercado

Los datos secundarios dicen lo que pasó.
La investigación primaria dice por qué pasó
y qué está pensando el consumidor que todavía no se refleja en los datos.

---

## Arquitectura

```
LÓGICA (references/)
  00-research-design.md      ← Cuándo y qué tipo de investigación
  01-surveys.md              ← Diseño y análisis de encuestas cuantitativas
  02-depth-interviews.md     ← Guías de entrevistas en profundidad
  03-focus-groups.md         ← Diseño y moderación de focus groups
  04-analysis-synthesis.md   ← Análisis de resultados e insights accionables

DATOS (data/)
  question-banks.md          ← Banco de preguntas validadas por objetivo
```

---

## Posición en el ecosistema

```
primary-research produce → brand-strategy consume
  (Quién es realmente el consumidor — no quién creemos que es)

primary-research produce → advertising-insight consume
  (Las tensiones y verdades en palabras del propio consumidor)

primary-research valida → neurocreativity
  (El concepto resuena antes de invertir en producción)

primary-research complementa → market-intelligence
  (Los datos secundarios describen. La investigación primaria explica.)
```

---

## Módulo 00 · Diseño de la Investigación

### Cuándo invertir en investigación primaria

```
VALE LA PENA CUANDO:
  □ La decisión que depende de los hallazgos tiene un costo alto de error
  □ No hay datos secundarios confiables para este mercado o segmento
  □ Los datos existentes son contradictorios o no explican el comportamiento
  □ Se va a lanzar algo nuevo sin precedente en el mercado
  □ El posicionamiento propuesto es poco convencional y necesita validación

NO VALE LA PENA CUANDO:
  □ Los datos secundarios ya responden la pregunta
  □ La decisión ya está tomada y la investigación sería post-justificación
  □ El presupuesto no permite hacerla con rigor mínimo
    (una investigación mal diseñada produce conclusiones erróneas
     con la apariencia de verdad — peor que no investigar)
  □ No hay tiempo de incorporar los hallazgos en la decisión

REGLA DE ORO:
  Definir la decisión que se va a tomar con base en los hallazgos
  ANTES de diseñar la investigación.
  "¿Qué tendría que decirme la investigación para cambiar la dirección?"
  Si no hay respuesta a esa pregunta: la investigación no tiene propósito.
```

### Cuantitativo vs. cualitativo

```
CUANTITATIVO (encuestas):
  Responde: ¿Cuántos? ¿Con qué frecuencia? ¿Qué porcentaje?
  Requiere: muestra representativa (mínimo 300 para significancia básica)
  Produce: datos estadísticos, tendencias, segmentaciones
  No responde: por qué, qué significa, cómo se siente

CUALITATIVO (entrevistas, focus groups):
  Responde: ¿Por qué? ¿Qué significa? ¿Cómo se siente?
  Requiere: muestras pequeñas pero bien seleccionadas (8-20 personas)
  Produce: insights profundos, lenguaje del consumidor, hipótesis
  No responde: qué tan generalizable es, porcentajes confiables

EL ERROR MÁS FRECUENTE:
  Usar una muestra cualitativa (10 entrevistas) para sacar conclusiones
  cuantitativas ("el 70% de los consumidores piensa que...")
  → Las entrevistas cualitativas no se cuantifican

ENFOQUE MIXTO (recomendado cuando el presupuesto lo permite):
  Cualitativo primero → generar hipótesis y entender el territorio
  Cuantitativo después → validar las hipótesis a escala
```

---

## Módulo 01 · Diseño de Encuestas

### Principios de diseño

```
LA PREGUNTA MÁS IMPORTANTE ANTES DE DISEÑAR:
  "¿Qué decisión vamos a tomar con este dato?"
  Si no hay decisión detrás de la pregunta: no incluirla.

ORDEN DE LAS PREGUNTAS:
  1. Preguntas de screening (calificar al respondente)
  2. Preguntas de comportamiento actual (qué hacen hoy)
  3. Preguntas de actitud y percepción (qué piensan y sienten)
  4. Preguntas de evaluación (sobre la marca o el concepto)
  5. Preguntas demográficas (al final — no al principio)

REGLAS DE REDACCIÓN:
  □ Una sola idea por pregunta
    Malo:  "¿Qué tan satisfecho estás con la calidad y el precio?"
    Bueno: Dos preguntas separadas
  □ Sin lenguaje técnico o de marketing
    Malo:  "¿Cuál es tu top of mind en la categoría de neumáticos?"
    Bueno: "Cuando piensas en comprar llantas, ¿qué marcas te vienen a la mente?"
  □ Sin preguntas que induzcan la respuesta (leading questions)
    Malo:  "¿No crees que las llantas de calidad son importantes para la seguridad?"
    Bueno: "¿Qué factores consideras al elegir llantas para tu auto?"
  □ Escalas consistentes (no mezclar escalas de 5 y 10 puntos)

LONGITUD MÁXIMA:
  Online: 10-15 minutos (abandono alto después de 15)
  Presencial: hasta 30 minutos con incentivo
  Móvil: 5-8 minutos máximo
```

### Tipos de preguntas y cuándo usarlas

```
SELECCIÓN ÚNICA (una sola respuesta correcta):
  Para comportamientos: "¿Con qué frecuencia cambias las llantas de tu auto?"
  Para preferencias: "¿Cuál de estas marcas preferirías?"

SELECCIÓN MÚLTIPLE:
  Para conocimiento: "¿Cuáles de estas marcas de llantas conoces?"
  Para influencias: "¿Qué factores influyeron en tu última compra?"

ESCALA DE LIKERT (1-5 o 1-7):
  Para actitudes: "¿Qué tan de acuerdo estás con...?"
  Para satisfacción: "¿Qué tan satisfecho estás con...?"
  Incluir siempre la opción neutral y la de "no aplica"

NET PROMOTER SCORE (0-10):
  "¿Qué tan probable es que recomiendes [marca] a un amigo o colega?"
  NPS = % Promotores (9-10) - % Detractores (0-6)

PREGUNTA ABIERTA:
  Solo cuando la respuesta no se puede anticipar.
  Máximo 1-2 preguntas abiertas por encuesta.
  "¿Hay algo más que quisieras compartirnos sobre tu experiencia?"
```

---

## Módulo 02 · Entrevistas en Profundidad

### Por qué las entrevistas son insustituibles

```
Las encuestas miden lo que la gente dice que hace.
Las entrevistas revelan lo que la gente realmente hace y por qué.

La diferencia:
  Encuesta: "¿Qué tan importante es la seguridad al elegir llantas?"
  Respuesta típica: "Muy importante" (todo el mundo dice esto)

  Entrevista: "Cuéntame sobre la última vez que compraste llantas.
               ¿Qué pasó exactamente?"
  Respuesta real: "Honestamente, me fijé en el precio y en lo que
                  me dijo el del taller. No sabía mucho de marcas."
  → El consumidor no compra por seguridad — compra por precio y recomendación.
    Ese insight transforma la estrategia.
```

### Guía de entrevista en profundidad

```
DURACIÓN: 45-60 minutos por persona
PERSONAS: 8-15 para saturación teórica (cuando los hallazgos se repiten)
PERFIL: definir exactamente quién se entrevista — el ICP del brief

ESTRUCTURA DE LA GUÍA:

BLOQUE 1 — CALENTAMIENTO (5-10 min):
  Preguntas sobre el contexto de vida del entrevistado
  relacionadas con la categoría pero sin nombrar la marca todavía.
  "Cuéntame sobre tu día típico..."
  "¿Cómo usas tu auto en el día a día?"

BLOQUE 2 — COMPORTAMIENTO ACTUAL (15 min):
  Preguntas sobre lo que hacen hoy — no lo que creen que harían.
  Técnica: "Cuéntame sobre la última vez que..." (comportamiento pasado)
  No: "¿Qué harías si...?" (hipotético — poco confiable)

BLOQUE 3 — TENSIONES Y FRUSTRACIONES (15 min):
  "¿Qué es lo más frustrante de [la categoría]?"
  "¿Cuándo fue la última vez que algo no cumplió tus expectativas? Cuéntame."
  "¿Hay algo que siempre quisiste que [la categoría] te diera y no lo encuentra?"

BLOQUE 4 — PERCEPCIÓN DE MARCA (10 min):
  Introducir la marca / concepto a evaluar.
  "¿Has escuchado de [marca]? ¿Qué sabes de ella?"
  "Si esta marca fuera una persona, ¿cómo la describirías?"

BLOQUE 5 — CIERRE (5 min):
  "¿Hay algo sobre [tema] que no te haya preguntado y que creas que
   debería saber?"
  → Siempre hacer esta pregunta — a veces aquí está el mejor insight.

REGLAS DE MODERACIÓN:
  □ Escuchar más de lo que se habla (70/30)
  □ Nunca juzgar ni validar respuestas ("qué interesante", no "exacto")
  □ Preguntar "¿por qué?" o "¿puedes contarme más?" cuando hay riqueza
  □ Grabar con consentimiento (transcribir después)
  □ No saltar a la siguiente pregunta si hay hilo que explorar
```

---

## Módulo 03 · Focus Groups

```
CUÁNDO UN FOCUS GROUP ES ÚTIL:
  □ Explorar reacciones a un concepto creativo antes de producirlo
  □ Generar hipótesis sobre percepciones de marca para validar después
  □ Entender el lenguaje que usa la audiencia sobre la categoría
  □ Comparar reacciones de distintos segmentos simultáneamente

CUÁNDO NO USAR FOCUS GROUP:
  □ Para obtener datos estadísticos (8 personas no son representativas)
  □ Cuando el tema es sensible o privado (las personas no son honestas en grupo)
  □ Cuando los participantes son expertos que se inhiben entre sí
  □ Para tomar decisiones estratégicas definitivas

TAMAÑO ÓPTIMO: 6-8 participantes por grupo
  Menos de 5: poca dinámica de grupo
  Más de 9: el moderador pierde control, voces silenciadas

ESTRUCTURA TÍPICA (90 minutos):
  0-15 min:   Presentaciones y reglas del juego
  15-40 min:  Exploración del tema (sin el estímulo)
  40-70 min:  Presentación del estímulo (concepto, pieza creativa, etc.)
  70-85 min:  Reacciones al estímulo
  85-90 min:  Cierre y pregunta final abierta

LA DINÁMICA DE GRUPO — lo que cuida el moderador:
  □ El participante dominante: redirigir sin ofender
    "Gracias. Me gustaría escuchar qué piensan los demás."
  □ El participante silencioso: incluir directamente
    "[Nombre], ¿qué piensas tú al respecto?"
  □ El acuerdo fácil (groupthink): desafiar
    "¿Alguien tiene una perspectiva diferente?"
```

---

## Módulo 04 · Análisis y Síntesis

### De los datos a los insights

```
DATOS ≠ INSIGHTS

Dato: "El 67% de los encuestados dice que el precio es el factor
       más importante al comprar llantas"

Insight: "El consumidor declara que el precio es lo más importante
          pero en las entrevistas revela que compra lo que le recomienda
          el técnico del taller sin cuestionar. La influencia real está
          en el canal, no en el precio."

El insight contradice lo que el dato superficial sugeriría.
Solo la combinación cuantitativo + cualitativo lo revela.

PROCESO DE SÍNTESIS:

PASO 1 — Transcribir / ordenar los datos:
  Transcripciones de entrevistas, datos de encuestas ordenados.

PASO 2 — Codificación de hallazgos:
  Identificar patrones repetitivos en respuestas cualitativas.
  Agrupar bajo temas emergentes (no imponer temas previos).

PASO 3 — Cuantificar lo cualitativo con cautela:
  "La mayoría de los entrevistados mencionó X" → válido si > 70%
  "El 60% de los entrevistados..." → NO válido con 10 personas

PASO 4 — Triangulación:
  ¿Los datos cuantitativos confirman o contradicen lo cualitativo?
  La contradicción suele ser el hallazgo más valioso.

PASO 5 — Síntesis en insights accionables:
  Cada insight debe responder:
  → ¿Qué aprendimos? (el hallazgo)
  → ¿Por qué importa? (la implicación estratégica)
  → ¿Qué hacemos con esto? (la acción recomendada)
```

### Formato del reporte de investigación

```markdown
## REPORTE DE INVESTIGACIÓN — [Proyecto] · [Fecha]

### Objetivos de la investigación
[Las preguntas que se buscaba responder]

### Metodología
[Quiénes fueron entrevistados/encuestados, cómo, cuándo]

### Hallazgos principales

#### Hallazgo 1: [Título del hallazgo]
Evidencia: [datos o cita que lo sustenta]
Implicación: [qué significa para la estrategia]
Acción recomendada: [qué hacer con esto]

#### Hallazgo 2: [...]

### Lo que nos sorprendió
[Los hallazgos inesperados — frecuentemente los más valiosos]

### Lo que no pudimos responder
[Preguntas que quedaron abiertas — honestidad epistémica]

### Próximos pasos sugeridos
[Qué investigación adicional o qué decisiones habilitan estos hallazgos]
```
