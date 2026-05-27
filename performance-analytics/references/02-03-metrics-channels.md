# Módulo 02 · Jerarquía de Métricas

## Propósito
Establecer qué métricas importan, en qué orden, y cuáles son señales
de actividad vs. señales de negocio real. Ningún análisis debe comenzar
por las métricas más fáciles de mostrar — debe comenzar por las que
conectan con el objetivo de negocio.

---

## 02.1 La pirámide de métricas

```
NIVEL 1 — MÉTRICAS DE NEGOCIO (las que importan)
  Estas conectan directamente con los objetivos del negocio.
  Sin estas, el análisis es incompleto.

  Revenue / ventas atribuidas
  Leads calificados generados (MQL/SQL)
  Costo por adquisición (CPA) real
  ROAS verificado (con datos de CRM, no solo de plataforma)
  Retorno sobre inversión total de la campaña
  Nuevos clientes adquiridos
  Tasa de retención / churn si aplica

NIVEL 2 — MÉTRICAS DE CANAL (indicadores intermedios)
  Miden la eficiencia del canal para llegar al Nivel 1.
  Útiles para diagnóstico. No para evaluar el éxito.

  CTR (Click-Through Rate)
  CPC (Costo por Click)
  CPM (Costo por Mil Impresiones)
  VTR (Video View Rate / ThruPlay)
  Tasa de conversión de click a lead/venta
  Frecuencia de exposición
  Quality Score (Google Ads)

NIVEL 3 — MÉTRICAS DE ACTIVIDAD (contexto, no conclusiones)
  Miden que algo pasó. No miden si fue útil.
  Presentarlas sin contexto es la definición de vanity metric.

  Impresiones
  Alcance
  Seguidores ganados
  Likes / comentarios / shares
  Tiempo en página (sin contexto de conversión)
  Páginas vistas
```

---

## 02.2 Reglas de interpretación

```
REGLA 1 — El KPI de negocio gana siempre:
  Un CTR excelente con CPA terrible = campaña fallida.
  Un CTR mediocre con CPA excelente = campaña exitosa.
  Empezar siempre por el Nivel 1.

REGLA 2 — Sin objetivo definido, no hay éxito ni fracaso:
  "Las impresiones subieron 40%" — ¿y? ¿era ese el objetivo?
  Siempre contrastar el resultado con el objetivo original.

REGLA 3 — El benchmark da contexto, el objetivo da dirección:
  Benchmark: "el CTR promedio del sector es 1.2%"
  Objetivo: "queríamos generar 200 leads en el mes"
  Ambos son necesarios. Ninguno es suficiente solo.

REGLA 4 — Las métricas de plataforma y las métricas propias no son iguales:
  Meta reporta 150 conversiones.
  GA4 reporta 85 conversiones del mismo período.
  El CRM tiene 62 leads reales.
  → La verdad es 62. Las otras son estimaciones con distintos niveles de error.
  → Siempre declarar cuál es la fuente de verdad.

REGLA 5 — Una métrica buena puede esconder un problema:
  ROAS alto puede esconder: audiencia mal segmentada (convirtieron clientes
  actuales, no nuevos), atribución incorrecta, o canibalización de canales.
  Siempre preguntar: "¿qué podría hacer que este número parezca mejor de lo que es?"
```

---

## 02.3 Métricas por objetivo de campaña

