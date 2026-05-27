# Módulo 03 · Análisis por Canal

## Propósito
Evaluar el rendimiento de cada canal con la lógica específica de ese canal.
Los criterios de éxito de Meta no son los de Google Ads, que no son los de email.

---

## 03.1 Meta Ads (Facebook + Instagram)

### Señales de campaña saludable
```
CTR (feed, imagen):      > 1.0% (benchmark promedio 0.9%)
CTR (video):             > 1.5%
Frecuencia:              2-4 (awareness) / 1-2 (retargeting activo)
CPM:                     en rango del benchmark de la categoría y mercado
VTR (video a 3 segundos): > 30%
VTR (video completo):     > 25% para videos < 30s / > 15% para videos > 30s
Conversion rate:          > 2% (de click a conversión en landing)
```

### Diagnóstico de problemas frecuentes

```
PROBLEMA: CTR bajo (< 0.5%)
  Causas probables:
  1. El creativo no detiene el scroll (problema de hook visual)
  2. La audiencia no es la correcta para este mensaje
  3. La frecuencia es tan alta que la audiencia ya ignoró el ad
  Acciones: rotar creativo / revisar segmentación / ampliar audiencia

PROBLEMA: CTR bueno pero conversión baja
  Causas probables:
  1. Message mismatch (el ad promete algo diferente a la landing)
  2. La landing page tiene fricción alta
  3. El tráfico es curioso pero no tiene intención de compra
  Acciones: auditar landing (market-intelligence Módulo 03) /
            alinear mensaje del ad con la landing

PROBLEMA: Costo por resultado subiendo semana a semana
  Causas probables:
  1. Saturación de audiencia (frecuencia alta)
  2. Creative fatigue (mismo creativo demasiado tiempo)
  3. Competencia subió sus bids (especialmente en diciembre, BFCM)
  Acciones: rotar creativos / ampliar audiencia / revisar estacionalidad

PROBLEMA: ROAS bajo en Meta pero ventas reales son buenas
  Causa más frecuente: atribución deficiente.
  Meta reporta last-click. Si el canal es de awareness,
  su contribución no se ve en last-click.
  Acción: comparar con GA4 + revisar modelo de atribución.
```

---

## 03.2 Google Ads (Search + Display + YouTube)

### Search — señales de campaña saludable
```
Quality Score:       > 7 (afecta directamente el CPC)
CTR (search):        > 3% (varía mucho por industria — ver benchmarks)
Conversion rate:     > 3% (de click a conversión)
CPA:                 dentro del objetivo establecido
Search impression share: > 50% para keywords prioritarias
```

### Search — diagnóstico de problemas frecuentes

```
PROBLEMA: Quality Score bajo (< 5)
  Impacto: el CPC sube y la posición baja.
  Causas: el ad copy no coincide con la keyword /
          la landing page no es relevante para la búsqueda
  Acción: alinear keyword → ad copy → landing page

PROBLEMA: Alto costo pero pocas conversiones
  Causas probables:
  1. Keywords de concordancia amplia atrayendo búsquedas irrelevantes
     → Revisar Search Terms Report
  2. Ads activos en horarios o dispositivos con bajo rendimiento
     → Bid adjustments por hora, device, geografía
  3. La landing page no convierte
     → Auditar landing (market-intelligence Módulo 03)

PROBLEMA: Impression share bajo
  Causas: presupuesto insuficiente / Quality Score bajo /
          bids insuficientes para las keywords prioritarias
  Acción: priorizar keywords de mayor conversión,
          reducir keywords de menor rendimiento
```

### YouTube — señales de campaña saludable
```
View Rate (TrueView skippable): > 25-30%
CPV (costo por vista):          dentro del benchmark de la categoría
CTR (del video a la landing):   > 0.5%
```

---

## 03.3 Email Marketing

### Señales de lista saludable
```
Tasa de entrega:    > 98%
Open rate:          > 20% (promedio general) / comparar con benchmarks por industria
Click rate:         > 2.5% / CTOR > 10% (clics sobre abiertos)
Unsubscribe rate:   < 0.5% por envío
Bounce rate:        < 2% (hard + soft)
Spam complaint:     < 0.08%
```

### Diagnóstico de problemas frecuentes

```
PROBLEMA: Open rate bajando tendencialmente
  Causas probables:
  1. La lista está envejeciendo sin renovación
  2. Los subject lines perdieron relevancia
  3. Cambios en algoritmos de inbox (filtros de Gmail)
  4. Frecuencia de envío demasiado alta
  Acción: segmentar por engagement / limpiar inactivos /
          A/B test de subject lines

PROBLEMA: Open rate bueno pero click rate bajo
  Causa más frecuente: el cuerpo del email no entrega la promesa
  del subject line / hay demasiados CTAs compitiendo
  Acción: un solo CTA por email / alinear subject con contenido

PROBLEMA: Unsubscribe rate alto (> 1%)
  Señal de desalineación entre expectativa y contenido.
  Causas: frecuencia muy alta / contenido no relevante /
          audiencia que no optó in voluntariamente
  Acción: revisar frecuencia / segmentar por interés
```

