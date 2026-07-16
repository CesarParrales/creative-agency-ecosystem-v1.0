---
data_file: platform-benchmarks
last_updated: 2026-07-16
primary_source: WordStream 2025, Statista, Meta Business, Google, LinkedIn Marketing Solutions; SEO/AEO actualizado con Seer Interactive, Ahrefs, BrightEdge y SparkToro (2026)
validity_period: 6 months
next_update_expected: 2027-01-16
agent_instruction: >
  AL LEER ESTE ARCHIVO: comparar next_update_expected contra la fecha actual.
  Si la fecha actual supera next_update_expected, declarar los datos como
  referencia histórica (Tier 4) y alertar al usuario antes de usarlos.
notes: >
  Revisión julio 2026: los benchmarks de paid media (Google, Meta, LinkedIn,
  TikTok, email) conservan el ciclo 2025 como referencia direccional — no se
  encontró un estudio consolidado más reciente de acceso público. La sección
  SEO fue reescrita con datos 2026 por el cambio estructural de AI Overviews.
---

# Datos: Benchmarks de Plataformas

⚠️ INSTRUCCIÓN: verificar vigencia contra la fecha actual antes de usar.
Estos datos tienen vida útil de 6 meses. Los benchmarks de plataformas
cambian con la competencia del mercado, la estacionalidad, y las
actualizaciones de algoritmos.

---

## Google Ads — Benchmarks 2025

```
CTR promedio por industria (search):
  Legal:               4.76%
  E-commerce:          3.58%
  Automotriz:          4.00%
  Finanzas:            3.27%
  Salud:               3.27%
  Servicios B2B:       2.55%
  Promedio general:    3.17%

CPC promedio por industria:
  Legal:               $6.75
  Finanzas:            $3.44
  Tecnología B2B:      $3.80
  E-commerce:          $1.16
  Automotriz:          $2.46
  Promedio general:    $2.69

Conversion rate promedio (search):
  Legal:               7.4%
  E-commerce:          2.8%
  Tecnología:          3.8%
  Promedio general:    4.2%

Quality Score objetivo: > 7 (impacta directamente el CPC)
```

## Meta Ads — Benchmarks 2025

```
CTR promedio (feed):
  E-commerce:          0.90%
  Retail:              1.59%
  Tecnología:          0.78%
  Automotriz:          0.80%
  B2B:                 0.78%
  Promedio general:    0.90%

CPM promedio (EEUU como referencia, ajustar por mercado):
  Feed Instagram:      $8.00-$12.00
  Stories:             $5.00-$8.00
  Reels:               $4.00-$7.00

Para Ecuador / LATAM: reducir 60-70% vs. benchmark EEUU
  Meta Ecuador NSE promedio: $1.50-$4.00 CPM
  Meta Ecuador NSE A/B:      $16-$22 CPM

Frequency objetivo: 2-4 (mayor = fatiga)
Video view rate objetivo: > 25% (3-second views)
```

## LinkedIn Ads — Benchmarks 2025

```
CTR promedio:          0.44-0.65%
CPM promedio:          $6.00-$11.00
CPL promedio B2B:      $75-$200 (varía por industria)
Open rate Message Ads: > 30% (objetivo)
Lead Gen Form rate:    12-13% (conversión promedio)

Audiencia mínima recomendada por ad set: 50,000 personas
```

## TikTok Ads — Benchmarks 2025

```
CPM promedio global:   $3.00-$8.00
CTR promedio:          1.0-3.0%
Video view rate (6s):  > 30% objetivo
CPV promedio:          $0.10-$0.30

Para Ecuador: CPM estimado $1.80-$5.00
```

## Email Marketing — Benchmarks 2025

```
Open rate promedio por industria:
  E-commerce:          17.1%
  B2B general:         21.3%
  Servicios financieros: 18.4%
  Marketing/agencias:  16.9%
  Promedio general:    19.7%

Click rate promedio:
  E-commerce:          2.7%
  B2B:                 3.1%
  Promedio general:    2.6%

Unsubscribe rate aceptable: < 0.5%
Bounce rate objetivo:       < 2%
```

## SEO — Benchmarks de CTR por posición (actualizado 2026)