```
Si el objetivo fue AWARENESS:
  Métricas principales: Alcance, Frecuencia, CPM, Brand Recall (si hay encuesta)
  No usar como KPI: Conversiones (son un bonus, no el objetivo)
  Señal de éxito: Alcance > X% del target + Frecuencia efectiva (3-7x)

Si el objetivo fue CONSIDERACIÓN / TRÁFICO:
  Métricas principales: CTR, CPC, Tráfico a sitio, Tiempo en sitio, Bounce rate
  Señal de éxito: CTR por encima del benchmark + Tráfico calificado (bajo bounce)

Si el objetivo fue GENERACIÓN DE LEADS:
  Métricas principales: Leads totales, MQL, CPL, Tasa de conversión del formulario
  Señal de éxito: CPL dentro del target + porcentaje de MQL > 40%

Si el objetivo fue VENTAS / CONVERSIÓN:
  Métricas principales: Conversiones, CPA, ROAS, Revenue atribuido
  Señal de éxito: CPA < LTV/3 (regla de thumb general) + ROAS > 3:1

Si el objetivo fue RETENCIÓN:
  Métricas principales: Tasa de recompra, Frecuencia de compra, CLV, Churn rate
  Señal de éxito: Incremento en frecuencia de compra o reducción de churn
```

---

---

# Módulo 03 · Análisis por Canal

## Propósito
Framework de análisis específico para cada canal. Cada canal tiene
sus propias señales de salud, sus propios problemas frecuentes,
y sus propias palancas de optimización.

---

## 03.1 Google Ads — análisis de cuenta

### Señales de salud

```
BUENAS SEÑALES:
  □ Quality Score promedio > 7
  □ Impression Share > 60% en keywords core
  □ CTR > benchmark del sector (ver data/channel-benchmarks.md)
  □ Conversion rate estable o creciente
  □ ROAS > 3:1 para e-commerce / CPA < target para leads

SEÑALES DE ALERTA:
  □ Quality Score < 5 → ad relevance o landing page experience bajo
  □ Search terms con mucho gasto y 0 conversiones → keywords irrelevantes activas
  □ Impression Share lost due to budget > 30% → presupuesto insuficiente para el mercado
  □ CTR cayendo con impresiones estables → ad fatigue o mensaje irrelevante
  □ CPC subiendo sin mejora en conversiones → competencia creciente sin ajuste de bid
```

### Diagnóstico de problemas frecuentes

```
ALTO CPA / BAJO ROAS:
  Posibles causas (verificar en orden):
  1. Landing page relevance baja (Quality Score < 7)
  2. Audience demasiado amplia (keywords de concordancia amplia sin negativas)
  3. Horarios o ubicaciones con bajo rendimiento activos
  4. Conversiones mal configuradas (cuentan eventos incorrectos)

CTR BAJO:
  Posibles causas:
  1. Ad copy no diferenciado del competidor (mismo mensaje)
  2. Extensions/assets no configurados (pierden visibilidad)
  3. Targeting demasiado amplio (muchas impresiones irrelevantes)

GASTO ALTO SIN CONVERSIONES:
  Posibles causas:
  1. Pixel/tracking roto → verificar PRIMERO antes de cualquier análisis
  2. Funnel roto entre el click y la conversión
  3. Audiencia incorrecta — llega gente que no convierte
```

---

## 03.2 Meta Ads — análisis de cuenta

### Señales de salud

```
BUENAS SEÑALES:
  □ Frecuencia < 3 en los últimos 7 días (sin fatiga)
  □ CTR > 1% en feed (> 0.5% es aceptable en awareness)
  □ CPM estable o bajando (el algoritmo aprende)
  □ ROAS > 3:1 para e-commerce
  □ Costo por resultado dentro del target

SEÑALES DE ALERTA:
  □ Frecuencia > 4 → creative fatigue probable, rotar
  □ CTR cayendo semana a semana con misma audiencia → fatiga confirmada
  □ CPM subiendo sin explicación → saturación de audiencia o estacionalidad
  □ "Learning" status prolongado > 7 días → pocos eventos de conversión para optimizar
  □ Audience overlap entre ad sets → canibalización de presupuesto
```

### Diagnóstico de problemas frecuentes

