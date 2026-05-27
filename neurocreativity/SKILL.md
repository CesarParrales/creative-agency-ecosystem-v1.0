---
name: neurocreativity
version: 1.0.0
description: >
  Creatividad publicitaria y de marketing reforzada por neurociencia del consumidor. Usar SIEMPRE cuando el usuario necesite: generar ideas de campaña, desarrollar conceptos creativos, evaluar si una idea tiene potencial emocional real, aplicar técnicas de ideación que rompan el pensamiento típico, conectar un insight con ejecuciones creativas, o cuando diga "necesito una idea", "dame conceptos creativos", "¿esta idea funciona?", "ayúdame con el concepto", "quiero algo que impacte", "cómo activa esto al consumidor". Esta skill combina tres cuerpos de conocimiento: neurociencia del consumidor (cómo procesa el cerebro la publicidad), psicología de la creatividad (cómo generar ideas no obvias), y técnicas anticonvencionales de ideación (cómo salir del colapso hacia lo típico).
---

# Neurocreativity — Creatividad Publicitaria con Base Neurocientífica

La diferencia entre una idea que se recuerda y una que se ignora no es estética. Es neurológica. Este skill integra lo que la ciencia sabe sobre cómo el cerebro procesa, retiene, y responde emocionalmente a la comunicación publicitaria, con un proceso estructurado de generación y evaluación de ideas.

---

## Fundamento científico (no decorativo)

### Por qué el cerebro importa en publicidad

La investigación de neuromarketing con fMRI, EEG y eye-tracking ha establecido consistentemente:

- **95% de las decisiones de compra son subconscientes** (Zaltman, 2003). Las encuestas capturan la racionalización posterior, no la decisión real.
- **La emoción precede y habilita la atención**. El cerebro primitivo (amígdala, sistema límbico) procesa el estímulo emocional antes de que la corteza prefrontal lo analice. Si no hay activación emocional, no hay atención sostenida.
- **La memoria de largo plazo requiere carga emocional**. El hipocampo consolida mejor los recuerdos cuando hay activación de la amígdala. Una campaña racional sin emoción no se recuerda (Zaltman, 2003; estudios de EEG aplicado).
- **Los picos emocionales tempranos + narrativa sostenida predicen el éxito del anuncio** (Chan et al., Journal of Marketing Research, 2024). No hot-spots aislados. El flujo temporal importa más que el momento individual.
- **Scarcity cues activan el sistema dopaminérgico** y aumentan engagement 30% (Neurons Inc. / estudios de neuromarketing aplicado). El urgente y lo escaso disparan el circuito de recompensa.
- **El typicality bias** hace que los modelos de IA (y los creadores humanos) tiendan hacia lo más estadísticamente probable. La diversidad creativa está ahí, enterrada. El Verbalized Sampling (Stanford, 2025) la desentierra pidiendo explícitamente opciones raras.

---

## Arquitectura del skill

| Módulo | Archivo | Cuándo cargar |
|--------|---------|---------------|
| Mapa neurológico de la audiencia | `references/01-neuro-audience.md` | Antes de generar cualquier idea |
| Ideación anti-típica (divergente) | `references/02-divergent-neuro.md` | Generación de ideas |
| Evaluación neurocreativa | `references/03-evaluation.md` | Filtrar y seleccionar |
| Del concepto a la ejecución | `references/04-execution.md` | Traducir idea en piezas |
| Técnicas avanzadas | `references/05-advanced.md` | Profundizar o desbloquear |

---

## Protocolo de activación

### Paso 0 — Leer lo que ya existe

Verificar si hay un brief, insight, o contexto previo:
- ¿Viene de la skill `advertising-insight`? → Cargar el insight ya construido.
- ¿Solo hay un producto/servicio? → Ir al Paso 1.
- ¿Hay un brief parcial? → Identificar qué falta antes de generar.

### Paso 1 — Mapa neurológico de la audiencia

Antes de generar ideas, mapear cómo procesa este consumidor específico:

```
¿Cuál es el estado emocional del consumidor en el momento de contacto?
  (¿Está buscando activamente? ¿Fue interrumpido? ¿Está en modo ocio?)

¿Qué sistema activa este producto?
  Sistema de recompensa (dopamina): novedad, escasez, logro
  Sistema de amenaza (amígdala): miedo, pérdida, exclusión
  Sistema de pertenencia (oxitocina): comunidad, familia, amor
  Sistema de identidad (corteza prefrontal): quien SOY vs. quien QUIERO ser

¿Cuál es la tensión emocional central? (del advertising-insight skill)

¿Qué nivel de procesamiento requiere la idea?
  Sistema 1 (automático, emocional, rápido) — para FMCG, impulso
  Sistema 2 (deliberado, racional, lento) — para alto involucramiento
```

### Paso 2 — Generación anti-típica

Cargar `references/02-divergent-neuro.md`. Usar el Verbalized Sampling:

**Instrucción de generación:**
```
Para [insight/tensión identificada], generar 5 direcciones creativas
con etiqueta de probabilidad:

COMÚN (alta probabilidad): Lo que la mayoría de marcas haría
POCO COMÚN (media probabilidad): Una vuelta inesperada pero relacionada
RARA (baja probabilidad): La conexión que nadie ha hecho
MUY RARA (improbable): La idea que incomoda o sorprende
EXTREMA (casi impensable): El territorio que parece imposible

Evaluar cada una brevemente. La "rara" suele ser el punto de partida de lo memorable.
```

### Paso 3 — Evaluación neurocreativa

Cargar `references/03-evaluation.md`. Cada idea pasa por los 4 filtros neurológicos:

```
1. ATENCIÓN: ¿Interrumpe el patrón esperado? (El cerebro ignora lo predecible)
2. EMOCIÓN: ¿Activa un sistema emocional real? ¿Cuál?
3. MEMORIA: ¿Tiene un gancho mnemónico? ¿Se puede contar en una oración?
4. ACCIÓN: ¿Mueve hacia un comportamiento? (compra / compartir / recordar)
```

### Paso 4 — Desarrollo y ejecución

Con la idea seleccionada, cargar `references/04-execution.md` para:
- Traducir a formatos específicos (TV, social, OOH, experiencial, digital)
- Mantener la carga emocional en cada adaptación
- Definir el arco narrativo (pico emocional temprano → narrativa sostenida)

---

## Principios de no-complacencia

```
❌ No generar solo lo obvio porque "es lo más seguro"
❌ No evaluar ideas basándose en si "se puede hacer" antes de si "vale la pena hacer"
❌ No confundir impacto con ruido. Una idea puede ser disruptiva y silenciosa.
❌ No aplicar la misma fórmula emocional a todas las categorías
   (el miedo funciona en seguros, destruye en lujo)
❌ No ignorar el contexto cultural — lo que activa el sistema límbico varía por mercado
```
