# Módulo 00 · Protocolo de Intake de Datos

## Propósito
Recibir, identificar, validar y estructurar los datos antes de analizar.
Un análisis construido sobre datos mal identificados produce conclusiones incorrectas.

---

## 00.1 Preguntas de intake — ejecutar siempre primero

### Contexto mínimo requerido

```
□ ¿Cuál es el período del análisis? (fecha inicio → fecha fin)
□ ¿Cuál fue el objetivo de la campaña?
  [ ] Awareness / alcance
  [ ] Consideración / tráfico / engagement
  [ ] Conversión / ventas / leads
  [ ] Retención / fidelización
□ ¿Qué canales estuvieron activos en este período?
□ ¿Cuánto presupuesto se invirtió? (total y por canal si es posible)
□ ¿Hay datos de conversiones reales del CRM? [sí/no]
□ ¿Hay un período de comparación disponible? [mes anterior / mismo mes año anterior / ninguno]
```

### Contexto enriquecedor (pedir si no está disponible)

```
□ ¿Qué campañas o mensajes creativos estuvieron activos?
□ ¿Hubo cambios en el presupuesto o en la estrategia durante el período?
□ ¿Hubo factores externos que afectaron los resultados?
  (estacionalidad, competencia, noticias, eventos de mercado)
□ ¿Cuáles son los benchmarks propios de campañas anteriores?
□ ¿Hay un objetivo numérico contra el que comparar? (CPA target, ROAS objetivo)
```

---

## 00.2 Identificación del formato de datos recibido

### Cuando llega un archivo adjunto

```
PASO 1 — Identificar la plataforma de origen:
  □ ¿De dónde exportó el usuario este archivo?
  □ Señales en el archivo: nombre de columnas, moneda, unidades

PASO 2 — Identificar el tipo de reporte:
  □ Reporte de campaña completa
  □ Reporte de ads individuales
  □ Reporte de audiencias
  □ Reporte de conversiones
  □ Reporte de página web / analytics
  □ Reporte de email marketing
  □ Otro: ___

PASO 3 — Verificar la integridad básica:
  □ ¿El período del archivo coincide con el período declarado?
  □ ¿Hay filas con datos o el archivo está vacío/corrupto?
  □ ¿Las métricas principales son legibles?
  □ ¿Hay datos personales identificables? → aplicar protocolo de privacidad

PASO 4 — Declarar qué se encontró:
  "El archivo contiene datos de [plataforma] del período [X a Y]
   con [N] filas de datos. Las métricas disponibles son: [lista].
   Procedo con el análisis."
```

### Cuando llegan datos pegados o verbales

```
PASO 1 — Estructurar los datos en formato tabla antes de analizar:

  | Métrica | Valor | Canal | Período |
  |---------|-------|-------|---------|
  | [dato]  | [valor] | [canal] | [período] |

PASO 2 — Declarar las limitaciones:
  "Analizo los datos proporcionados directamente.
   No he podido verificar su origen ni su completitud.
   Las conclusiones son orientativas, no definitivas."

PASO 3 — Identificar qué falta para un análisis más robusto.
```

---

## 00.3 Mapa de exportaciones por plataforma

Guía de qué reporte pedir para obtener los datos más útiles:

### Meta Ads Manager
```
Ruta: Ads Manager → Reports → Export
Reporte recomendado: Performance breakdown por ad + por día
Columnas clave: Impresiones, Alcance, Clics, CTR, CPM, CPC,
                Resultados, Costo por resultado, ROAS (si e-com)
Formato: CSV o Excel
Período: seleccionar el rango exacto de la campaña
```

### Google Ads
```
Ruta: Reports → Predefined reports → Extensions (o Campaign)
Reporte recomendado: Campaigns + Conversions
Columnas clave: Impresiones, Clics, CTR, CPC, Conversiones,
                Costo por conversión, ROAS (si e-com), Quality Score
Formato: CSV o Excel
```

### Google Analytics 4
```
Ruta: Explore → Free form exploration
Dimensiones: Source/Medium, Campaign, Landing page
Métricas: Sessions, Engaged sessions, Conversions, Revenue
Formato: Export a CSV desde el ícono de descarga
```

### TikTok Ads
```
Ruta: TikTok Ads Manager → Reporting → Custom Report
Columnas clave: Impresiones, Alcance, Clics, CTR, CPM, CPC,
                Video views, Video play at 100%, Conversiones
Formato: CSV
```

### LinkedIn Ads
```
Ruta: Campaign Manager → Analyze → Performance chart → Export
Columnas clave: Impresiones, Clics, CTR, CPM, CPC,
                Leads (si usa Lead Gen Forms), Costo por lead
Formato: CSV o Excel
```

### Plataformas de email (Mailchimp, HubSpot, ActiveCampaign)
```
Métricas clave a exportar:
  Enviados, Entregados, Tasa de entrega
  Abiertos, Tasa de apertura
  Clics, Click rate / CTOR
  Bajas, Tasa de baja
  Conversiones (si tiene tracking)
```

---

## 00.4 Señales de datos problemáticos

```
🚨 El período del archivo no coincide con el período declarado
   → Preguntar antes de analizar

🚨 Los totales del archivo no cuadran con lo que el usuario menciona
   → Señalar la discrepancia y pedir aclaración

🚨 Hay métricas que se duplican entre archivos
   (ejemplo: Meta reporta conversiones que GA4 también reporta)
   → Declarar el riesgo de doble conteo. Usar jerarquía de fuentes.

🚨 El período de comparación tiene condiciones muy diferentes
   (promoción especial, lanzamiento, evento estacional)
   → Señalarlo antes de comparar. Las comparaciones desequilibradas
   producen conclusiones incorrectas.

🚨 El modelo de atribución no está declarado en el reporte
   → Preguntar: "¿Saben qué modelo de atribución usó la plataforma?"
   → Si no lo saben: asumir last-click y declararlo.

🚨 Hay datos de individuos identificables (emails, nombres)
   → No procesar hasta confirmar que el usuario tiene autorización.
   → Trabajar solo con los agregados, ignorar los datos individuales.
```

---

## 00.5 Declaración de completitud antes de analizar

Antes de pasar al análisis, declarar explícitamente:

```markdown
## ESTADO DE LOS DATOS

Período analizado:     [X a Y]
Canales con datos:     [lista de canales con datos disponibles]
Canales sin datos:     [lista de canales activos sin datos — si aplica]
Fuente principal:      [CRM / GA4 / plataforma de ads]
Modelo de atribución:  [declarado o asumido]
Datos de conversión:   [disponibles / no disponibles / parciales]
Período de comparación: [disponible / no disponible]

LIMITACIONES:
[Lista de lo que falta y cómo afecta la confiabilidad del análisis]

¿Proceder con el análisis dado este estado? [sí / pedir datos adicionales]
```
