# Módulo 01 · Lógica del Inventario — Por Velocidad y Canal

## Propósito
Construir el inventario completo en dos velocidades. La velocidad 1 es un listado de piezas con especificaciones. La velocidad 2 es un sistema de capacidad reactiva, no un listado.

---

## 01.1 Estructura del inventario planificado (Velocidad 1)

### Columnas obligatorias por pieza

```
ID:           Código único (ej: GR-001, VID-003, WEB-002)
Nombre:       Descripción corta de la pieza
Disciplina:   Diseño / Motion / Audiovisual / Web / Email / App / RRPP / Audio
Canal:        Plataforma o medio de destino
Formato:      Dimensiones, duración, o especificación técnica
Versiones:    Número de variantes (idiomas, tamaños, tests A/B)
Funnel:       Awareness / Consideración / Conversión / Retención
Fase:         En qué fase de la campaña aparece
Suite IA:     Herramienta generativa recomendada para boceto/prototipo
Prompt IA:    Prompt base para generación inicial (ver módulo 03)
Horas est.:   Estimación de horas de producción
Responsable:  Disciplina del equipo que lo ejecuta
Depende de:   ID de la pieza padre (ej: VID-001 genera GR-003)
```

---

## 01.2 Inventario por disciplina — piezas tipo

### DISEÑO GRÁFICO

```
KV (Key Visual) principal
  → La pieza madre. Todo deriva de aquí.
  → Versiones: horizontal (landscape), vertical (portrait), cuadrado
  → Siempre la primera pieza del inventario
  → Horas est.: 16-40h (dependiendo de complejidad y número de revisiones)

Adaptaciones del KV por plataforma
  → Una por formato de canal activo (ver data/platform-specs.md)
  → Regla: el KV no se "adapta" mecánicamente — se reinterpreta
    para cada formato preservando la emoción central

Piezas de prensa / editorial
  → Media kit, comunicado visual, infografías de producto
  → Formato: PDF + versiones web (JPG/PNG)

Señalética de evento / activación
  → Si hay activación presencial: roll-ups, backdrops, materiales de punto

Thumbnails y covers
  → YouTube thumbnail (1280x720), podcast cover, playlist cover

Recursos de RRPP
  → Imágenes de alto impacto para medios (mínimo 300 DPI, 3000px ancho)
  → Sin texto embebido (los medios añaden sus propios créditos)
```

### MOTION DESIGN

```
Versión animada del KV (motion KV)
  → El KV cobra vida. Duración: 3-6 segundos en loop
  → Formatos: MP4 + GIF + WebP animado
  → Es la base de todos los motion derivados

Intro de marca (bumper)
  → 2-3 segundos. Logo animado + sound logo
  → Se añade al inicio o final de todo el contenido de video

Reels / Stories animadas
  → Adaptaciones del KV con movimiento para feed y stories
  → Con y sin música (para plataformas que mutan audio)
  → Con subtítulos animados (obligatorio para alcance sin audio)

Motion para OOH digital (DOOH)
  → Loop de 5-10 segundos, sin audio
  → Alta legibilidad a distancia, movimiento no distractor

Lower thirds y gráficos para video
  → Títulos animados para uso en producción audiovisual
  → Coherentes con el KV visual

Microanimaciones UI
  → Para web apps y apps mobile: loading states, transiciones, feedback visual
```

### PRODUCCIÓN AUDIOVISUAL

```
Hero film (pieza maestra)
  → La pieza de mayor inversión y mayor impacto de marca
  → Especificaciones en data/video-audio-specs.md
  → Genera todas las adaptaciones derivadas

Adaptaciones del hero film
  → 60s (versión completa), 30s, 15s, 6s (bumper)
  → Con audio, sin audio (solo subtítulos), con voz en off alternativa
  → Ratio: 16:9 (TV/YouTube), 9:16 (Stories/Reels), 1:1 (Feed), 4:5 (Instagram óptimo)

Pre-roll / Mid-roll
  → Versión no-skippable: máximo 15s
  → Versión skippable: gancho en primeros 5s obligatorio

Behind the scenes / Making of
  → Contenido de RRPP y redes. Humaniza la campaña.
  → Produce mientras se filma el hero film (costo marginal bajo)

Testimoniales
  → Si aplica: formato documental corto (30-90s)
  → Versiones: largo para web, corto para paid social

Reels nativos de redes
  → NO son adaptaciones del hero film
  → Son piezas concebidas nativamente para el formato vertical
  → Narrativa propia, gancho en primer frame

Product / Demo video
  → Para categorías donde la demostración es relevante
  → Duración: 30-90s. Subtítulos obligatorios.
```

### WEB / MICROSITIOS / LANDING PAGES

```
Landing page de campaña
  → URL específica de la campaña (no la home del sitio)
  → Estructura: Hero → Propuesta de valor → Prueba social → CTA
  → Mobile-first obligatorio
  → Velocidad de carga: objetivo < 2s (LCP < 2.5s)
  → Ver data/web-app-specs.md

Micrositio de campaña
  → Cuando la campaña requiere narrativa más larga o interactividad
  → Secciones: hasta 5 (más es abandono)
  → Con analytics configurado desde el día 1

Banners display / programmatic
  → Formatos estándar IAB (ver data/platform-specs.md)
  → HTML5 animado (no GIF — mejor rendimiento y trackeo)
  → Versiones: 300x250, 728x90, 160x600, 300x600, 320x50 (mobile)
  → Con y sin animación (para entornos que bloquean)

OG Tags / Social metadata
  → Imagen de preview cuando el link se comparte en redes
  → 1200x630px, con copy embedded
  → Una por URL de campaña relevante
```

