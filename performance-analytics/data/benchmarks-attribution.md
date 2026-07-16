---
data_file: channel-benchmarks
last_updated: 2026-07-16
primary_source: WordStream 2025, Meta Business, Google, Mailchimp, HubSpot, Statista
validity_period: 6 months
next_update_expected: 2027-01-16
agent_instruction: >
  AL LEER ESTE ARCHIVO: comparar next_update_expected contra la fecha actual.
  Si la fecha actual supera next_update_expected, declarar como referencia
  histórica (Tier 4) y alertar al usuario antes de usar para evaluación.
  Los benchmarks de plataformas cambian con la competencia del mercado.
notes: >
  Revisión julio 2026: los rangos conservan el ciclo 2025 como referencia
  direccional — no se encontró un estudio consolidado más reciente de acceso
  público que los reemplace. Declarar siempre como estimados orientativos;
  los benchmarks propios del cliente prevalecen sobre estos rangos.
---

# Datos: Benchmarks de Performance por Canal

⚠️ Verificar vigencia contra fecha actual antes de usar.
Los benchmarks varían por industria, mercado, estacionalidad y formato.
Siempre comparar primero contra benchmarks propios históricos si existen.

---

## Meta Ads (Facebook + Instagram)

```
CTR promedio por formato:
  Feed imagen:    0.90%  ← benchmark general
  Feed video:     1.20%
  Stories:        0.60%
  Reels:          1.50%

  Por encima del benchmark: señal positiva de creativo
  Por debajo del 50% del benchmark: revisar hook y segmentación

CPM promedio (referencia EEUU — ajustar por mercado):
  Feed Instagram: $8.00-$12.00
  Stories:        $5.00-$8.00
  Reels:          $4.00-$7.00

Ecuador / LATAM (estimados Mentinno/mercado 2025):
  NSE promedio:   $1.50-$4.00 CPM
  NSE A/B:        $16-$22 CPM

Frecuencia objetivo:
  Awareness:      2-4 (óptimo) / > 7 = saturación
  Retargeting:    1-2 / > 5 = molestia

VTR (video view rate):
  3 segundos:     > 30% (objetivo mínimo)
  25%:            > 25%
  Completo < 30s: > 25%
  Completo > 30s: > 15%

Conversion rate de landing (de click Meta a conversión):
  E-commerce:     2-4%
  Lead gen:       5-15% (varía por oferta y fricción)
```

## Google Ads — Search

```
CTR por posición (todos los sectores):
  Posición 1:     5-10%
  Posición 2-3:   3-6%
  Posición 4-7:   2-4%

CTR por industria (posición 1 aproximada):
  Legal:          4.76%
  Automotriz:     4.00%
  E-commerce:     3.58%
  Salud:          3.27%
  Finanzas:       3.27%
  B2B servicios:  2.55%

CPC promedio por industria:
  Legal:          $6.75
  Finanzas:       $3.44
  Tecnología B2B: $3.80
  E-commerce:     $1.16
  Automotriz:     $2.46
  Promedio:       $2.69

Conversion rate (de click a conversión):
  Legal:          7.4%
  E-commerce:     2.8%
  Tecnología:     3.8%
  Promedio:       4.2%

Quality Score objetivo: > 7
  < 5: intervención necesaria (CPC sube 200-400%)
```

## Google Ads — Display y YouTube

```
Display:
  CTR promedio:  0.05-0.1% (mucho más bajo que search — es awareness)
  CPM:           $2.00-$5.00
  Conversion rate: 0.5-1%

YouTube (TrueView skippable):
  View rate:     25-30% (% que no saltó)
  CPV:           $0.03-$0.10
  CTR (del video a la landing): 0.5-1%

YouTube (non-skippable bumper 6s):
  Completions:   100% (por definición)
  CPM:           $8.00-$15.00
```

## TikTok Ads

```
CPM global:      $3.00-$8.00
Ecuador estimado: $1.80-$5.00
CTR:             1.0-3.0%
VTR (video completo): 25-35%
Engagement rate: 3-9% (orgánico) / 1-3% (paid)
CPV:             $0.10-$0.30
```

## LinkedIn Ads

```
CTR promedio:    0.44-0.65%
CPM:             $6.00-$11.00
CPL B2B:         $75-$200 (varía por industria)
Lead Gen Form conversion rate: 12-13%
Open rate Message Ads: > 30% (objetivo)
Audiencia mínima: 50,000 personas por ad set
```

## Email Marketing

