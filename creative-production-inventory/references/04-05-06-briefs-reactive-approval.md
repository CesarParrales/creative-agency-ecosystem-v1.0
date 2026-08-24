# Módulo 04 · Brief de Producción por Disciplina

## Propósito
Formato estandarizado de brief para cada disciplina del equipo. Un brief de producción no es un creative brief — es una instrucción técnica y creativa simultánea.

---

## 04.1 Brief de diseño gráfico

```markdown
## BRIEF DE DISEÑO — [ID Pieza] [Nombre]

**Campaña**: [Nombre de la campaña]
**Pieza**: [Descripción de la pieza]
**Entrega**: [Fecha]

### Objetivo de la pieza
[Qué debe lograr esta pieza en el funnel — awareness/consideración/conversión]

### La emoción central a preservar
[La emoción central del concepto. Una oración. No se negocia en la ejecución.]

### Especificaciones técnicas
- Formato final: [dimensiones + extensión de archivo]
- Resolución: [72dpi web / 300dpi impresión]
- Espacio de color: [RGB / CMYK]
- Versiones: [idiomas / tamaños / variantes A/B]

### Assets disponibles
- Logo: [sí/no — versión a usar]
- Tipografías: [nombre + pesos]
- Paleta: [HEX primario, secundario, accent]
- Fotografías/ilustraciones: [disponibles / a generar / a contratar]

### Referencias visuales
[Máximo 3 referencias. Indicar qué se toma de cada una y qué NO.]

### Restricciones
[Qué no puede aparecer. Elementos bloqueados de marca. Regulaciones.]

### Prompt de IA para boceto inicial
[Ver módulo 03 — completar antes de enviar el brief]

### Criterios de aprobación
[Cómo se evalúa si la pieza cumple el objetivo — no solo "si se ve bien"]
```

---

## 04.2 Brief de motion design

```markdown
## BRIEF DE MOTION — [ID] [Nombre]

**Duración**: [segundos] **Loop**: [sí/no] **Audio**: [sí/no]
**Formato final**: [MP4 H.264 / GIF / WebP / Lottie JSON]
**Ratio**: [16:9 / 9:16 / 1:1 / otro]
**Resolución**: [1080p / 4K]

### Referencia base
[ID de la pieza estática de la que deriva este motion]

### El movimiento debe transmitir
[Descripción de la física emocional del motion — no cómo se mueve el elemento
sino cómo debe sentirse ese movimiento]

### Secuencia de animación
Frame 0-1s:   [qué ocurre]
Frame 1-3s:   [qué ocurre]
Frame 3-Ns:   [qué ocurre]
[Ajustar según duración total]

### Estilo de movimiento
[ ] Spring / física natural    [ ] Lineal / mecánico
[ ] Ease in/out suave          [ ] Snappy / rápido
[ ] Fluido / orgánico          [ ] Stutter / glitch intencional

### Assets de entrada
[Archivos AI/PSD/Figma disponibles para el motion designer]

### Entorno de producción recomendado
[ ] After Effects    [ ] Adobe Express  [ ] Runway (IA)
[ ] Rive (web)       [ ] Lottie         [ ] Canva AI
```

---

## 04.3 Brief audiovisual

```markdown
## BRIEF AUDIOVISUAL — [ID] [Nombre]

**Duración**: [segundos]   **Ratio destino**: [16:9 / 9:16 / 1:1]
**Con audio original**: [sí/no]   **Versiones**: [lista]

### Concepto narrativo
[El arco emocional de esta pieza. Inicio → tensión → resolución.]

### Estructura de escenas
| Escena | Duración | Descripción | Encuadre | Emoción |
|--------|----------|-------------|----------|---------|
| 1 | Xs | ... | ... | ... |

### Dirección de fotografía
Paleta de color: [descripción del tono visual]
Iluminación: [tipo y mood]
Estilo de cámara: [estático / dinámico / handheld / drone]
Profundidad de campo: [cerrada / media / abierta]

### Dirección de arte
Locaciones: [descripción sin nombres específicos]
Props: [elementos de escenografía necesarios]
Vestuario: [si hay personas — descripción de estilo, no marca]
Talent: [descripción del perfil de talento — no casting específico]

### Audio
Música: [mood, tempo, referencias de atmósfera]
Voz en off: [si aplica — descripción de perfil de voz]
Sound design: [efectos de ambiente o diseño sonoro]
Sound logo: [sí al final / no]

### Post-producción
Color grading: [descripción del look final]
VFX: [efectos necesarios]
Subtítulos: [idioma/s, estilo tipográfico]
Versiones de entrega: [listado completo de archivos finales]
```

---

## 04.4 Brief web / micrositio / landing page

