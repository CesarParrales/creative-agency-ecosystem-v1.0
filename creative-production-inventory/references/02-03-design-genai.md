# Módulo 02 · Verificación del Sistema de Diseño

## Propósito
Antes de especificar una sola pieza, confirmar qué existe y qué falta del sistema visual de la marca. Producir sin sistema de diseño es como construir una casa sin planos.

---

## 02.1 Inventario de assets de marca

Verificar disponibilidad antes de generar el inventario de producción:

```
IDENTIDAD BÁSICA
  □ Logo: versiones (horizontal, vertical, isotipo solo)
  □ Logo: formatos disponibles (SVG obligatorio, AI/EPS, PNG fondo transparente)
  □ Logo: versiones de color (color, blanco, negro, sobre fondo oscuro/claro)
  □ Paleta de colores: códigos HEX, RGB, CMYK, Pantone (si aplica)
  □ Tipografías: nombres, pesos, licencias de uso digital
  □ Iconografía: si existe, en qué formato

SISTEMA VISUAL DE CAMPAÑA
  □ ¿Existe un moodboard aprobado?
  □ ¿Hay referencias visuales confirmadas por el cliente?
  □ ¿Existe un KV de campaña previo o es nuevo desarrollo?
  □ ¿Hay un estilo fotográfico definido? (mood, paleta, tipo de encuadre)
  □ ¿Hay un patrón o elemento gráfico secundario de la campaña?

TONO VISUAL (si no está documentado, definir antes de producir)
  □ Estilo fotográfico: lifestyle / producto / editorial / documental / generativo
  □ Paleta de campaña: ¿usa la paleta de marca o una paleta específica?
  □ Tipografía de campaña: ¿la corporativa o una display específica?
  □ Tratamiento de imagen: limpio / con grano / alto contraste / desaturado / etc.

TEMPLATES EXISTENTES
  □ ¿Hay templates de presentación (PPT/Keynote) de la marca?
  □ ¿Hay templates de email ya construidos?
  □ ¿Hay un design system digital (Figma, Storybook)?
```

---

## 02.2 Estados del sistema de diseño y respuesta

```
ESTADO A — Sistema de diseño completo (brand guidelines + design tokens)
  → Continuar al inventario directamente.
  → Las piezas se especifican con referencia a las guidelines.

ESTADO B — Brand guidelines básicas (logo + paleta + tipografía)
  → Suficiente para empezar. Documentar qué falta para futuras campañas.
  → El equipo necesita construir el sistema visual de campaña antes del KV.

ESTADO C — Solo logo (sin sistema documentado)
  → 🚨 Alertar: antes de producir el inventario, el cliente/equipo debe
    definir el tono visual. Sin esto, cada pieza se verá diferente.
  → Recomendar: sesión de definición visual (moodboard + 3 referencias) antes
    de aprobar el inventario.

ESTADO D — Sin assets de marca disponibles
  → 🚨 Bloqueo. El inventario no puede generarse hasta tener al menos
    logo + paleta + tipografía en formatos editables.
  → Agregar al inventario: "Fase 0 — Preparación de assets de marca"
    como primera entrega antes de cualquier pieza de campaña.
```

---

## 02.3 Design tokens — qué son y por qué importan

Los design tokens son las variables del sistema visual: colores en código, tipografías con sus pesos y tamaños, espaciados, radios de borde, sombras. Para campañas con componentes digitales interactivos (web, app, email) son el puente entre el diseño y el desarrollo.

```
Si el cliente tiene design tokens:
  → El equipo de web/app puede implementar sin interpretar el diseño
  → Las inconsistencias entre plataformas se reducen drásticamente

Si el cliente NO tiene design tokens:
  → Agregar al inventario: "Definición de design tokens para campaña"
  → Herramientas: Figma Tokens, Style Dictionary, o simplemente
    un documento de especificaciones técnicas del diseño

Mínimo viable para una campaña:
  □ Colores: primario, secundario, accent, fondo, texto
  □ Tipografía: familia, tamaños por jerarquía (H1-H4, body, caption)
  □ Espaciado: escala de márgenes y padding (4px / 8px / 16px / 24px / 32px)
```

