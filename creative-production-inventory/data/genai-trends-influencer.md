---
data_file: genai-suites
last_updated: 2025-05-01
primary_source: Documentación oficial de cada plataforma + observación de mercado
validity_period: 4 months
next_update_expected: 2025-09-01
notes: "El ecosistema de IA generativa cambia muy rápido. Este archivo debe
        revisarse cada vez que una suite lance capacidades significativamente nuevas.
        Los modelos subyacentes cambian — las suites son más estables."
---

# Datos: Suites de Producción Generativa 2025

## Principio de uso
Referenciar siempre la SUITE como entorno de trabajo, no el modelo específico.
Los modelos (Gen-3, Firefly 3, etc.) cambian. El flujo de trabajo de la suite es más estable.

---

## Imagen estática y gráfica

### Adobe Firefly + Creative Cloud
```
Entorno: Photoshop, Illustrator, Express, Firefly.adobe.com
Capacidades: Text-to-image, generative fill, generative expand,
             text effects, vector recolor, reference image matching
Diferenciador: ÚNICO con entrenamiento en contenido licenciado
               → Seguro para uso comercial
Flujo: Generar variantes → afinar directamente en Photoshop/AI
Ideal para: KV, adaptaciones de producto, fondos, extensión de imagen
Acceso: Requiere licencia Adobe Creative Cloud
```

### Magnific AI + Space
```
Entorno: magnific.ai + Space (flujo de trabajo no lineal)
Capacidades: Upscaling ultra HD, refinamiento de detalles,
             estilización, variaciones desde referencia visual,
             storyboards visuales, coherencia de personaje
Diferenciador: Calidad de upscaling superior a cualquier alternativa.
               Space permite trabajo no lineal en un solo entorno.
Flujo: Imagen base → upscale → estilizar → iterar sin salir del entorno
Ideal para: Refinamiento de assets del KV, storyboards, referencias para dirección
Acceso: Suscripción mensual, planes por créditos
```

### Canva AI (Magic Studio)
```
Entorno: canva.com (web + app)
Capacidades: Text-to-image, magic resize, background remover,
             brand kit, texto con IA, presentaciones automáticas
Diferenciador: Más accesible para equipos sin formación en diseño.
               El más rápido para contenido de social en volumen.
Flujo: Brief en lenguaje natural → generación → edición en Canva → publicación
Ideal para: Equipos de social media, adaptaciones rápidas, contenido reactivo
Acceso: Free tier + Pro mensual
```

---

## Video y Motion

### Runway ML
```
Entorno: runwayml.com
Capacidades: Text-to-video, image-to-video, video-to-video,
             motion brush (animar partes específicas), 
             green screen generativo, inpainting de video,
             multi-motion brush, camera controls
Diferenciador: La suite más completa para producción audiovisual generativa.
               Camera controls permite especificar movimiento de cámara.
Flujo: Referencia visual + prompt → generar clip → iterar → editar en timeline
Ideal para: Prototipos de hero film, motion del KV, efectos visuales
Acceso: Suscripción mensual con créditos por generación
```

### Pika Labs
```
Entorno: pika.art
Capacidades: Text-to-video, image-to-video, video-to-video,
             inflate (convertir imagen en video 3D), 
             scene editor, add sound
Diferenciador: Más accesible que Runway, mejor para formatos de redes.
               Inflate es único para ciertos efectos visuales.
Flujo: Imagen del KV → animate → ajustar → exportar para social
Ideal para: Reels, Stories animadas, contenido de social de velocidad media
Acceso: Free tier + planes mensuales
```

### Kling AI
```
Entorno: klingai.com
Capacidades: Text-to-video, image-to-video, alta duración (hasta 3min),
             movimiento realista, lip sync experimental
Diferenciador: Generaciones de mayor duración que competidores.
               Movimiento de cámara más natural.
Flujo: Referencia + prompt de escena → generar → seleccionar mejor take
Ideal para: Clips más largos, contenido narrativo, demostraciones
Acceso: Créditos por generación
```

### Adobe Premiere AI + After Effects AI
```
Entorno: Dentro del flujo existente de producción
Capacidades: Auto-reencuadre, speech-to-text / captions automáticos,
             generative extend (extender clips), color match automático,
             roto brush mejorado con IA, noise reduction
Diferenciador: No es una suite separada — potencia el flujo ya existente.
               Cero curva de aprendizaje para equipos con Adobe.
Ideal para: Post-producción del hero film, adaptaciones de ratio automáticas
Acceso: Requiere licencia Adobe CC
```

