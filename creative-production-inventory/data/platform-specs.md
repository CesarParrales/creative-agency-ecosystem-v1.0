---
data_file: platform-specs
last_updated: 2026-07-16
primary_source: Meta, TikTok, Google, LinkedIn official specs + IAB, verificación web julio 2026
source_publication_date: 2026-07-16
validity_period: 3 months
next_update_expected: 2026-10-16
notes: "Verificar siempre en help.instagram.com, ads.tiktok.com/help, support.google.com/youtube antes de producción final."
---

# Datos: Especificaciones de Plataformas 2026

## META (Instagram + Facebook)

### Instagram Feed
```
Cuadrado:   1080x1080px | Ratio 1:1
Vertical:   1080x1350px | Ratio 4:5 — RECOMENDADO para feed
Horizontal: 1080x566px  | Ratio 1.91:1
Video:      3s-60min | MP4/MOV | H.264 | AAC audio

⚠️ Grid de perfil ahora rectangular (3:4): diseñar miniaturas
considerando el recorte 3:4 en el perfil, no el cuadrado 1:1.
```

### Instagram Stories y Reels
```
Dimensiones: 1080x1920px | Ratio 9:16
Zona segura: 250px desde arriba y abajo (UI de la app)
Stories:     Máx 60s por card (los videos más largos se segmentan)
Reels:       Estándar hasta 3min (cámara in-app); subidas desde galería
             hasta 20min en cuentas con el rollout más reciente
             Sweet spot de alcance: 7-30s
Formato:     MP4 | H.264 | AAC | 30fps mínimo
```

### TikTok
```
Dimensiones: 1080x1920px | Ratio 9:16 OBLIGATORIO
Duración:    Grabación in-app hasta 10min; subida desde galería hasta 60min
             Recomendados: 15s / 30s / 60s / 3min
Formato:     MP4/MOV | H.264 | AAC | 29.97-60fps
Zona segura: 150px arriba, 250px abajo
```

### TikTok Ads
```
In-Feed:     1080x1920px | 5-60s
TopView:     1080x1920px | Máx 60s — primer ad al abrir la app
Brand Takeover: imagen 3-5s / video 3-60s
```

### YouTube
```
Video:       1920x1080px mínimo | 3840x2160 recomendado | Ratio 16:9
Shorts:      1080x1920px | Ratio 9:16 | Máx 3min (desde octubre 2024);
             todo video vertical <3min se clasifica como Short
Thumbnail:   1280x720px | JPG/PNG | Máx 2MB
Bumper ad:   6s non-skippable
TrueView:    Saltable a los 5s | Mínimo 12s
```

### LinkedIn
```
Feed imagen: 1200x627px (landscape) | 1200x1200px (square)
Feed video:  256x144px mínimo | Máx 4096x2304px | 3s-30min
Sponsored:   igual que feed
```

### Google Display — Formatos IAB estándar
```
Medium Rectangle: 300x250px   ← el más importante, usar siempre
Leaderboard:      728x90px
Half Page:        300x600px
Wide Skyscraper:  160x600px
Mobile Banner:    320x50px
Large Mobile:     320x100px
Billboard:        970x250px
```

## OOH / DOOH

### Vallas tradicionales (Ecuador/LATAM)
```
Formatos comunes: 8x3m, 10x4m, 12.2x4.1m
Resolución:       150 DPI mínimo a escala real
Zona segura:      10% de margen en todos los lados
Entrega:          PDF/X-1a o TIFF sin compresión
```

### DOOH (pantallas digitales)
```
Centros comerciales: 1920x1080px | Loops 10-15s
Aeropuertos:         1920x1080px o 1080x1920px según orientación
Formato video:       MP4 | H.264 | Sin audio en la mayoría
Duración:            5-15s en loop
```

## Email
```
Ancho:     600px estándar | 700px máximo
Imágenes:  máximo 600px ancho | 72dpi
Peso:      <100KB total recomendado
GIF:       máximo 40KB para buena entrega
Testear:   Gmail, Outlook 2016-365, Apple Mail | iOS Mail, Gmail mobile
```