### EMAIL / MAILING

```
Email de lanzamiento
  → Ancho: 600px (estándar universal de email)
  → Peso máximo de imágenes: optimizado para carga rápida
  → Con versión plain text (deliverability)
  → Call to action: un solo botón principal
  → Preview text configurado (los primeros 90 caracteres importan)

Secuencia de nurture
  → 3-5 emails con narrativa progresiva
  → Cada email: un solo tema, un solo CTA
  → Plantilla base + variaciones de contenido

Email transaccional
  → Confirmaciones, recordatorios, seguimiento post-acción
  → Mismo sistema visual que el resto de la campaña

Newsletter
  → Si aplica: formato modular reutilizable
```

### APP MOBILE / WEB APP

```
Onboarding screens
  → 3-5 pantallas de bienvenida
  → Ilustraciones o assets del KV adaptados a UI

Push notifications
  → Copia + asset visual (icon + image expandida)
  → Versiones iOS y Android (especificaciones distintas)

In-app banners / modales
  → Integrados con el sistema visual de la campaña
  → Coherentes con el KV pero respetando las UI guidelines de la app

Splash screen de campaña
  → Si hay actualización de app vinculada a la campaña

ASO assets (App Store Optimization)
  → Screenshots del App Store / Google Play con copy de campaña
  → Feature graphic (Google Play): 1024x500px
```

### RRPP Y PRENSA

```
Press kit digital
  → PDF navegable + versión web
  → Contenido: release, imágenes de alta resolución, bio de voceros,
    datos clave, assets de marca para medios

Nota de prensa
  → Formato inverted pyramid
  → Con 2-3 imágenes sin texto embebido
  → Versión HTML para envío + PDF para descarga

Mediawall / backdrop
  → Para eventos de lanzamiento o ruedas de prensa
  → 3x2m estándar, logo pattern + concepto visual

Regalos de prensa / influencers (unboxing)
  → Si hay producto físico: el packaging es comunicación
  → Experiencia de apertura coherente con el concepto

Vocero kit
  → Mensajes clave aprobados, Q&A preparado, bio oficial,
    foto de alta resolución, instrucciones de uso del nombre de marca
```

### INFLUENCERS

```
Brief creativo de influencer
  → Ver data/influencer-brief-templates.md para formato completo
  → Esencial: qué SÍ y qué NO puede decir/mostrar

Assets para influencer
  → Logo en formatos utilizables (PNG con fondo transparente)
  → Elementos visuales del KV adaptados para uso en contenido UGC
  → Hashtags oficiales, handles, links de trackeo

Contrato de uso de imagen
  → No es producción creativa pero bloquea el inventario si no existe

Métricas de evaluación por perfil
  → Qué se mide: reach, engagement, swipe-ups, clicks trackados
```

### AUDIO BRANDING

```
Sound logo / Audio marca
  → 2-4 segundos. La firma sonora de la marca.
  → Se añade al final de todo el contenido de video y motion
  → Formato: WAV + MP3, estéreo y mono

Música de campaña
  → Original o licenciada (declarar derechos antes de producir)
  → Versiones: completa (45-60s), corta (15-30s), loop infinito

Cuña de radio
  → Si el plan incluye radio: 30s y 15s
  → Con y sin voz en off (para usar música sola como bumper)

Audio para redes (sin derechos de autor)
  → Composición original para evitar bloqueo en Meta/YouTube
  → Alternativa: usar librería de audio libre de derechos declarado

Podcast ad / Host read
  → Si hay plan de podcast: guión para lectura en vivo (30-60s)
  → Versión pre-grabada como alternativa
```

---

## 01.3 Tabla de priorización por presupuesto

```
PRESUPUESTO MICRO (<$5,000 producción):
  Obligatorios: KV, adaptaciones básicas por plataforma, copy
  Opcionales:   Motion KV, landing page básica, email principal
  Diferir:      Hero film, micrositio, app, producción de audio original

PRESUPUESTO PEQUEÑO ($5,000-$25,000):
  Obligatorios: KV completo, motion KV, adaptaciones, landing page,
                email sequence, banners display
  Opcionales:   Hero film corto (15-30s), behind the scenes, audio
  Diferir:      Micrositio complejo, app nativa

PRESUPUESTO MEDIO ($25,000-$100,000):
  Obligatorios: Todo lo anterior + hero film, RRPP kit, influencer assets
  Opcionales:   Micrositio, app campaign feature, audio branding completo
  Diferir:      App nativa propia

PRESUPUESTO GRANDE (>$100,000):
  Todo el inventario aplica. Priorizar por fecha de entrega, no por costo.
```

---

## 01.4 Dependencias entre piezas — el árbol de producción

```
KV principal
  ├── Adaptaciones por plataforma (diseño)
  ├── Motion KV (motion — depende del KV aprobado)
  │     ├── Reels animados
  │     ├── Stories animadas
  │     └── DOOH motion
  ├── Hero film (audiovisual — puede producirse en paralelo)
  │     ├── Adaptaciones 60s/30s/15s/6s
  │     ├── Adaptaciones de ratio (16:9/9:16/1:1)
  │     └── Behind the scenes (se filma durante)
  ├── Landing page (web — depende del KV para assets)
  │     └── Banners display (se derivan de la landing)
  ├── Email (depende del KV y copy aprobado)
  └── RRPP kit (depende del KV y hero film)

Sound logo / audio
  └── Todo el contenido de video lo usa como cierre
```

**Regla crítica**: El KV aprobado es el desbloqueador de todo. Mientras no esté aprobado, nada más puede producirse en su forma final. Los equipos que empiezan a producir antes de tener el KV aprobado reprocesa. Siempre.
