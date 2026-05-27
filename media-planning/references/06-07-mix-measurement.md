# Módulo 06 · Mix de Medios, Asignación y Plan Táctico — CAPA DE LÓGICA

## Dependencias de datos (verificar antes de usar)
Este módulo usa benchmarks de CPM/CPC que viven en los archivos de datos.
Antes de aplicar cualquier número, confirmar la jerarquía de fuentes:
  1. ¿Hay datos del cliente en data/client-sources.md? → Usar esos (Tier 1)
  2. ¿Hay estudios en data/injected-research.md? → Usar esos (Tier 2)
  3. Solo si no hay Tier 1 ni Tier 2: usar benchmarks de los archivos de datos (Tier 3)
  4. Si los datos de Tier 3 tienen >12 meses: declararlo explícitamente (Tier 4)

## Propósito
Construir la arquitectura del plan de medios: roles de canal, distribución de presupuesto, timing, y el output entregable al cliente.

---

## 6.1 El rol de cada canal en el funnel

```
ALCANCE MASIVO (parte superior del funnel — awareness):
  TV abierta, YouTube (non-skippable), OOH masivo, TikTok In-Feed (alcance)
  Meta Advantage+ (awareness), Radio, CTV (mercados desarrollados)
  → Maximizar alcance único (reach), no frecuencia
  → KPI: CPM, Reach, Frequency, Brand Recall

CONSIDERACIÓN (mitad del funnel):
  YouTube (skippable TrueView), Instagram Stories/Reels,
  TikTok TopView/Branded Hashtag, Facebook/IG Video Feed,
  Programmatic Display (contextual), Spotify Audio Ads
  → Construir intención y familiaridad
  → KPI: View Rate, CTR, Engagement Rate, Video Completion Rate

CONVERSIÓN (parte baja del funnel — acción):
  Google Search (SEM — captura demanda activa),
  Meta Dynamic Ads, Retargeting programmatic,
  Google Performance Max, TikTok Lead Gen,
  E-mail marketing, WhatsApp Business, Influencer + CTA
  → Maximizar conversiones al menor costo
  → KPI: CPL, CPA, ROAS, Conversión Rate

RETENCIÓN / FIDELIZACIÓN:
  E-mail / SMS / Push notifications, WhatsApp Business,
  Retargeting de clientes, Loyalty programs, LinkedIn (B2B)
  → Aumentar frecuencia de compra y LTV
  → KPI: Retention Rate, Repeat Purchase, CLV, NPS
```

---

## 6.2 Regla de distribución base (Binet & Field — IPA Data)

```
Distribución recomendada para marcas establecidas:
  60% → Brand building (canales emocionales, largo plazo, reach)
  40% → Sales activation (performance, conversión, corto plazo)

Modificadores según situación:
  Lanzamiento de marca nueva      → 70-80% brand / 20-30% performance
  Marca establecida en peak sales → 50% brand / 50% performance
  Campaña solo de activación      → 100% performance (con riesgo de erosión de marca)
  B2B con ciclo largo             → 70% thought leadership / 30% lead gen

⚠️ Error más costoso en medios: invertir solo en performance → gana a corto plazo,
   destruye brand equity a largo plazo. Las marcas que solo hacen performance
   necesitan subir presupuesto cada año para mantener el mismo resultado.
```

---

## 6.3 Distribución de presupuesto por escenario de mercado

### Escenario 1: Ecuador — Awareness masivo (NSE C-D, target 25-55)
```
Distribución sugerida:
  30% TV abierta (Ecuavisa / TC)    → Mayor alcance bruto en NSE C-D
  25% Facebook + Instagram          → Frecuencia y segmentación
  20% TikTok                        → Alcance jóvenes + momentum
  15% YouTube (non-skip)            → Brand recall, storytelling
  10% OOH (Quito + Guayaquil)       → Refuerzo físico de marca

Justificación:
  En NSE C-D Ecuador, TV abierta puede alcanzar 60-70% del target efectivamente.
  Digital complementa y añade frecuencia con segmentación imposible en TV.
```

### Escenario 2: Ecuador — Lanzamiento digital (NSE A-B, target 22-45)
```
Distribución sugerida:
  35% Meta (IG + FB)               → Segmentación precisa NSE A-B
  25% YouTube (skippable + preroll) → Storytelling y brand affinity
  20% TikTok                        → Alcance bajo 35
  10% Spotify Audio                 → NSE alto en horario commute
  10% OOH premium                   → González Suárez, Cumbayá, Samborondón

Justificación:
  Target NSE alto en Ecuador consuma muy poco TV abierta.
  El mix digital + OOH premium llega más eficientemente a ese segmento.
```