---

---

# Módulo 03 · Flujos de IA Generativa — Por Suite y Tipo de Producción

## Propósito
Definir qué suite usar para cada tipo de pieza y cómo construir los prompts. El foco es en entornos de trabajo unificados (suites), no en modelos individuales. Los modelos cambian. Las suites y sus flujos de trabajo son más estables.

---

## 03.1 Mapa de suites por disciplina

```
IMAGEN ESTÁTICA / GRÁFICA:
  Adobe Firefly (dentro de Photoshop/Illustrator/Express)
    → Uso comercial seguro (entrenado con contenido licenciado)
    → Ideal para: variaciones de producto, fondos, extensión de imagen,
      reemplazos de elementos, adaptaciones del KV
    → Flujo: generar variantes → seleccionar → afinar en Photoshop

  Magnific AI + Space
    → Ideal para: upscaling de alta calidad, refinamiento de detalles,
      variaciones de estilo a partir de una referencia, storyboards visuales
    → Flujo: imagen de referencia → upscale/estilizar → iterar en Space
    → Diferenciador: Space permite flujo de trabajo no lineal en el mismo entorno

  Canva AI (Magic Studio)
    → Ideal para: equipos sin diseñador dedicado, adaptaciones rápidas de KV,
      contenido de social media en volumen, templates personalizados
    → Flujo: brief en lenguaje natural → generación → edición directa en Canva

VIDEO / MOTION:
  Runway ML (Gen-3 y posteriores)
    → Uso: text-to-video, image-to-video, video-to-video, motion brush
    → Ideal para: prototipos de hero film, animación de elementos del KV,
      efectos visuales para motion design, adaptaciones de ratio
    → Flujo: referencia visual + prompt → generar → iterar clips → editar en timeline

  Pika Labs / Kling AI
    → Uso: video corto para social, animación de imágenes estáticas
    → Ideal para: reels de campaña, stories animadas, contenido reactivo
    → Diferenciador: más accesible que Runway, mejor para formatos de redes

  Adobe Premiere AI + After Effects AI
    → Uso: dentro del flujo existente de producción audiovisual
    → Auto-reencuadre, transcripción automática, eliminación de ruido,
      generación de variantes de color
    → Flujo: producción tradicional + capas de IA como acelerador

UI / UX / PROTOTIPOS:
  Figma + ecosystem de plugins AI
    (Magician, Automator, UX Pilot, Builder.io, Relume)
    → Uso: wireframes, system design, prototipos interactivos, 
      generación de componentes a partir de descripción
    → Flujo: brief de UX → generar estructura → refinar → prototipar

  v0.dev (Vercel) + Bolt.new
    → Uso: prototipos de web apps y micrositios en código real
    → Ideal para: validación rápida de concepto web antes de producción full
    → Output: código React/HTML funcional desde descripción en lenguaje natural

  frontend-taste + Taste Skill upstream (tasteskill.dev)
    → Uso: implementación frontend anti-slop con contexto de marca del ecosistema
    → Ideal para: landings de campaña, micrositios, redesign audit-first
    → Flujo: inventario/brief web → frontend-taste → install upstream si falta
    → Install: npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth
    → Ver: frontend-taste/SKILL.md

AUDIO / MÚSICA:
  Udio / Suno
    → Uso: música de campaña original, jingles, sound logos
    → Ideal para: presupuestos donde la música original sería muy costosa
    → Flujo: descripción del mood + referencia de estilo → generar → iterar
    → Importante: validar derechos de output antes de uso comercial

  Adobe Podcast AI (Enhance Speech)
    → Uso: mejora de audio de locuciones, eliminación de ruido,
      ecualización automática para voz en off
    → No genera — mejora lo que ya existe

STORYBOARDS / CONCEPTUALIZACIÓN:
  Magnific Space + referencias visuales
    → Secuencia de imágenes del arco narrativo del hero film
  
  Runway + descripción de escenas
    → Clips cortos por escena como referencia para el director

  ChatGPT / Claude con prompts visuales
    → Descripción textual de cada escena para brief del director o illustrador
```