---

## 03.4 SEO / Orgánico

```
Métricas de referencia:
  Clics orgánicos (Search Console)
  Impresiones orgánicas
  CTR promedio por posición
  Posición promedio de keywords prioritarias
  Páginas indexadas correctamente

Señales de salud SEO:
  Posición 1-3 en keywords de alta intención: objetivo
  CTR > 5% en posición 1 para brand keywords
  Crecimiento de clics orgánicos mes a mes

Diagnóstico:
  Impresiones altas + clicks bajos → problema de CTR (title/meta)
  Clicks altos + conversión baja → problema de landing o audiencia
  Posiciones cayendo → revisar: actualizaciones de Google /
                                nuevo contenido de competidores /
                                problemas técnicos del sitio
```

---

---

# Módulo 04 · Síntesis Cross-Canal

## Propósito
Consolidar el rendimiento de todos los canales en una visión unificada.
Comparar canales con equidad. Identificar el mix que realmente funcionó.

---

## 04.1 Tabla de síntesis

Para cada análisis con múltiples canales, construir esta tabla normalizando
las métricas al lenguaje común definido en el Módulo 01:

```markdown
## SÍNTESIS DE PERFORMANCE — [Campaña] · [Período]

| Canal | Inversión | Alcance | CTR | CPA/CPL | ROAS | Rol en el funnel |
|-------|-----------|---------|-----|---------|------|-----------------|
| Meta  | $X (X%)   | X       | X%  | $X      | X:1  | Awareness + Conv |
| Google Search | $X (X%) | X  | X%  | $X      | X:1  | Conversión |
| Email | $0 (owned) | X     | X%  | $0      | —    | Retención |
| TikTok | $X (X%) | X      | X%  | $X      | —    | Awareness |
| TOTAL | $X (100%) | X único | — | $X     | X:1  | — |

Notas de atribución:
  Modelo usado: [last-click / linear / data-driven]
  Fuente de conversiones: [CRM / GA4 / plataforma]
  Posible doble conteo entre canales: [sí/no — declarar si aplica]
```

---

## 04.2 Análisis de contribución al funnel

No todos los canales tienen el mismo rol. Evaluarlos con el mismo criterio
es un error: no se puede comparar el ROAS de un canal de awareness con el
de un canal de conversión.

```
CANAL DE AWARENESS (parte alta del funnel):
  Métricas relevantes: Alcance, Frecuencia, CPM, VTR
  NO evaluar por: CPA o ROAS directo
  Pregunta correcta: ¿llegó al target correcto con la frecuencia adecuada?

CANAL DE CONSIDERACIÓN (mitad del funnel):
  Métricas relevantes: CTR, CPC, tiempo en página, páginas por sesión
  Pregunta correcta: ¿generó intención y movimiento hacia la decisión?

CANAL DE CONVERSIÓN (parte baja del funnel):
  Métricas relevantes: CPA, CPL, Conversion Rate, ROAS
  Pregunta correcta: ¿cerró la venta / el lead al costo objetivo?

CANAL OWNED (email, comunidad, CRM):
  Métricas relevantes: Open rate, Click rate, Retención, LTV
  NO evaluar por: métricas de ads pagados
  Pregunta correcta: ¿mantuvo la relación y generó recompra?
```

---

## 04.3 Identificación del canal más eficiente

```
Para comparar eficiencia entre canales con diferentes roles:

PASO 1: Calcular el costo real por objetivo de negocio para cada canal
  (no el CPA de la plataforma — el costo real contra datos del CRM)

PASO 2: Ajustar por rol en el funnel
  Un canal de awareness que influyó en 300 conversiones que
  se atribuyen a Google Search tiene valor — aunque su CPA
  directo sea infinito.

PASO 3: Calcular la contribución incremental
  ¿Qué habrían sido los resultados sin este canal?
  (Esta es la pregunta más difícil de responder y la más honesta)

PASO 4: Recomendación de redistribución
  Con los datos disponibles, qué mix maximizaría el objetivo.
  Siempre declarar el nivel de confianza de la recomendación
  según la calidad de los datos disponibles.
```

---

## 04.4 El problema de la atribución en la síntesis

```
La suma de las conversiones reportadas por cada plataforma
siempre excede las conversiones reales.

Por qué:
  Meta se atribuye la venta porque el usuario vio un ad.
  Google se atribuye la venta porque el usuario buscó la marca.
  El email se atribuye la venta porque el usuario hizo click.
  El usuario compró una vez. Tres plataformas reportan tres conversiones.

La solución:
  1. Usar GA4 como fuente única de verdad para conversiones digitales
  2. Usar CRM como fuente única de verdad para ventas reales
  3. Declarar siempre: "las conversiones de cada plataforma
     se solapan. El número real está en [fuente elegida]."
  4. Nunca sumar conversiones cross-canal sin deduplicar

Instrucción al usuario:
  Si quieres el análisis más honesto posible,
  comparte el reporte de GA4 o los datos del CRM.
  Los reportes individuales de cada plataforma
  sobrereportan su propia contribución sistemáticamente.
```
