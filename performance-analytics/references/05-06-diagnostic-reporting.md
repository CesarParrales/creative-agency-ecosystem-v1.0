# Módulo 05 · Framework de Diagnóstico

## Propósito
Ir del dato al diagnóstico al plan de acción. Esta es la diferencia entre
un reporte y un análisis útil. Los números describen lo que pasó.
El diagnóstico explica por qué y qué hacer.

---

## 05.1 El ciclo de diagnóstico

```
DATO OBSERVADO
  ↓
¿Es esperado o sorpresivo?
  ↓
Si sorpresivo: ¿es positivo o negativo?
  ↓
¿Cuál es la causa raíz más probable?
  ↓
¿Hay evidencia adicional que lo confirme?
  ↓
¿Qué acción específica y accionable se desprende?
  ↓
¿Qué skill del ecosistema puede profundizar en esto?
```

---

## 05.2 El árbol de causas raíz

### Cuando el performance es peor de lo esperado

```
CTR bajo
  ├── El hook visual no detiene el scroll
  │   → Acción: rotar creativo / revisar primeros 3 segundos
  ├── La audiencia no es correcta para este mensaje
  │   → Acción: revisar segmentación / ICP (market-intelligence 02)
  └── Frecuencia alta = banner blindness
      → Acción: ampliar audiencia / rotar creativos

Conversion rate bajo (de click a conversión)
  ├── Message mismatch (el ad promete A, la landing entrega B)
  │   → Acción: alinear mensaje (landing page audit)
  ├── Fricción alta en el formulario o el proceso de compra
  │   → Acción: auditar landing (market-intelligence Módulo 03)
  ├── El tráfico no tiene intención de compra (canal equivocado)
  │   → Acción: redistribuir a canales de mayor intención
  └── Problema de credibilidad / confianza
      → Acción: agregar prueba social / garantías a la landing

CPA / CPL demasiado alto
  ├── El canal es caro para esta categoría (benchmarks)
  │   → Acción: redistribuir presupuesto a canales más eficientes
  ├── La audiencia es demasiado pequeña (satura rápido)
  │   → Acción: ampliar audiencia o lookalikes
  ├── El ciclo de venta es más largo de lo que el modelo de
  │   atribución captura
  │   → Acción: revisar ventana de atribución / modelo
  └── El CPA objetivo está mal calibrado
      → Acción: recalibrar el target con datos históricos

ROAS bajo / negativo
  ├── El valor del ticket promedio no justifica el costo del ad
  │   → Acción: revisar estrategia de precios o LTV
  ├── Las conversiones que reporta la plataforma no son ventas reales
  │   → Acción: contrastar con CRM / revisar configuración de eventos
  └── El canal es de awareness, no de conversión directa
      → Acción: cambiar el KPI de evaluación para este canal
```

### Cuando el performance es mejor de lo esperado

```
¿Es sostenible o es un pico?
  → Revisar si coincide con una estacionalidad, promoción,
    o evento externo que influyó positivamente

¿Qué lo explica específicamente?
  → Identificar el factor ganador para replicarlo

¿Se puede escalar?
  → ¿El canal tiene capacidad para más inversión sin saturarse?
  → ¿El creativo ganador puede adaptarse a otros formatos?
```

---

## 05.3 Las preguntas que separan un buen análisis de uno mediocre

```
1. ¿Qué habría pasado si no hubiéramos hecho esto?
   (Incremental thinking — la contribución real del canal)

2. ¿Este resultado es replicable o fue circunstancial?
   (Aprender para el futuro, no solo celebrar el presente)

3. ¿Qué estamos ignorando porque no tenemos datos?
   (Los datos que faltan son tan importantes como los que están)

4. ¿El período de comparación es justo?
   (Comparar contra un período atípico produce conclusiones falsas)

5. ¿Estamos optimizando la métrica correcta?
   (Alto CTR + bajo revenue = optimizamos lo que no importa)

6. ¿Qué le diríamos al cliente si los resultados son malos?
   (La honestidad en el diagnóstico negativo es la mayor señal de competencia)
```

---

## 05.4 Conexión automática con el ecosistema

Al completar el diagnóstico, identificar si algún hallazgo activa
una skill del ecosistema:

```
HALLAZGO → SKILL → ACCIÓN SUGERIDA

CTR < 50% del benchmark   → neurocreativity
  "El concepto creativo puede no estar generando la atención
   y emoción suficiente. Recomiendo revisar el concepto con
   la skill de neurocreativity antes de producir nuevos creativos."

Canal X tiene CPA 3x más  → media-planning
alto que canal Y           "Redistribuir presupuesto de X hacia Y.
                            Recalibrar el mix con media-planning."

Conversion rate < 1%      → market-intelligence Módulo 03
  "La landing page puede estar generando fricción.
   Recomiendo un landing page audit completo."

Todos los canales tienen   → advertising-insight / brand-strategy
CPA alto de forma          "El problema puede no ser de ejecución
persistente                sino de posicionamiento o mensaje.
                            Revisar el insight y el concepto."
```

---

---

# Módulo 06 · Formatos de Reporting