```
⚠️ CAMBIO ESTRUCTURAL: el CTR por posición ya no predice tráfico por sí solo.
El factor determinante es si la query dispara un AI Overview.

CTR por posición SIN AI Overview (referencia Backlinko/Ahrefs):
  Posición 1:  ~26-27%
  Posición 2:  ~12-16%
  Posición 3:  ~7-11%
  Posición 4-5: ~5-8%
  Posición 6-10: 2-4%
  Página 2+:   < 1%

Impacto de AI Overviews (datos 2025-2026):
  Cobertura: ~48% de las queries rastreadas disparan AI Overview
             (BrightEdge, febrero 2026)
  Supresión de CTR en posición 1: -58% cuando hay AIO (Ahrefs, dic 2025)
  CTR orgánico con AIO presente: cayó a 1.3% en dic 2025 y rebotó a 2.4%
             en feb 2026 (Seer Interactive, 25.1M impresiones)
  Zero-click: ~65% de las búsquedas de Google terminan sin clic;
             ~83% cuando hay AI Overview (SparkToro/Datos, Semrush)

La nueva economía de la citación (AEO/GEO):
  Marcas citadas dentro del AI Overview ganan 35-120% más clics orgánicos
    por impresión que las no citadas en la misma SERP (Seer Interactive 2026).
  El tráfico referido desde motores de IA convierte 4-9x mejor que el
    orgánico tradicional (Loganix/Seer, abril 2026 — dato direccional).
  Prioridad de auditoría GEO: páginas de comparación (disparan AIO en ~95%)
    y de formato pregunta (~86%).

Featured Snippet: 35-43% CTR (dato del ciclo 2025, en revisión por AIO)
```

---
data_file: seo-ranking-factors
last_updated: 2026-07-16
primary_source: Google Search Documentation + SEMrush Ranking Factors Study 2024 + estudios GEO/AEO 2026 + observación de mercado
validity_period: 12 months
next_update_expected: 2027-07-16
---

# Datos: Factores de Ranking SEO 2026

## Nueva disciplina obligatoria: GEO / AEO

```
La optimización para motores generativos (GEO) y de respuesta (AEO) dejó
de ser opcional: 43% de los marketers ya implementan estrategias GEO,
frente a casi cero en 2025 (Goodfirms 2026). El objetivo cambia de la
posición en la lista de enlaces a la CITACIÓN dentro de la respuesta de IA.

Factores que favorecen la citación en AI Overviews y LLMs:
  □ E-E-A-T reforzado — los sistemas de IA lo usan como filtro de confianza
  □ Estructura de respuesta directa (párrafo-respuesta al inicio de la página)
  □ Datos originales, cifras citables y definiciones claras
  □ Schema markup y contenido con formato pregunta/comparación
  □ Menciones de marca consistentes en fuentes que los LLMs indexan
```

## Factores confirmados por Google (orden de impacto estimado)

```
CONTENIDO (el más importante):
  □ Relevancia y completitud para la intención de búsqueda
  □ E-E-A-T: Experience, Expertise, Authoritativeness, Trustworthiness
  □ Frescura del contenido (para queries time-sensitive)
  □ Profundidad vs. superficialidad del tratamiento del tema
  □ Contenido original con perspectiva propia (no solo curaduría)

TÉCNICO:
  □ Core Web Vitals (LCP, INP, CLS)
  □ Mobile-first indexing (Google indexa la versión mobile primero)
  □ HTTPS (ranking signal confirmado)
  □ Velocidad de carga
  □ Structured data / schema markup

AUTORIDAD:
  □ Backlinks de dominios relevantes y con autoridad
  □ Menciones de marca (linked y unlinked)
  □ Señales de entidad (Knowledge Graph, Wikipedia, LinkedIn)

EXPERIENCIA DE USUARIO (señales indirectas):
  □ Click-through rate desde SERP
  □ Tiempo en página
  □ Tasa de rebote (en contexto — no es señal directa)
  □ Navegación entre páginas del sitio

FACTORES QUE GOOGLE NIEGA PERO LA INDUSTRIA OBSERVA:
  □ Interacciones en redes sociales (correlación, no causalidad)
  □ Antigüedad del dominio (marginal)
```

## Lo que YA NO funciona (prácticas obsoletas o penalizadas)

```
❌ Keyword stuffing (repetir la keyword en exceso)
❌ Compra masiva de backlinks de baja calidad
❌ Thin content / contenido generado masivamente sin valor
❌ Cloaking (mostrar contenido distinto a Google que a usuarios)
❌ Exact-match domains como señal de ranking (perdió efecto ~2012)
❌ Meta keywords (ignorado desde 2009)
❌ Artículos de directorio de baja calidad para backlinks
```