---

## UI/UX y Prototipos

### Figma + Ecosystem de plugins AI
```
Entorno: figma.com
Plugins clave: Magician (text + image generation dentro de Figma),
               Automator (automatización de tareas repetitivas),
               UX Pilot (wireframes desde descripción),
               Relume (componentes web desde descripción),
               Builder.io (exportar diseño a código)
Diferenciador: El entorno de diseño de referencia con la IA más integrada
               en el flujo real de producción de UI.
Ideal para: System design, prototipos de landing, web app, app mobile
Acceso: Free tier + Professional | Plugins con sus propias suscripciones
```

### v0.dev (Vercel)
```
Entorno: v0.dev
Capacidades: Genera código React/Tailwind funcional desde descripción
             o desde imagen de referencia (screenshot-to-code)
Diferenciador: Output es código real, no solo mockup.
               Ideal para validar concepto web antes de involucrar al dev.
Flujo: Descripción en lenguaje natural → código → preview → iterar → exportar
Ideal para: Prototipos de landing pages, micrositios, componentes web
Acceso: Free tier con créditos mensuales
```

### Bolt.new
```
Entorno: bolt.new
Capacidades: App web completa desde descripción (no solo componente)
             Stack: React + Vite + Tailwind | Puede conectar backend básico
Diferenciador: Genera la app completa, no solo la UI.
Flujo: Brief completo → app funcional → iterar → desplegar
Ideal para: Web apps de campaña, micrositios interactivos, prototipos funcionales
Acceso: Free tier con créditos
```

---

## Audio

### Udio
```
Entorno: udio.com
Capacidades: Text-to-music con alta fidelidad, control de estilo,
             continuaciones de tracks, variaciones
Diferenciador: Calidad de producción más alta entre las opciones actuales.
               Mayor control de género e instrumentación.
Flujo: Descripción del mood + referencias de estilo → generar → iterar → exportar
Ideal para: Música de campaña, jingles, sound logos (como prototipo)
Importante: Verificar términos de uso comercial antes de usar en campaña
Acceso: Free tier + suscripción mensual
```

### Suno
```
Entorno: suno.com
Capacidades: Text-to-music + lyrics, cover songs (con letra propia),
             estilos musicales muy variados
Diferenciador: Mejor para música con voz/letra. Más rápido que Udio.
Flujo: Descripción + mood + estilo → generar → seleccionar variante
Ideal para: Jingles con letra, música de categoría rápida, exploración
Acceso: Free tier + planes mensuales
```

### Adobe Podcast AI (Enhance Speech)
```
Entorno: podcast.adobe.com
Capacidades: Mejora calidad de audio de voz (grabaciones en cualquier entorno),
             eliminación de ruido de fondo, ecualización automática,
             transcripción (Project)
Diferenciador: No genera — mejora. Transforma una grabación de home studio
               en calidad de estudio profesional.
Flujo: Subir audio → enhance → descargar mejorado
Ideal para: Mejora de voice-overs grabados en campo, testimoniales, podcast ads
Acceso: Free con límite mensual
```

---
data_file: design-trends-current
last_updated: 2025-05-01
primary_source: Pinterest Trends Q1 2025 + Behance 2025 + Adobe Color + WGSN + observación de mercado
validity_period: 5 months
next_update_expected: 2025-10-01
notes: "Tendencias de DISEÑO GRÁFICO — vigencia 6-12 meses. NO incluye tendencias
        de social media (esas no se documentan aquí — ver references/05-reactive-protocol.md).
        Cuando este archivo supere los 5 meses de antigüedad, validar contra
        Pinterest Trends, Behance, y Adobe Color antes de aplicar."
---

# Datos: Tendencias de Diseño Gráfico 2025

## Importante: qué son y qué no son estas tendencias

Estas tendencias aplican al **inventario planificado**: KV, system visual de campaña,
piezas de medios, OOH, materiales de marca. Son tendencias de ciclo medio (6-12 meses).

Las tendencias de social media (audio viral, challenges, formatos nativos efímeros)
NO están en este archivo. Ver `references/05-reactive-protocol.md`.

---

## Tendencias en tipografía y composición 2025