```markdown
## BRIEF WEB — [ID] [Nombre del sitio/landing]

**URL propuesta**: [...]   **Fecha de lanzamiento**: [...]
**Tipo**: [ ] Landing simple  [ ] Micrositio  [ ] Web app

### Objetivo de conversión
[Una acción específica. Solo una.]

### Estructura de contenido
Sección 1 — Hero: [descripción + objetivo]
Sección 2:        [descripción + objetivo]
Sección 3:        [descripción + objetivo]
CTA principal:    [texto del botón y destino]

### Requerimientos técnicos
Framework: [ ] HTML estático  [ ] React/Next  [ ] WordPress  [ ] Webflow
Mobile-first: [sí — siempre]
Velocidad objetivo: LCP < 2.5s, CLS < 0.1
Analítica: [ ] GA4  [ ] Meta Pixel  [ ] Google Tag Manager
Formulario: [sí/no — campos necesarios]
Integración CRM/WhatsApp: [descripción]

### Accesibilidad (WCAG 2.1 AA mínimo)
[ ] Contraste de texto mínimo 4.5:1
[ ] Alt text en todas las imágenes
[ ] Navegación por teclado
[ ] Subtítulos en videos
[ ] Tamaño mínimo de fuente 16px body

### Assets necesarios
[Lista de imágenes, videos, iconos, y animaciones que necesita]

### Herramienta de prototipado / implementación
[ ] Figma   [ ] v0.dev   [ ] Bolt.new   [ ] Framer   [ ] Webflow
[ ] frontend-taste (Cursor/Claude + Taste Skill upstream)
    → Para landing/micrositio en código con calidad anti-slop y contexto de marca
    → Install upstream: npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth
    → Ver frontend-taste/SKILL.md
```

---

---

# Módulo 05 · Protocolo Reactivo — Social Media y Tendencias en Tiempo Real

## La distinción fundamental

El inventario planificado produce piezas. El inventario reactivo produce **capacidad**. No hay piezas en este módulo porque las tendencias no se inventarían — se detectan y se activan.

---

## 05.1 El sistema de detección

```
FUENTES DE MONITOREO (revisar diariamente por el responsable de social):
  TikTok Creative Center → trending sounds, trending videos por país
  Google Trends → picos de búsqueda en tiempo real
  Pinterest Trends → tendencias visuales emergentes (más lento que TikTok)
  Twitter/X Trending → conversación en tiempo real, cultura pop
  Meta Content Library → contenido de mejor rendimiento en la categoría
  YouTube Trending → por país y categoría

SEÑALES DE ACTIVACIÓN (criterios para decidir si activar):
  □ ¿El trend está en el top 10 de TikTok del mercado objetivo HOY?
  □ ¿Tiene relevancia con el concepto de campaña o la categoría?
  □ ¿Hay al menos 24h de vida útil visible? (no activar en declive)
  □ ¿Puede adaptarse sin traicionar el tono de la marca?
  □ Si la respuesta a los 4 es sí: ACTIVAR

  □ ¿Es controversia o tema sensible?
  → NO ACTIVAR. El riesgo reputacional siempre supera el beneficio del trend.
```

---

## 05.2 El flujo de aprobación express

```
TIEMPO MÁXIMO DEL CICLO: 4 horas (del trend detectado a la publicación)

Hora 0:   Social media manager detecta el trend y lo evalúa
           → Aplica criterios de activación (05.1)
           → Si cumple: avanza

Hora 0.5: Brief express enviado al creativo
           → Formato: máximo 1 párrafo + 2 referencias
           → Define: qué elementos del KV se pueden adaptar

Hora 1-2: Producción del contenido
           → Con templates pre-adaptados del KV (ver 05.3)
           → Suite recomendada: Canva AI o CapCut para velocidad

Hora 2-3: Revisión y aprobación express
           → Un solo aprobador (pre-definido, no comité)
           → Criterio: ¿Es coherente con la marca? ¿No crea riesgo?
           → Si falla: archivar, no publicar

Hora 3-4: Publicación y monitoreo
           → Publicar en ventana de máxima actividad del trend
           → Monitorear primeras 2 horas de performance
```

---

## 05.3 Templates pre-adaptados del KV

Para activar en tendencias sin perder identidad de marca:

```
QUÉ PUEDE SACRIFICARSE EN VELOCIDAD:
  □ Composición perfecta
  □ Fotografía de alta producción (reemplazar con IA o stock)
  □ Acabado de motion design
  □ Número de revisiones

QUÉ NUNCA SE SACRIFICA:
  □ Paleta de colores de marca
  □ Tipografía oficial
  □ Tono de voz
  □ La emoción central del concepto
  □ Cualquier elemento regulado (claims de producto, avisos legales)

TEMPLATES PRE-APROBADOS QUE DEBE TENER EL EQUIPO:
  → Story template con paleta y tipografía (editable en Canva/Express)
  → Reel template con intro y cierre de marca (editable en CapCut/Premiere)
  → Overlay de texto con estilos de marca (tipografía + colores)
  → Pack de stickers o elementos visuales del KV para superposición
```

---

## 05.4 Brief de influencer express

Para activación reactiva con influencers ya contratados o en roster:

```markdown
## BRIEF EXPRESS DE INFLUENCER

**Trend a capitalizar**: [descripción en 1 oración + link de referencia]
**Ventana de activación**: [fecha/hora límite para que tenga relevancia]
**Mensaje a conectar con el trend**: [cómo la marca encaja naturalmente]

### Lo que el influencer puede hacer
[Descripción libre pero dentro del tono de marca]

### Lo que el influencer NO puede hacer
[Restricciones no negociables]

### Elementos obligatorios
- Mención de marca: [ ] tag  [ ] mención verbal  [ ] ambas
- Hashtag oficial: [#]
- Link en bio: [sí/no]
- Disclaimer patrocinado: SIEMPRE (obligatorio legalmente en la mayoría de mercados)

### Aprobación
¿Requiere revisión previa del contenido?: [sí / no — si el tiempo lo permite]
Aprobador: [nombre/cargo]
```

---

---

# Módulo 06 · Gestión de Versiones y Aprobaciones

## 06.1 Nomenclatura de archivos (estándar)

```
[CAMPAÑA]_[DISCIPLINA]_[ID]_[VERSIÓN]_[FECHA].[ext]

Ejemplo:
  CONTINENTAL_KV_001_v1_20250601.ai
  CONTINENTAL_REEL_003_v2_APROBADO_20250608.mp4
  CONTINENTAL_LP_WEB_001_v1_REVIEW.fig

Versiones:
  v1, v2, v3... = versiones de trabajo
  _REVIEW       = enviada para revisión
  _APROBADO     = aprobación final recibida
  _ENTREGADO    = enviada al medio o publicada
```

---

## 06.2 Estados del inventario

```
Cada pieza del inventario tiene un estado:

⬜ PENDIENTE      No iniciada
🟡 EN PRODUCCIÓN  Asignada y en trabajo
🔵 EN REVISIÓN    Enviada para aprobación interna
🟠 CON CAMBIOS    Devuelta con correcciones
✅ APROBADO       Aprobación final recibida
🚀 ENTREGADO      Publicada o enviada al medio
❌ CANCELADO      Removida del alcance
```

---

## 06.3 Número de rondas de revisión — expectativas

```
Establecer antes de iniciar la producción:

ESTÁNDAR: 2 rondas de revisión incluidas
  Ronda 1: Revisión de concepto y dirección general
  Ronda 2: Ajustes finales y correcciones menores
  Ronda 3+: Cambio de alcance — requiere nuevo presupuesto y tiempo

PARA EL CLIENTE:
  La ronda 1 es para dirección, no para detalle.
  La ronda 2 es para detalle, no para cambiar la dirección.
  Cambiar la dirección en ronda 2 = ronda 1 nueva.

TIEMPO ESTÁNDAR DE REVISIÓN:
  Diseño / Motion:    48 horas para revisión del cliente
  Audiovisual:        72 horas (volumen de material mayor)
  Web / App:          72 horas (requiere testing funcional)
  Email:              24 horas (urgencia de envío)
```

---

## 06.4 Checklist de entrega final por disciplina

```
DISEÑO GRÁFICO:
  □ Archivos editables (AI/PSD/Figma) + exportaciones finales
  □ Todos los tamaños y formatos del inventario
  □ Tipografías embebidas o outlines
  □ Carpeta de assets fuente (fotografías originales, iconos)

MOTION / VIDEO:
  □ Master en máxima calidad (ProRes o DNxHR)
  □ Exportaciones para cada plataforma (specs de data/video-audio-specs.md)
  □ Versiones con y sin audio
  □ Subtítulos en formato SRT

WEB / LANDING:
  □ URL activa y testeada en mobile + desktop
  □ Google Analytics / Pixel verificado (test de conversión)
  □ Velocidad verificada (PageSpeed Insights >80)
  □ Formulario / WhatsApp testeado
  □ Meta tags y OG tags verificados

EMAIL:
  □ Testeado en Gmail, Outlook, Apple Mail
  □ Testeado en mobile (iOS + Android)
  □ Links verificados
  □ Plain text version incluida
  □ Unsubscribe link activo (legal en todos los mercados)
```