### Escenario 3: LATAM regional (Brasil + México + Colombia)
```
Distribución sugerida por país (cada mercado requiere plan propio):
  Brasil:    35% Meta / 20% YouTube / 20% TikTok / 15% Programmatic / 10% TV paga
  México:    30% Meta / 25% YouTube / 20% TikTok / 15% TV (Televisa) / 10% OOH
  Colombia:  35% Meta / 20% YouTube / 20% TikTok / 15% Programmatic / 10% Radio

Error a evitar:
  Usar el mismo CPM benchmark para los 3 mercados.
  Brasil tiene CPMs hasta 3-4x más altos que Ecuador o Bolivia.
```

### Escenario 4: Europa (UK/Alemania/España)
```
UK / Alemania:
  40% Digital (YouTube + Meta + Programmatic)
  20% CTV (streaming ads — Hulu equiv., BVOD)
  20% Podcast / Audio digital
  10% OOH / DOOH
  10% Search (SEM)

España:
  35% Meta (FB + IG)
  25% YouTube
  15% TikTok (alta penetración en <35)
  15% TV (A3, Telecinco — aún relevantes para masivo)
  10% OOH (Madrid, Barcelona)

GDPR Note: Todo plan europeo requiere estrategia de first-party data
          y consentimiento. El retargeting sin cookie consent es ilegal.
```

---

## 6.4 Timing y flight de campaña

```
CAMPAÑA CONTINUA (siempre activa, bajo peso):
  Ideal para: marcas de alta frecuencia de compra (FMCG, servicios recurrentes)
  Mantiene salience sin picos de costo
  El cerebro consolida mejor recuerdos con exposición espaciada (memory encoding)

CAMPAÑA EN BURST (intensidad alta, períodos específicos):
  Ideal para: lanzamientos, estacionalidad, eventos
  Mayor alcance único en menos tiempo
  Riesgo: se olvida rápido si no hay mantenimiento posterior

CAMPAÑA PULSADA (burst + mantenimiento):
  Recomendada para la mayoría de situaciones
  Pico de lanzamiento → mantenimiento de frecuencia mínima → pico de activación

Frecuencia efectiva por objetivo:
  Awareness de marca nueva:     7-10 impactos (GRP base)
  Consideración:                3-5 impactos con mensaje relevante
  Conversión:                   2-3 impactos en retargeting (después pierden efecto)
  Retención:                    1-2 impactos/semana para top-of-mind
```

---

## 6.5 Output del plan de medios — Formato entregable

```markdown
## PLAN DE MEDIOS — [MARCA] · [MERCADO] · [PERÍODO]

### Resumen ejecutivo
- Objetivo: [...]
- Presupuesto total: $[X]
- Alcance estimado: [X% del target]
- Impresiones totales: [X millones]
- Período: [Fecha inicio – Fecha fin]

### Mix de medios

| Canal | Rol | Budget | % | KPI | Estimado |
|-------|-----|--------|---|-----|---------|
| Meta FB+IG | Consideración + Conversión | $X | XX% | CPL | $X |
| YouTube | Awareness + Brand | $X | XX% | VTR, Reach | X% |
| TikTok | Alcance + Engagement | $X | XX% | Impresiones | XM |
| Google SEM | Conversión | $X | XX% | CPC, ROAS | X:1 |
| TV abierta | Alcance masivo | $X | XX% | GRPs | XX |
| OOH | Salience | $X | XX% | Impactos | XM |
| **TOTAL** | | **$X** | **100%** | | |

### Calendario de activación (Flight chart)

| Canal | Semana 1 | Semana 2 | Semana 3 | Semana 4 | ... |
|-------|---------|---------|---------|---------|-----|
| Meta | ████ | ████ | ██ | ██ | |
| TV | ████ | ████ | | | |
| OOH | ████ | ████ | ████ | ████ | |

### Lo que el cliente no ve — Recomendaciones estratégicas
[Lo que los datos y el mercado revelan más allá del brief]

### Métricas de seguimiento semanal
[KPIs a revisar con cadencia y umbrales de alerta]

### Fuentes utilizadas en este plan
Tier 1 (datos del cliente): [especificar o "no disponibles"]
Tier 2 (estudios entregados): [especificar o "no disponibles"]
Tier 3 (referencia de la skill): [We Are Social Digital 2025 / Mentinno 2025 / etc.]
Tier 4 (datos históricos): [especificar si aplica]
Estimados sin fuente específica: [declarar]
```