### Tipografía como protagonista (Editorial-first)
```
Descripción: Headlines grandes, tipografía expresiva como elemento visual principal.
             La foto ilustra la tipografía, no al revés.
Aplicación:  OOH donde la legibilidad a distancia requiere jerarquía fuerte.
             Reels y stories donde el texto es el gancho de atención.
Estilo:      Variable fonts con weights extremos (ultra-thin + ultra-bold en la misma pieza)
             Serif expresivos mezclados con sans-serif geométricos
```

### Composición asimétrica intencional
```
Descripción: Abandono de las grillas perfectas y centraciones clásicas.
             Tensión visual creada por desequilibrio controlado.
Aplicación:  KV de campaña que buscan diferenciarse del minimalismo corporativo.
No aplicar:  Marcas de lujo que usan el espacio en blanco y el centrado
             como señal de precio y estatus.
```

### Superposición de capas (Layering)
```
Descripción: Elementos que se solapan, transparencias, texto sobre imagen
             con tratamientos que los integran (no solo texto sobre foto).
Aplicación:  Social media, OOH, piezas de campaña de alta expresividad.
Herramienta: Photoshop blend modes + Firefly para integración de capas.
```

---

## Tendencias en fotografía y tratamiento de imagen

### Autenticidad anti-stock (lo real sobre lo perfecto)
```
Descripción: Fotografía con imperfecciones intencionales: grano, desenfoque,
             sobreexposición, encuadres imperfectos que comunican autenticidad.
             Reacción al perfeccionismo de la era del filtro de Instagram.
Aplicación:  Categorías donde la confianza y la cercanía son el driver
             (wellness, food, lifestyle, RRPP, behind-the-scenes).
No aplicar:  Lujo, automotriz premium, tecnología de alta gama —
             donde la perfección visual es señal del precio.
```

### Mezcla de fotografía real + elementos generativos
```
Descripción: Fotografía real del producto o persona con fondos, texturas,
             o elementos adicionales generados por IA, integrados seamlessly.
Herramienta: Adobe Firefly generative fill + Photoshop compositing.
Aplicación:  Cuando la producción fotográfica completa no es viable
             o cuando se busca una estética que no existe en el mundo físico.
Precaución:  Declarar si el mercado o la categoría requiere transparencia
             sobre el uso de IA (algunos sectores: alimentación, salud).
```

### Fotografía de producto con contexto narrativo
```
Descripción: El producto en situación real y significativa,
             no sobre fondo blanco o neutro de estudio.
             El contexto comunica el insight antes que el producto.
Aplicación:  Especialmente poderoso cuando el insight es sobre el momento de uso.
Referencia:  Continental — la llanta en el asfalto mojado de noche,
             no la llanta en estudio sobre fondo blanco.
```

---

## Tendencias en paleta de color 2025

### Colores que detienen el scroll (neuroactive palette)
```
Descripción: Colores de alta saturación y contraste pensados para
             capturar atención en entornos de alta competencia visual.
             No necesariamente el color de la marca — un color de acento de campaña.
Colores en tendencia Q1-Q2 2025:
             Naranja saturado, verde chart, azul eléctrico, coral intenso.
Aplicación:  Campañas de lanzamiento, activaciones, contenido de alto impacto.
```

### Monocromatismo con acento
```
Descripción: Paleta mayoritariamente neutral (blanco, negro, grises)
             con un solo color de acento de alta intensidad.
             Sofisticación + impacto sin saturar.
Aplicación:  Marcas premium que buscan contemporaneidad sin perder elegancia.
             OOH donde el fondo neutro y el acento generan contraste memorable.
```

### Degradados orgánicos (no los del 2017)
```
Descripción: Gradientes con transiciones irregulares, manchas de color,
             aurora effects — no el gradiente limpio de pastel a pastel.
             Sensación de profundidad y movimiento en imagen estática.
Herramienta: Adobe Firefly, Photoshop, Canva backgrounds.
Aplicación:  Fondos de redes, storyboards, piezas de digital.
```

---

## Tendencias en motion design 2025

### Física natural y spring animations
```
Descripción: Los elementos se mueven con peso, inercia, y rebote natural.
             No lineal — ease curves que imitan física real.
Aplicación:  UI/UX, microinteracciones en web y apps, motion del KV.
Herramienta: After Effects con expresiones + Rive para web.
```

