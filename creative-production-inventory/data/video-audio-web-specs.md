---
data_file: video-audio-specs
last_updated: 2026-07-16
primary_source: Broadcast standards + Platform guidelines + Adobe specs
validity_period: 12 months
next_update_expected: 2027-07-16
notes: "Revisión de julio 2026: estándares broadcast (Rec.709, -23 LUFS),
        niveles de loudness digital (-14 LUFS) y formatos de subtítulos sin
        cambios. Estos estándares técnicos son estables entre ciclos."
---

# Datos: Especificaciones de Video, Audio y Producción Audiovisual

## Specs de video por destino

### Entrega para TV / Broadcast (Ecuador/LATAM)
```
Resolución:  1920x1080px (Full HD) — estándar broadcast
Frame rate:  29.97fps (NTSC — América)
Formato:     H.264 o H.265 | MOV/MP4
Audio:       AAC Stereo 48kHz | -23 LUFS (broadcast estándar LATAM)
Color space: Rec.709
Entrega:     Usualmente por FTP o servicio local del canal
             Consultar con Ecuavisa/TC/RTS sus specs específicas
Duración:    30s / 45s / 60s (verificar disponibilidad con pauta)
```

### Entrega para plataformas digitales (master file)
```
Codec:       H.264 (compatibilidad) o H.265 (calidad/peso)
Resolución:  4K (3840x2160) para máxima flexibilidad
Frame rate:  24fps (cinemático) | 30fps (digital nativo) | 60fps (movimiento fluido)
Bitrate:     Mínimo 10 Mbps para 1080p | 40 Mbps para 4K
Audio:       AAC Stereo 48kHz | -14 LUFS para digital (más alto que broadcast)
Color:       Rec.709 para digital estándar | HDR10 si la plataforma lo soporta
```

### Versiones de entrega estándar por proyecto
```
Master:      Máxima calidad | Sin compresión adicional | Para archivo
TV:          H.264 1080p 29.97fps según specs del canal
YouTube:     H.264 o H.265 | 4K si disponible | -14 LUFS
Instagram/TikTok 9:16: H.264 1080x1920 | 30fps | -14 LUFS
Instagram 1:1: H.264 1080x1080
YouTube Shorts: H.264 1080x1920
Sin audio:   Versión muda con subtítulos quemados (para autoplay muted)
Con subtítulos: SRT separado + versión con subtítulos quemados
```

## Subtítulos — Estándar

```
Formato de archivo: SRT (universal) + VTT (web)
Tamaño de fuente:   Legible en mobile (mínimo 24px equivalente)
Posición:           Zona segura de la plataforma (no tapar UI)
Idiomas:            Uno por archivo | Nomenclatura: [nombre]_ES.srt / _EN.srt
Timing:             Máximo 2 líneas por caption | Máximo 42 caracteres por línea
Estilo TikTok/Reels: Subtítulos prominentes, centrados, con contraste alto
                     (tendencia 2024-2025: son parte del diseño, no accesorio)
```

## Audio branding — Especificaciones técnicas

### Sound logo
```
Duración:   2-4 segundos
Formato:    WAV 48kHz/24bit (master) + MP3 320kbps (distribución)
Versiones:  Estéreo + mono (obligatorio — muchos entornos son mono)
Uso:        Cierre de todos los videos, motion, bumpers
Producción: Udio / Suno para prototipo | Productor musical para master final
```

### Música de campaña
```
Duración:   60s (completa) + 30s + 15s + loop infinito (fade in/out)
Formato:    WAV 48kHz/24bit master | MP3 320kbps distribución
Derechos:   Siempre verificar antes de uso comercial
            Opciones sin derechos: Epidemicsound, Artlist, Soundstripe, 
            o composición original con Udio/Suno
LUFS:       -14 LUFS para redes | -23 LUFS para broadcast
```

### Cuña de radio
```
Duración:   30s y 15s (estándar LATAM)
Formato:    WAV o MP3 320kbps
Sample rate: 44.1kHz o 48kHz
Versiones:  Con voz en off + música | Solo música como bumper
Guión:      Máximo 75 palabras para 30s (ritmo de locución estándar)
```

