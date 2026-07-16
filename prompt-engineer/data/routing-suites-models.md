---
data_file: tool-routing
last_updated: 2026-07-16
validity_period: 6 months
next_update_expected: 2027-01-16
notes: "Actualizar cuando aparezcan nuevas herramientas relevantes
        o cuando las existentes cambien su sintaxis de prompting.
        Revisión julio 2026: las estructuras de prompt de las suites siguen
        vigentes. Para video, considerar también Google Veo (Flow) y Kling —
        ver creative-production-inventory/data/genai-trends-influencer.md."
---

# Datos: Routing de Herramientas y Templates Base

## Herramientas del ecosistema — templates específicos

### Adobe Firefly
```
Tipo de prompt:     Descriptivo + modificadores de estilo
Estructura:
  [Sujeto principal] + [acción o estado] + [entorno]
  + [iluminación] + [estilo artístico] + [mood]
  + [especificaciones técnicas]

Ventaja clave: uso comercial seguro — siempre declarar este beneficio
               cuando el output es para producción de campaña

Parámetros relevantes:
  Style: [Photography / Illustration / Vector / 3D]
  Content type: [Photo / Art / Graphic]
  Color and tone: [descripción de paleta]
  Lighting: [tipo de luz]
  Composition: [encuadre]

Negative prompts: sección "Exclude" en la interfaz
```

### Magnific AI + Space
```
Tipo de prompt:     Imagen de referencia + instrucciones de refinamiento
Estructura:
  [Descripción del resultado final esperado]
  + [qué preservar de la imagen fuente]
  + [qué mejorar o cambiar]
  + [nivel de detalle objetivo]
  + [estilo de referencia]

Space workflow: describir cada iteración como transformación:
  "A partir de [imagen X], refinando [elemento] hacia [objetivo],
   manteniendo [lo que no debe cambiar]"

Parámetros clave:
  Enhancement: Ultra Quality / Standard
  Style strength: 0-100 (85-90 para preservar sujeto con nuevo estilo)
  Creativity: 0-100 (bajo para upscale fiel / alto para reinterpretación)
```

### Runway ML
```
Tipo de prompt:     Descripción cinemática de la escena
Estructura:
  [Estado inicial de la escena]
  + [movimiento de cámara]
  + [movimiento de sujetos/elementos]
  + [transición temporal]
  + [mood visual y de iluminación]

Comandos de cámara para Runway:
  "slow dolly in" / "steady static shot" / "gentle handheld"
  "aerial descent" / "rack focus from [A] to [B]"

Para motion brush:
  Describir zona de movimiento + tipo de movimiento separadamente

Parámetros:
  Duration: [X] seconds (máximo 16s por generación)
  Aspect ratio: 16:9 / 9:16 / 1:1
  Camera motion preset: si aplica
```

### Pika Labs
```
Tipo de prompt:     Escena + movimiento específico
Estructura:
  [Descripción de la escena base]
  + [qué elemento se mueve]
  + [cómo se mueve]
  + [velocidad y suavidad del movimiento]

Para animación de imagen estática:
  "Starting from [descripción], animate [elemento] with [tipo de movimiento].
   Camera [movimiento de cámara]. [Duración]. [Mood]."
```

### Udio / Suno
```
Tipo de prompt:     Mood + género + instrumentación + uso
Estructura:
  [Mood emocional] + [género o referencia de estilo]
  + [instrumentación principal] + [tempo descriptor]
  + [vocales: sí/no, tipo si sí] + [duración]
  + [uso declarado: ad / brand / social]

Ejemplo:
  "Cinematic tension building into quiet resolution.
   Modern orchestral with sparse piano and low strings.
   No vocals. 45 seconds. Brand film underscore."

Para sound logos (2-4s):
  "Brand sonic identity. [adjetivos de la marca].
   Single distinctive musical phrase. [instrumento protagonista].
   Fade in [Xs], hold [Xs], fade out [Xs]."
```

### Figma AI + plugins
```
Para Magician / UX Pilot:
  Describir el componente en términos de función + contenido + estado
  "A [tipo de componente] that [función].
   Contains: [lista de elementos].
   State: [default/hover/active/disabled].
   Style: [sistema de diseño de referencia]."

Para v0.dev / Bolt.new:
  Describir en lenguaje natural de producto, no de código
  "Build a [tipo de componente/página] that [función principal].
   Users should be able to [acción 1], [acción 2].
   Stack: [React/Next/HTML]. Style: [Tailwind / especificación].
   Include: [elementos obligatorios]. Exclude: [lo que no debe estar]."
```

---
data_file: reasoning-models
last_updated: 2026-07-16
validity_period: 2 months
next_update_expected: 2026-09-16
notes: "ACTUALIZAR CON FRECUENCIA. Los modelos nativamente razonadores
        se actualizan y lanzan constantemente. Esta lista puede quedar
        desactualizada en semanas. Verificar antes de usar."
agent_instruction: >
  AL LEER ESTE ARCHIVO: comparar next_update_expected contra la fecha actual.
  Si la fecha actual supera next_update_expected, alertar al usuario que la
  lista de modelos razonadores puede estar desactualizada antes de aplicar
  la regla de no-CoT.
---

# Datos: Modelos Nativamente Razonadores (julio 2026)

## Cambio estructural del mercado

```
Desde 2025 el razonamiento nativo dejó de ser una excepción: todas las
familias frontier actuales integran thinking interno de fábrica.
La regla práctica se invirtió — hoy lo excepcional es el modelo que
SÍ necesita Chain of Thought explícito.
```

## Modelos que NO deben recibir Chain of Thought explícito

```
OpenAI:
  Familia GPT-5.x: GPT-5.6 (Sol / Terra / Luna), GPT-5.5
  Serie o legada: o3, o4-mini
  → Razonamiento nativo integrado. CoT explícito degrada el output.

Anthropic:
  Claude Fable 5, Claude Opus 4.8, Claude Sonnet 5
  → Todos con extended thinking nativo.

Google:
  Gemini 3.5 Pro (con Deep Think), Gemini 3.5 Flash,
  Gemini 3.1 Pro, Gemini 2.5 Pro/Flash (con thinking)
  → Cuando el modo thinking está activo.

DeepSeek:
  DeepSeek V4, V3.2, y la línea R1
  → Razonadores nativos, abiertos (open-weight).

Otros open-weight razonadores:
  Qwen 3.5/3.7 (modo thinking), Kimi K2.6, GLM 5.2,
  MiniMax M3, gpt-oss 120B
  → Cuando el modo thinking está activo.

Fuente: OpenAI (lanzamiento GPT-5.6, 9 julio 2026), leaderboards
        llm-stats.com y fmrt.ai (julio 2026).
```

## Modelos estándar que SÍ se benefician de CoT

```
Modelos legados sin thinking nativo:
  OpenAI:  GPT-4o, GPT-4-turbo, GPT-4.1 (sin razonamiento)
  Google:  Gemini 1.5 Pro/Flash
  Meta:    Llama 3.x y 4.x (sin modo thinking)
  Mistral: Mistral Large, Mixtral

Modelos pequeños o destilados en general
  → El scaffolding de razonamiento sigue mejorando su output.
```

## Regla de aplicación

```
Si la herramienta destino es un modelo razonador nativo:
  → NUNCA agregar "piensa paso a paso" / "think step by step" /
    "reason through this" / "show your reasoning"
  → Dar el prompt directo, conciso, sin scaffolding de razonamiento

Si hay duda sobre si un modelo es razonador:
  → Preguntar al usuario o tratar como modelo estándar (CoT sí)
  → Es más seguro agregar CoT de más que quitarlo de menos
```