### Tipografía animada como protagonista
```
Descripción: El texto no acompaña la animación — la tipografía ES la animación.
             Kinetic typography como pieza completa, especialmente para redes.
Aplicación:  Reels sin imágenes de producto, OOH digital, pre-roll de awareness.
Herramienta: After Effects + Runway para variaciones generativas.
```

### 3D minimalista integrado
```
Descripción: Elementos 3D simples, no hiperrealistas, integrados con diseño 2D.
             El 3D como textura o dimensión, no como show técnico.
Herramienta: Spline (web 3D), Blender, Cinema 4D + After Effects.
Aplicación:  Piezas de marca de alta percepción, interfaces de apps premium.
```

---
data_file: influencer-brief-templates
last_updated: 2025-05-01
primary_source: IAB Influencer Marketing Standards + observación de mercado LATAM
validity_period: 6 months
next_update_expected: 2025-11-01
---

# Datos: Templates de Brief para Influencers

## Tipos de brief por velocidad

### Brief planificado (para contenido dentro del inventario)
```markdown
## BRIEF DE INFLUENCER — [Nombre de la campaña]

**Plataforma**: [TikTok / Instagram / YouTube / Podcast]
**Formato**: [Reel / Story / Post / Video largo / Live]
**Duración**: [segundos / minutos]
**Fecha de publicación**: [Fecha específica o ventana]
**Compensación**: [Fee / Canje / Mixto]

### El concepto
[Una oración. El concepto de la campaña, no el brief completo.]

### Tu versión auténtica
[Cómo conecta el concepto con TU audiencia y TU voz.
No guionizar — dar el territorio, no el script.]

### Mensaje clave a comunicar
[Una sola idea. Lo que tu audiencia debe recordar después de ver el contenido.]

### Elementos obligatorios
- Mención de marca: [cómo y cuándo]
- Hashtag: [#hashtag oficial]
- Link/CTA: [qué acción pedirle a la audiencia]
- Disclaimer: "#Ad" o "#Publicidad" (OBLIGATORIO legalmente)
- Período de exclusividad: [si aplica — categorías bloqueadas durante X días]

### Elementos prohibidos
[Lista específica. No "mostrar la competencia" es insuficiente —
especificar las marcas o categorías exactas.]

### Entregables
- Preview para aprobación: [sí/no] antes de publicar
- Deadline de envío para revisión: [fecha]
- Archivos de la marca disponibles: [dónde descargarlos]
- Métricas a compartir post-publicación: [alcance, impresiones, engagement]
```

### Brief express (para contenido reactivo a tendencia)
```markdown
## BRIEF EXPRESS — [Trend a capitalizar]

**Trend**: [descripción + link de referencia]
**Ventana**: [máximo 4 horas desde detección hasta publicación]

Qué conectar: [cómo la marca encaja naturalmente con el trend]
Qué no hacer: [restricciones no negociables]
Disclaimer: #Ad / #Publicidad SIEMPRE
Aprobación previa: [sí si el tiempo lo permite / no en emergencia máxima]
```

## Criterios de selección de influencer por plataforma

### TikTok
```
Nano (1K-10K): Alta autenticidad, bajo costo, comunidades nicho
Micro (10K-100K): Balance engagement/alcance — MEJOR ROI en LATAM
Macro (100K-1M): Alcance significativo, credibilidad establecida
Mega (1M+): Solo para awareness masivo con presupuesto grande

KPIs de evaluación previa:
  □ Engagement rate mínimo: >3% para micro | >1.5% para macro
  □ Audiencia en el mercado objetivo: mínimo 60% del país target
  □ Contenido anterior coherente con el tono de la marca
  □ Sin polémicas recientes (búsqueda del nombre en noticias últimos 6 meses)
```

### Instagram
```
Engagement rate benchmark (2025):
  Nano: 5-8% (muy alto — autenticidad)
  Micro: 3-5%
  Macro: 1.5-3%
  Mega: 0.5-1.5%

Formato más efectivo para ROI: Reels > Stories > Feed post
Stories: alta urgencia, bajo engagement permanente, ideal para links
```

### YouTube
```
Para integraciones largas (30-90s dentro del video):
  □ Retención promedio del canal: >40% (buena señal de audiencia activa)
  □ Comentarios reales (no solo emojis — señal de comunidad activa)
  □ Frecuencia de publicación consistente (mínimo 2 videos/mes)
```