---
data_file: web-app-specs
last_updated: 2026-07-16
primary_source: W3C Web Standards + Apple HIG + Google Material Design 3 + WCAG 2.1
validity_period: 12 months
next_update_expected: 2027-07-16
notes: "Revisión de julio 2026: Core Web Vitals (LCP/INP/CLS), umbrales WCAG AA
        y guías de plataforma sin cambios estructurales desde el ciclo anterior."
---

# Datos: Especificaciones Web, Micrositios y Apps

## Performance web (Core Web Vitals)

```
LCP (Largest Contentful Paint):   < 2.5s   ← Como se siente que carga
INP (Interaction to Next Paint):  < 200ms  ← Qué tan responsive se siente
CLS (Cumulative Layout Shift):    < 0.1    ← Qué tanto "brinca" el layout

Objetivo: Google PageSpeed Insights > 90 en mobile y desktop
Herramienta: web.dev/measure o PageSpeed Insights
```

## Imágenes para web

```
Formato moderno:  WebP (30-35% más liviano que JPEG con misma calidad)
Fallback:         JPEG/PNG para navegadores sin soporte WebP
Hero images:      Máximo 200KB en WebP | Lazy load en imágenes below fold
Thumbnails:       Máximo 30-50KB
Retina display:   Proveer versiones @2x (doble resolución) para pantallas HiDPI
```

## Tipografía web

```
Tamaño mínimo body: 16px (WCAG y legibilidad mobile)
Line height:         1.5 mínimo para párrafos (WCAG 1.4.12)
Contraste mínimo:    4.5:1 para texto normal (WCAG AA)
                     3:1 para texto grande (>18px bold o >24px normal)
Fuentes web:         Google Fonts o Typekit | Siempre cargar solo los pesos usados
Font loading:        font-display: swap para evitar FOIT (flash invisible text)
```

## Accesibilidad — WCAG 2.1 AA (mínimo para toda pieza digital)

```
□ Contraste de texto: 4.5:1 normal | 3:1 grande
□ Alt text en TODAS las imágenes (si es decorativa: alt="")
□ Videos: subtítulos obligatorios | Transcripción recomendada
□ Navegación por teclado completa (Tab, Enter, Escape)
□ Focus visible en elementos interactivos
□ Sin contenido que parpadee más de 3 veces por segundo (riesgo epilepsia)
□ Formularios: labels asociados a inputs | Mensajes de error descriptivos
□ Touch targets mobile: mínimo 44x44px (iOS) / 48x48dp (Android)
□ Idioma del documento declarado en HTML (<html lang="es">)
```

## App Mobile — Guías de plataforma

### iOS (Apple Human Interface Guidelines)
```
Iconos:          1024x1024px PNG sin transparencia (App Store)
                 Múltiples tamaños en AppIcon.appiconset
Screenshots:     6.7" 1290x2796px | 5.5" 1242x2208px
Touch target:    44x44pt mínimo
Fuente:          San Francisco (sistema) | Custom fonts permitidas
Safe area:       Respetar notch y home indicator (variable por modelo)
```

### Android (Material Design 3)
```
Iconos:          512x512px PNG (Google Play)
                 Adaptive icon: 108x108dp (foreground + background)
Screenshots:     Mínimo 320px | Máximo 3840px
Touch target:    48x48dp mínimo
Feature graphic: 1024x500px (Google Play)
Fuente:          Roboto (sistema) | Custom fonts permitidas
```

### PWA (Progressive Web App)
```
Manifest icons: 192x192px y 512x512px (mínimo)
Splash screen:  Generado automáticamente desde manifest
Service worker: Obligatorio para instalación y offline
HTTPS:          Obligatorio para PWA
```

## Micrositios — Estructura recomendada

```
Máximo 5 secciones (más de 5 = abandono)
Hero:            50% de la pantalla viewport | CTA above fold en mobile
Velocidad:       Objetivo LCP < 1.5s en hero
Analytics:       GA4 configurado desde el día 1 del staging
Meta tags:       OG tags para sharing | Twitter Card
Favicon:         SVG (moderno) + ICO (fallback) + PNG 512x512
Robots:          Declarar si es indexable o no (noindex para campaña temporal)
```