```
CREATIVE FATIGUE:
  Síntomas: CTR cae, frecuencia sube, CPM sube
  Solución: rotar creativo (nuevas imágenes, nuevos hooks, nuevos formatos)
  Regla: refrescar creativos cada 2-3 semanas en campañas activas

ALTO CPL / CPA:
  Verificar en orden:
  1. ¿El targeting es correcto? (tamaño de audiencia, intereses, demographics)
  2. ¿El creative comunica el beneficio en < 3 segundos?
  3. ¿La landing page tiene message match con el ad?
  4. ¿El formulario / checkout tiene demasiada fricción?

BAJO ALCANCE CON PRESUPUESTO SUFICIENTE:
  Posibles causas:
  1. Audiencia demasiado pequeña (< 100,000 para conversiones)
  2. Restricciones de categoría (finanzas, salud, empleo tienen restricciones)
  3. Bid demasiado bajo para el mercado
```

---

## 03.3 Email Marketing — análisis de performance

### Señales de salud

```
Open rate:
  > 25%: excelente
  20-25%: bueno
  15-20%: promedio
  < 15%: revisar subject lines y calidad de lista

Click rate:
  > 4%: excelente
  2-4%: bueno
  1-2%: promedio
  < 1%: revisar relevancia del contenido y CTAs

Unsubscribe rate por envío:
  < 0.2%: saludable
  0.2-0.5%: aceptable
  > 0.5%: lista no segmentada o contenido no relevante

Bounce rate:
  < 2%: saludable
  > 5%: lista desactualizada, depurar
```

### Diagnóstico de problemas frecuentes

```
BAJO OPEN RATE:
  1. Subject line no genera curiosidad ni beneficio claro
  2. El "from name" no es reconocible (usar nombre de persona > nombre de empresa)
  3. Lista no segmentada (mensajes irrelevantes)
  4. Hora de envío no optimizada para la audiencia
  5. Reputación del dominio comprometida (verificar con MXToolbox)

BAJO CTR CON BUEN OPEN RATE:
  El problema no es el subject — es el contenido o el CTA
  1. El email no cumple lo que prometió el subject line
  2. Hay múltiples CTAs compitiendo (elegir uno solo)
  3. El CTA no es claro sobre qué pasa al hacer click
```

---

## 03.4 Social orgánico — análisis de performance

```
ENGAGEMENT RATE por plataforma (benchmark 2025):
  Instagram:    1-3% (bueno), > 3% (excelente), < 0.5% (bajo)
  TikTok:       3-9% (bueno), > 9% (viral), < 1% (bajo)
  LinkedIn:     0.5-1% (bueno), > 2% (excelente), < 0.3% (bajo)
  Facebook:     0.2-0.5% (bueno), < 0.1% (bajo — orgánico muy limitado)

  Fórmula estándar: (likes + comentarios + shares + saves) / alcance × 100

MÉTRICAS DE CONTENIDO A EVALUAR:
  □ Reach orgánico vs. alcance de seguidores (% de penetración)
  □ Saves en Instagram (mejor señal de valor percibido que likes)
  □ Shares / reposts (amplificación real)
  □ Comments con contenido real vs. emojis (engagement de calidad)
  □ Profile visits desde el post (intención de conocer más)
  □ Link clicks si aplica (tráfico generado)
```

---

## 03.5 OOH / TV / Radio — análisis con datos limitados

```
El análisis de medios tradicionales requiere metodologías distintas
porque no hay tracking de clicks ni conversiones directas.

INDICADORES DISPONIBLES:
  □ Uplift de búsquedas orgánicas durante la campaña (Google Trends)
  □ Incremento en tráfico directo al sitio (GA4 — source: direct)
  □ Incremento en branded search (keywords de la marca en SEM)
  □ Brand recall via encuesta post-campaña (si se realizó)
  □ Incremento en visitas a puntos de venta si aplica

METODOLOGÍA DE ESTIMACIÓN:
  Período A (pre-campaña) vs. Período B (durante campaña) vs. Período C (post)
  Aislar el efecto de la campaña tradicional comparando con períodos similares
  del año anterior (misma estacionalidad)

DECLARACIÓN OBLIGATORIA:
  "El ROI de medios tradicionales es estimado. No hay datos de conversión directa.
   Los indicadores de uplift son correlacionales, no causales."
```
