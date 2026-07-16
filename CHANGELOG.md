# Changelog — Creative Agency Ecosystem

Todas las versiones significativas del ecosistema se documentan aquí.
Formato: [Versión] — Fecha — Descripción

---

## [1.1.0] — Julio 2026

### Configuración del agente (CLAUDE.md / AGENTS.md / .cursorrules)
- Se eliminaron los bloques duplicados de skills (performance-analytics,
  brand-management, content-strategy, pr-management, influencer-strategy,
  primary-research, crm-lifecycle aparecían dos veces).
- Se corrigieron las referencias huérfanas al protocolo de Ryze: la regla de
  entrada ahora apunta a `market-intelligence/references/00-context-protocol.md`.
- Se corrigieron los nombres de archivos de datos de creative-production-inventory
  (los inexistentes `genai-suites.md` y `design-trends-current.md` ahora
  referencian `genai-trends-influencer.md` y `video-audio-web-specs.md`).

### Datos actualizados con fuentes 2026
- `media-planning/data/global-ecosystems.md` — Digital 2026 Mid-Year Global
  Update (abril 2026): 6.12B internautas, 5.79B identidades sociales, ranking
  de plataformas por uso real, sección nueva de IA generativa.
- `media-planning/data/ecuador-andean.md` — DataReportal Digital 2026 Ecuador
  (octubre 2025): 15.4M internautas, tabla completa de ad reach por plataforma,
  contexto de Mentinno Insights 2026 (IA supera a display como fuente de tráfico).
- `media-planning/data/latam-regions.md` — dato marco 2026: USD 50.1B de
  inversión digital proyectada y tendencias eMarketer 2026.
- `creative-production-inventory/data/platform-specs.md` — Reels hasta 3-20min,
  Shorts hasta 3min, TikTok hasta 60min por subida, grid de perfil 3:4.
- `creative-production-inventory/data/genai-trends-influencer.md` — panorama de
  video generativo julio 2026 (Veo 3.1, Kling 3.0, Runway Gen-4.5, retiro de
  Sora) y tendencias de diseño 2026 (imperfección intencional, Cloud Dancer).
- `prompt-engineer/data/routing-suites-models.md` — lista de modelos
  razonadores julio 2026 (GPT-5.6, Claude Fable 5 / Opus 4.8 / Sonnet 5,
  Gemini 3.x, DeepSeek V4, open-weight).
- `market-intelligence/data/benchmarks-seo.md` — sección SEO reescrita con el
  cambio estructural de AI Overviews (48% de cobertura, zero-click ~65-83%,
  economía de la citación, disciplina GEO/AEO).

### Datos revalidados con notas de vigencia
- `media-planning/data/global-markets.md` — patrones estructurales validados
  contra Digital 2026; cifras puntuales conservan ciclo 2025 con advertencia.
- `creative-production-inventory/data/video-audio-web-specs.md` — estándares
  técnicos (broadcast, LUFS, Core Web Vitals, WCAG) sin cambios.
- `performance-analytics/data/benchmarks-attribution.md`,
  `influencer-strategy/data/benchmarks-legal.md`,
  `content-strategy` (benchmarks orgánicos), `crm-lifecycle` (plataformas),
  `project-ops` (timelines), `brand-strategy` (herramientas competitivas) —
  rangos del ciclo 2025 declarados como referencia direccional; los datos
  propios del cliente siempre prevalecen.

---

## [1.0.0] — Mayo 2026

### Skills incluidas (22)

**Cadena estratégica creativa**
- `brand-strategy` v1.0.0 — Diagnóstico, posicionamiento, plataforma de marca, brief estratégico
- `advertising-insight` v1.0.0 — Insight del consumidor, tensión humana, contexto cultural
- `neurocreativity` v1.0.0 — Concepto creativo validado por neurociencia del consumidor
- `full-stack-marketing` v1.0.0 — Estrategia de marketing para cualquier categoría y mercado
- `media-planning` v3.0.0 — Plan de medios digital y 360° con conciencia de fecha y datos de Ecuador (Mentinno Abril 2025)
- `creative-production-inventory` v1.0.0 — Inventario de piezas, specs, suites de IA generativa

**Inteligencia y análisis**
- `market-intelligence` v1.0.0 — Reemplaza Ryze AI skills con arquitectura del ecosistema
- `performance-analytics` v1.0.0 — Análisis cross-canal, normalización, diagnóstico, reporting
- `primary-research` v1.0.0 — Encuestas, entrevistas en profundidad, focus groups, síntesis

**Gestión de agencia y cliente**
- `client-management` v1.0.0 — Onboarding, brief oficial, aprobaciones, scope, comunicaciones
- `project-ops` v1.0.0 — Timelines, asignación, tracking, estimación, retrospectivas
- `agency-deck` v1.0.0 — Presentaciones ejecutivas basadas en outputs del ecosistema
- `brand-management` v1.0.0 — Auditoría de consistencia, aprobación de materiales, guidelines

**Canales y especialidades**
- `content-strategy` v1.0.0 — Pilares, calendario editorial, canales, comunidad, métricas
- `pr-management` v1.0.0 — Comunicados, relaciones con medios, PR digital, crisis, voceros
- `influencer-strategy` v1.0.0 — Estrategia, calificación, brief, contratos, ROI real
- `crm-lifecycle` v1.0.0 — Arquitectura CRM, scoring, lifecycle, automatizaciones, ventas

**Optimización y calidad**
- `prompt-engineer` v1.0.0 — Optimización de prompts para suites del ecosistema
- `writing-standards` v1.0.0 — Estándar gramatical transversal (aplica a todos los outputs)
- `deep-verification` v1.0.0 — Verificación de datos, jerarquía de fuentes, auditoría
- `humanizer` v1.0.0 — Calibración de registro, eliminación de patrones de IA

**Desarrollo**
- `software-engineering-sdlc` v1.0.0 — SDLC completo para productos digitales

### Archivos de configuración
- `CLAUDE.md` — Configuración del agente con conciencia de fecha y estándar de escritura
- `AGENTS.md` — Alias para Windsurf
- `.cursorrules` — Alias para Cursor

---

## Próximas actualizaciones planificadas

### Data files con vencimiento próximo
- `prompt-engineer/data/routing-suites-models.md` (modelos razonadores) — vence septiembre 2026 (la lista cambia frecuentemente)
- `media-planning/data/ecuador-andean.md` — vence octubre 2026 (descargar el PDF de Mentinno para detalle local por provincia y NSE)
- `creative-production-inventory/data/platform-specs.md` — vence octubre 2026
- `creative-production-inventory/data/genai-trends-influencer.md` (suites genai) — vence noviembre 2026
- `creative-production-inventory/data/genai-trends-influencer.md` (tendencias de diseño) — vence diciembre 2026
- `media-planning/data/global-ecosystems.md` — vence enero 2027 (esperar Digital 2027 Global Overview)
- Benchmarks de paid media (`market-intelligence`, `performance-analytics`, `influencer-strategy`, `content-strategy`) — vencen enero 2027; buscar estudios consolidados 2026 (WordStream/LocaliQ, Influencer Marketing Hub) cuando estén disponibles

### Deuda de datos declarada
- Los perfiles por país de `media-planning/data/global-markets.md` y
  `latam-regions.md` conservan cifras del ciclo Digital 2025; actualizar
  país por país con los informes Digital 2026 cuando un brief lo requiera.
- Los benchmarks de CPM/CPC de Ecuador conservan estimados de abril 2025;
  reemplazar con datos reales de campaña del cliente cuando existan.