---

## 03.2 Cómo construir prompts para producción de campaña

Un prompt de producción no es igual a un prompt de exploración. Los prompts de producción tienen contexto de marca, emoción, y restricciones.

### Estructura del prompt de campaña

```
[CONTEXTO DE MARCA]
  Marca: [nombre y categoría]
  Personalidad: [adjetivos de tono visual]
  Sistema visual: [paleta, estilo fotográfico, tipografía si aplica]

[CONCEPTO CREATIVO]
  Concepto: [una oración del concepto central]
  Emoción: [la emoción central específica]
  Tono: [cómo debe sentirse — no cómo debe verse]

[ESPECIFICACIÓN DE LA PIEZA]
  Tipo: [foto / ilustración / video / motion / UI]
  Formato: [dimensiones / ratio / duración]
  Uso: [plataforma y contexto de aparición]

[ELEMENTOS VISUALES]
  Incluir: [qué debe aparecer]
  Excluir: [qué no puede aparecer]
  Estilo de referencia: [si hay referencia visual o artista como referencia de estilo]

[PARÁMETROS TÉCNICOS]
  [Según la suite: aspect ratio, style strength, seed, etc.]
```

### Ejemplo aplicado (Continental — "La última decisión")

```
Prompt para KV principal (Adobe Firefly / Magnific):

CONTEXTO: Continental Tires. Marca de neumáticos premium. Tono: preciso,
silencioso, seguro de sí mismo. No grita — sabe.

CONCEPTO: "La última decisión" — el propietario de un auto premium que
eligió todo con criterio excepto sus llantas. Emoción: orgullo silencioso
de completar algo que pocos notan.

PIEZA: Fotografía editorial. 16:9 para hero film / 4:5 para Instagram feed.

VISUAL: Plano bajo de la llanta de un vehículo premium (no mostrar logo del auto)
sobre asfalto mojado de noche, con reflejos de luces urbanas. La llanta
es el sujeto, no el auto. Profundidad de campo muy corta.
Paleta: negros profundos, grises metálicos, punto de luz cálida.
Sin personas. Sin texto. Solo la llanta y el asfalto.

EXCLUIR: Velocidad, movimiento de carreras, connotaciones deportivas.
NO mostrar el auto completo. NO mostrar la ciudad como protagonista.

ESTILO: Fotografía automotriz editorial de lujo. Referencias: campañas BMW M,
Pirelli Calendar (textural, no erótico), editoriales de Car & Driver.
```

---

## 03.3 Prompts por tipo de pieza — plantillas base

### Para storyboards de hero film
```
Escena [N] de [Total]:
Descripción: [qué sucede en esta escena en una oración]
Encuadre: [primer plano / plano medio / general / plano detalle]
Movimiento de cámara: [estático / traveling / drone / handheld]
Personaje/Sujeto: [descripción sin nombres propios]
Entorno: [descripción del espacio y condiciones de luz]
Emoción a transmitir: [la emoción específica en este momento del arco]
Paleta dominante: [temperatura y tono de color]
Duración aproximada: [segundos]
```

### Para UI/UX (Figma AI / v0)
```
Componente: [nombre del componente]
Contexto: [dentro de qué pantalla o flujo aparece]
Función: [qué hace el usuario con este elemento]
Estado: [default / hover / active / disabled / loading]
Sistema visual: [colores, tipografía, espaciado — referenciar design tokens]
Accesibilidad: [contraste mínimo AA / AAA, tamaño mínimo de touch target 44px]
```

### Para audio (Udio / Suno)
```
Mood: [emoción que debe transmitir]
Género / referencia: [no copiar — usar como referencia de atmósfera]
Tempo: [BPM aproximado o descripción: lento / medio / dinámico]
Instrumentación: [qué instrumentos o texturas sonoras]
Uso: [campaña de TV / reel de Instagram / podcast ad / sound logo]
Duración: [segundos]
Restricción: [sin letra / con letra / solo instrumental / con voz genérica]
```