```
Open rate por industria (2025):
  E-commerce:          17.1%
  B2B general:         21.3%
  Finanzas:            18.4%
  Marketing/agencias:  16.9%
  Educación:           22.0%
  Promedio:            19.7%

Click rate:
  Promedio general:    2.6%
  B2B:                 3.1%
  E-commerce:          2.7%

CTOR (click to open rate):
  Objetivo:            > 10%

Tasas de salud de lista:
  Unsubscribe < 0.5%
  Bounce < 2%
  Spam < 0.08%
```

## SEO — CTR por posición orgánica

```
Posición 1:      27.6%
Posición 2:      15.8%
Posición 3:      11.0%
Posición 4-5:    7-8%
Posición 6-10:   2-4%
Página 2+:       < 1%
Featured Snippet: 35-43%
AI Overview:     reduce CTR orgánico 15-30% en queries afectadas
```

---
data_file: attribution-models
last_updated: 2025-05-01
primary_source: Google Analytics documentation + IAB Attribution Standards + observación de mercado
validity_period: 24 months
next_update_expected: 2027-05-01
---

# Datos: Modelos de Atribución

## Los modelos principales

### Last Click (Último clic)
```
Cómo funciona: 100% del crédito al último canal tocado antes de la conversión
Ventaja:       Simple, fácil de implementar, muestra quién cierra
Problema:      Ignora completamente todos los canales que influyeron antes
               Sobrevalora canales de conversión (search, retargeting)
               Subvalora canales de awareness (display, social, TV)
Cuándo usar:   Ciclos de compra muy cortos (< 1 día)
               Cuando solo hay un canal activo
NO usar cuando: Hay múltiples canales que actúan en el funnel
```

### First Click (Primer clic)
```
Cómo funciona: 100% del crédito al primer canal que tocó al usuario
Ventaja:       Muestra qué genera el descubrimiento de la marca
Problema:      Ignora todo el trabajo de los canales que nutren y cierran
Cuándo usar:   Para entender qué canal genera descubrimiento
               Para presupuestos de awareness
```

### Linear
```
Cómo funciona: Crédito igual a todos los canales en el camino
Ventaja:       Reconoce la contribución de todos los canales
               Direccionalmente más honesto que first/last click
Problema:      Sobrevalora canales de bajo impacto si estuvieron presentes
Cuándo usar:   Como punto de partida para análisis multi-touch
               Cuando no hay datos suficientes para data-driven
```

### Time Decay (Decaimiento temporal)
```
Cómo funciona: Más crédito a los canales más cercanos a la conversión
Ventaja:       Razonable para ciclos de compra cortos-medios
Problema:      Subvalora el canal que generó el descubrimiento inicial
Cuándo usar:   Ciclos de compra de 1-7 días
```

### Data-Driven (Basado en datos)
```
Cómo funciona: ML distribuye el crédito según patrones reales de conversión
Ventaja:       El más preciso cuando hay suficiente volumen de datos
Problema:      Requiere mínimo 300 conversiones/mes para ser estadísticamente válido
               Es una caja negra — no se puede explicar fácilmente
Cuándo usar:   Cuentas con alto volumen de conversiones
               Cuando GA4 tiene datos suficientes para el modelo
```

## El problema de la sobreatribución de plataformas

```
Por qué Meta siempre reportará más conversiones de las reales:
  Ventana de atribución predeterminada de Meta: 7 días post-click + 1 día post-view
  Esto significa: si alguien vio un ad de Meta un lunes y compró el domingo,
  Meta se atribuye esa venta — aunque el usuario haya buscado en Google,
  leído un blog, y recibido un email antes de comprar.

Por qué Google hace lo mismo:
  Google Search se atribuye conversiones de usuarios que buscaron
  la marca después de haberla visto en otros canales (branded search).
  La búsqueda de marca no es descubrimiento — es consecuencia del awareness.

La solución práctica:
  1. Reducir la ventana de atribución de Meta a 1 día click / 0 view
     para ver el impacto real de conversión directa
  2. Usar GA4 como fuente única de verdad y comparar con las plataformas
  3. Declarar siempre qué modelo se usó en el reporte
  4. Nunca sumar las conversiones de cada plataforma — siempre hay solapamiento
```

## Recomendación por tipo de negocio

```
E-commerce con ciclo corto (< 3 días):
  → Last-click como baseline + Linear para entender el funnel completo

B2B con ciclo largo (semanas/meses):
  → Linear + First-click para entender generación de pipeline
  → Data-driven si el volumen lo permite

Lead generation:
  → Linear como punto de partida
  → Ajustar según datos del CRM (¿qué canal genera leads que cierran?)

Awareness brand campaigns:
  → No usar ningún modelo de conversión last-click
  → Medir con brand lift studies y búsquedas orgánicas de marca
```