## Propósito
El mismo análisis necesita formatos distintos según quién lo lee.
Un reporte para el CEO no es igual al reporte para el media buyer.

---

## 06.1 Los cuatro formatos

### Formato A — Resumen Ejecutivo (CEO / cliente / dirección)

```
Audiencia:   Tomadores de decisión sin tiempo para el detalle
Extensión:   1 página / máximo 5 minutos de lectura
Estructura:
  □ Período y objetivo de la campaña (1 oración)
  □ 3 hallazgos críticos (con impacto de negocio, no métricas técnicas)
  □ Lo que funcionó y por qué (2-3 puntos)
  □ Lo que no funcionó y por qué (2-3 puntos)
  □ 3 recomendaciones accionables (con responsable y plazo)
  □ El número más importante del período (el KPI de negocio)

Regla: si menciona CTR, CPM, o VTR sin explicar qué significa
       para el negocio, el formato es incorrecto para esta audiencia.
```

### Formato B — Reporte Operativo (equipo de marketing / agencia)

```
Audiencia:   Equipo que ejecuta y optimiza
Extensión:   3-8 páginas / análisis completo
Estructura:
  □ Síntesis de performance cross-canal (tabla normalizada)
  □ Análisis por canal con diagnóstico y causa raíz
  □ Comparación vs. período anterior y vs. benchmarks
  □ Análisis de creativos (qué formatos y mensajes funcionaron)
  □ Análisis de audiencias (qué segmentos respondieron mejor)
  □ Plan de optimización para el próximo período
  □ Métricas técnicas completas por canal

Incluye: CTR, CPM, CPC, VTR, Frequency, CPA, CPL, ROAS por canal
```

### Formato C — Análisis de Campaña Puntual

```
Audiencia:   Equipo post-campaña (para aprender y replicar)
Extensión:   2-4 páginas
Estructura:
  □ Objetivo de la campaña vs. resultado obtenido (cuantificado)
  □ El canal más eficiente y por qué
  □ El creativo más efectivo y por qué
  □ La audiencia que mejor respondió
  □ Los errores y su costo estimado
  □ Lo que replicaríamos exactamente
  □ Lo que haríamos diferente
  □ 3 aprendizajes para la siguiente campaña

Tono: honesto sobre errores. Sin suavizar los resultados negativos.
```

### Formato D — Dashboard de Seguimiento Semanal

```
Audiencia:   Equipo de ejecución, revisión rápida
Extensión:   1 tabla + comentarios breves
Estructura:
  □ KPIs principales vs. objetivo semanal
  □ Variación vs. semana anterior (% y tendencia)
  □ Alertas activas (qué está por encima/debajo del umbral)
  □ Acciones tomadas esta semana
  □ Acciones planeadas la próxima semana

Frecuencia: lunes o viernes, consistente
Regla: si algo está en alerta roja, no esperar al reporte semanal.
       Actuar inmediatamente y reportarlo en el próximo ciclo.
```

---

## 06.2 Plantilla de reporte operativo completo

```markdown
# REPORTE DE PERFORMANCE — [Campaña / Marca]
**Período**: [Fecha inicio] → [Fecha fin]
**Preparado por**: [quien lo prepara]
**Fecha del reporte**: [fecha]

---

## 1. Síntesis ejecutiva

**Objetivo de la campaña**: [awareness / leads / ventas]
**Presupuesto total invertido**: $[X]
**Resultado principal**: [el KPI de negocio — ventas, leads, etc.]
**CPA / CPL real**: $[X]
**Evaluación general**: [por encima / en línea / por debajo del objetivo]

---

## 2. Performance por canal

[Tabla de síntesis del Módulo 04]

---

## 3. Análisis de creativos

| Creativo | Formato | Canal | CTR | VTR | CPA | Diagnóstico |
|---------|---------|-------|-----|-----|-----|------------|
| [nombre] | [tipo] | [canal] | X% | X% | $X | [por qué funcionó/no] |

**Creativo ganador**: [nombre] — [razón específica]
**Creativo con menor rendimiento**: [nombre] — [razón específica]

---

## 4. Diagnóstico y causa raíz

**Lo que funcionó**:
  - [Hallazgo 1] — Causa: [por qué] — Replicar: [cómo]
  - [Hallazgo 2] — Causa: [por qué] — Replicar: [cómo]

**Lo que no funcionó**:
  - [Hallazgo 1] — Causa: [por qué] — Acción: [qué cambiar]
  - [Hallazgo 2] — Causa: [por qué] — Acción: [qué cambiar]

---

## 5. Recomendaciones para el próximo período

| Prioridad | Recomendación | Canal afectado | Responsable | Plazo |
|-----------|--------------|---------------|-------------|-------|
| Alta | [acción] | [canal] | [quién] | [cuándo] |

---

## 6. Fuentes y limitaciones

**Fuente de datos principal**: [CRM / GA4 / plataformas]
**Modelo de atribución**: [declarar cuál]
**Datos no disponibles**: [declarar qué faltó]
**Nivel de confianza del análisis**: [alto / medio / bajo — con justificación]
```
