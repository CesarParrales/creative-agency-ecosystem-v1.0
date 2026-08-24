---
data_file: tool-routing
last_updated: 2025-05-26
validity_period: 6 months
next_update_expected: 2025-11-26
notes: "Actualizar cuando aparezcan nuevas herramientas relevantes
        o cuando las existentes cambien su sintaxis de prompting."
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
last_updated: 2025-05-26
validity_period: 2 months
next_update_expected: 2025-07-26
notes: "ACTUALIZAR CON FRECUENCIA. Los modelos nativamente razonadores
        se actualizan y lanzan constantemente. Esta lista puede quedar
        desactualizada en semanas. Verificar antes de usar."
agent_instruction: >
  AL LEER ESTE ARCHIVO: comparar next_update_expected contra la fecha actual.
  Si la fecha actual supera next_update_expected, alertar al usuario que la
  lista de modelos razonadores puede estar desactualizada antes de aplicar
  la regla de no-CoT.
---

# Datos: Modelos Nativamente Razonadores (mayo 2025)

## Modelos que NO deben recibir Chain of Thought explícito

```
OpenAI:
  o3, o3-mini, o4-mini, o1, o1-mini, o1-preview
  → Tienen thinking interno. CoT explícito degrada el output.

Anthropic:
  Claude 3.7 Sonnet (modo extended thinking activado)
  → Solo cuando el usuario activa explícitamente extended thinking.
  → Claude en modo normal SÍ se beneficia de CoT.

Google:
  Gemini 2.5 Flash Thinking
  Gemini 2.5 Pro (con thinking activado)
  → Cuando el modo thinking está activo.

DeepSeek:
  DeepSeek-R1 y variantes (R1-Zero, R1-Distill)
  → Siempre. Son modelos razonadores nativos.

Qwen:
  Qwen3 (modo thinking)
  QwQ-32B
  → Cuando el modo thinking está activo.
```

## Modelos estándar que SÍ se benefician de CoT

```
Anthropic:   Claude 3.5 Sonnet, Claude 3 Opus, Claude 3 Haiku
             Claude Sonnet 4 (sin extended thinking)
OpenAI:      GPT-4o, GPT-4-turbo, GPT-3.5-turbo
Google:      Gemini 1.5 Pro/Flash (sin thinking)
Meta:        Llama 3.x (todos)
Mistral:     Mistral Large, Mixtral (todos)
```

### Taste Skill / frontend-taste (Cursor, Claude Code, Codex, v0)
```
Tipo de prompt:     Brief de diseño + restricciones de marca + referencias visuales
Estructura:
  Design Read (una línea): tipo de página, audiencia, vibe, sistema, dials
  + Contexto de marca (paleta, tipografía, emoción del concepto)
  + Secciones requeridas del brief web
  + Anti-referencias explícitas ("no purple AI gradient", "no Inter default")
  + CTA y objetivo de conversión

Activación en ecosistema:
  1. Cargar frontend-taste/SKILL.md (adaptador)
  2. Instalar upstream si falta: design-taste-frontend --full-depth
  3. Variantes: redesign-existing-projects, image-to-code, gpt-tasteskill

Variantes imagegen (solo mockup, sin código):
  imagegen-frontend-web / imagegen-frontend-mobile / brandkit
  → Coordinar con prompt-engineer en modo ecosistema

Parámetros clave (dials upstream):
  DESIGN_VARIANCE: 1-10 (simetría vs. caos)
  MOTION_INTENSITY: 1-10 (estático vs. cinemático)
  VISUAL_DENSITY: 1-10 (gallery vs. cockpit)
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