---

---

# Módulo 07 · Métricas y Medición

## 7.1 KPIs por objetivo — No confundir vanity metrics con business metrics

```
AWARENESS:
  ✓ Alcance único (Reach)
  ✓ Frecuencia promedio
  ✓ Impresiones totales
  ✓ Video View Rate (VVR) / Completion Rate
  ✓ Brand Recall (encuesta post-campaña — costoso pero real)
  ✗ Likes, comentarios (no miden awareness, miden aprobación)

CONSIDERACIÓN:
  ✓ CTR (Click-Through Rate)
  ✓ Tiempo en el sitio / páginas por sesión
  ✓ Engagements significativos (saves, shares, replies)
  ✓ Búsquedas orgánicas de marca (Google Trends)
  ✗ Impresiones sin CTR context

CONVERSIÓN:
  ✓ CPA (Costo por Adquisición)
  ✓ CPL (Costo por Lead)
  ✓ ROAS (Return on Ad Spend) = Ingresos / Inversión
  ✓ Tasa de conversión del landing page
  ✗ Número de clicks sin conversión track

RETENCIÓN:
  ✓ Frecuencia de recompra
  ✓ Churn Rate
  ✓ Customer Lifetime Value (CLV)
  ✓ NPS (Net Promoter Score)
```

## 7.2 Benchmarks de referencia por mercado (2025)

```
Ecuador / LATAM pequeño:
  Meta CPM (awareness): $1.50 – $4.00 USD
  Meta CPC: $0.25 – $0.80 USD
  Google SEM CPC (competitivo): $0.50 – $2.50 USD
  TikTok CPM: $1.80 – $5.00 USD
  YouTube CPV (cost per view): $0.01 – $0.04 USD

Brasil / México (mercados grandes LATAM):
  Meta CPM: $3.00 – $8.00 USD (más caro por mayor competencia)
  Google SEM: $0.80 – $4.00 USD

Europa Occidental:
  Meta CPM: $6.00 – $18.00 USD (GDPR eleva costos)
  Google SEM: $1.50 – $8.00 USD

EEUU:
  Meta CPM: $8.00 – $25.00 USD
  Google SEM: $2.00 – $15.00 USD (alta competencia por keywords)
  CTV CPM: $25.00 – $50.00 USD

⚠️ Estos son rangos orientativos. Los CPMs varían significativamente
   por industria, estacionalidad, calidad del creative, y targeting.
   Los benchmarks propios del cliente siempre superan a estos como referencia.
```

## 7.3 Attribution — El problema real del multi-touch

```
El problema:
  Un usuario ve un anuncio en TikTok → busca en Google → hace clic en un
  anuncio de Meta → convierte. ¿A qué canal se le atribuye la venta?

Modelos de atribución:
  Last-click: todo al último toque → sobrevalora performance, subvalora awareness
  First-click: todo al primer toque → sobrevalora branding
  Linear: distribuye equitativamente → direccionalmente correcto
  Data-driven: ML distribuye según patrones reales → mejor si hay volumen suficiente

Recomendación para LATAM / mercados en desarrollo:
  Usar al menos 2 modelos y comparar para identificar la brecha
  Complementar con encuestas de "¿cómo nos conociste?"
  Brand lift studies en Facebook/YouTube para medir impacto de awareness real

Para Ecuador específicamente:
  Google Analytics 4 + Meta Pixel + UTMs en todos los links
  WhatsApp como último paso no se trackea automáticamente → crear forms/landing
  pages intermedios para capturar la fuente
```

## 7.4 Dashboard de seguimiento semanal — Elementos mínimos

```
□ Inversión ejecutada vs. planificada (pacing)
□ Impresiones / alcance acumulado
□ CPM promedio por canal (alerta si sube >20% del benchmark)
□ CTR por canal (alerta si cae >30% del baseline)
□ Conversiones totales y CPA/CPL actual
□ ROAS si aplica
□ Frecuencia de exposición (alerta si supera 8-10 para un mismo usuario)
□ Top 3 creativos por performance (para optimización semanal)
□ Cambios de distribución recomendados basados en datos de la semana

Frecuencia de revisión:
  Días 1-7:   Diaria (optimizar encendido)
  Semana 2-4: 2 veces por semana
  Mes 2+:     Semanal
```
