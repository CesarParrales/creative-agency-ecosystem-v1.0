# Módulo 00 · Protocolo de Intake de Datos

## Propósito
Recibir, validar, y estructurar los datos antes de cualquier análisis.
Datos mal recibidos producen análisis incorrectos con alta confianza aparente —
el error más peligroso en analytics.

---

## 00.1 Checklist de validación al recibir datos

### Para archivos adjuntos (CSV/Excel)

```
□ ¿El archivo especifica el canal de origen?
  Si no: preguntar antes de procesar.

□ ¿Las fechas están claramente indicadas?
  Si no: preguntar el período exacto.

□ ¿Las columnas tienen nombres reconocibles?
  Si las columnas son códigos o abreviaciones desconocidas:
  pedir al usuario que identifique qué contiene cada columna.

□ ¿Hay valores nulos o "-" en columnas clave?
  Declarar qué columnas tienen datos faltantes y cómo afecta el análisis.

□ ¿Las monedas están declaradas?
  $1,000 en Ecuador ≠ $1,000 en EEUU en términos de benchmark.
  Confirmar moneda si no está especificada.

□ ¿Los datos son de la plataforma de ads o del CRM/analytics propio?
  → Plataforma de ads: tiende a sobreatribuir conversiones
  → CRM/GA4: más confiable como fuente de verdad
  Declarar la fuente en el output.

□ ¿Hay datos de múltiples plataformas para el mismo período?
  → Verificar si hay double-counting de conversiones entre plataformas
  → Un usuario puede ver un ad en Meta y convertir via Google Search —
    ambas plataformas se atribuyen la conversión.
```

### Para datos pegados en el chat

```
□ ¿Están todos los campos necesarios?
  Mínimo viable: Canal + Inversión + Conversiones (o el KPI del objetivo)
  Ideal: Canal + Inversión + Alcance + Impresiones + Clicks + Conversiones

□ ¿Los números tienen el formato correcto?
  1.200 puede ser 1,200 (mil doscientos) o 1.2 (uno punto dos)
  según el locale. Confirmar si hay ambigüedad.

□ ¿Hay un período de comparación?
  Sin período de comparación, los números son estáticos.
  Preguntar: "¿Tienes datos del período anterior para comparar?"
```

### Para PDFs adjuntos

```
□ Identificar si el PDF es extraíble (texto seleccionable) o imagen escaneada
□ Si es imagen: advertir que el procesamiento puede tener errores
□ Extraer las tablas de datos principales
□ Confirmar con el usuario los números más críticos antes de analizar
```

---

## 00.2 Preguntas obligatorias antes de analizar

Si alguna de estas respuestas no está en los datos:

```
1. ¿Cuál fue el objetivo principal de la campaña?
   (Sin objetivo: no se puede evaluar el éxito)
   □ Awareness / alcance
   □ Consideración / tráfico
   □ Leads / registros
   □ Ventas / conversiones directas
   □ Retención / reactivación

2. ¿Cuál era el KPI de éxito definido ANTES de la campaña?
   (Un KPI definido después de ver los resultados no es un KPI)

3. ¿Cuál fue la inversión total? (por canal y total)

4. ¿Qué período cubre el análisis?
   ¿Hay un período de comparación disponible?

5. ¿Los datos incluyen conversiones del CRM o solo de la plataforma?
   (Cambia significativamente el análisis)

6. ¿Qué canales estuvieron activos que NO están en los datos?
   (Datos faltantes deben declararse explícitamente)
```

---

## 00.3 Mapa de estructura de datos por plataforma

### Google Ads — columnas estándar de exportación

```
Campaña | Grupo de anuncios | Estado | Impresiones | Clics | CTR |
CPC promedio | Costo | Conversiones | Costo/conv. | Tasa de conv. |
Valor de conv. | ROAS | Calidad del anuncio | Impresión (porcentaje)
```

### Meta Ads Manager — columnas estándar

```
Nombre del conjunto de anuncios | Entrega | Presupuesto | Importe gastado |
Alcance | Impresiones | Frecuencia | CPM | Clics en el enlace | CPC |
CTR | Resultados | Coste por resultado | ROAS de compra
```

### TikTok Ads — columnas estándar

```
Nombre de la campaña | Estado | Presupuesto | Gasto | Impresiones |
Alcance | Clics | CTR | CPC | CPM | Conversiones | CPA | ROAS
```

### LinkedIn Ads — columnas estándar

```
Nombre de la campaña | Estado | Presupuesto | Gasto | Impresiones |
Clics | CTR | CPC | CPM | Conversiones | CPL | Leads (Lead Gen Forms)
```

### GA4 — métricas clave

```
Sesiones | Usuarios | Nuevos usuarios | Tasa de rebote | Duración media |
Páginas por sesión | Conversiones | Tasa de conversión | Ingresos
Fuente/medio de tráfico | Canal de adquisición
```

---

## 00.4 Señales de datos problemáticos

```
🚨 CTR > 10% en display o social → probablemente un error o tráfico inválido
🚨 CPA 10x menor que el benchmark → revisar si la conversión está bien configurada
🚨 ROAS > 20:1 en primera campaña → verificar el modelo de atribución
🚨 0 conversiones con inversión alta → pixel/tracking roto, verificar antes de analizar
🚨 Alcance > usuarios únicos de GA4 por factor de 3x+ → audience targeting muy amplio
   o datos de plataformas distintas sin consolidar
🚨 Datos de Meta y Google que suman más conversiones que el CRM → double-counting
```

---

---

# Módulo 01 · Diccionario de Normalización Cross-Canal

## Propósito
Traducir las métricas de cada plataforma a un lenguaje común para poder
comparar canales que usan terminología distinta para conceptos similares.

---

## 01.1 Tabla de equivalencias

| Concepto universal | Google Ads | Meta Ads | TikTok Ads | LinkedIn Ads | GA4 |
|-------------------|-----------|----------|------------|-------------|-----|
| Exposición | Impresiones | Impresiones | Impresiones | Impresiones | Páginas vistas |
| Personas alcanzadas | — | Alcance | Alcance | — | Usuarios únicos |
| Costo por mil exposiciones | CPM | CPM | CPM | CPM | — |
| Acción de interés | Clics | Clics en enlace / Resultados | Clics | Clics | Sesiones |
| Costo por acción | CPC / CPA | CPC / Costo por resultado | CPC / CPA | CPC / CPL | — |
| Tasa de interacción | CTR | CTR | CTR | CTR | Tasa de conversión |
| Conversión final | Conversión | Resultado (compra/lead) | Conversión | Lead / Conversión | Conversión |
| Costo por conversión | Costo/conv. | Costo por resultado | CPA | CPL | CPA |
| Retorno sobre inversión | ROAS | ROAS de compra | ROAS | — | — |
| Repetición de exposición | — | Frecuencia | Frecuencia | Frecuencia | — |

---

## 01.2 Métricas que no tienen equivalente directo

```
FRECUENCIA (Meta/TikTok/LinkedIn):
  No existe en Google Search (cada búsqueda es intencional, no hay repetición forzada)
  En Google Display sí existe como "Frecuencia de impresión por usuario"
  Relevancia: en social, frecuencia > 4 en 7 días = señal de fatiga creativa

VIEW-THROUGH RATE (VTR) — video:
  Google YouTube: Video View Rate (% que ve 30s o el total si es < 30s)
  Meta: ThruPlay (% que ve al menos 15s o el total si es < 15s)
  TikTok: Video Views, 2s Views, 6s Views, completadas
  → No son comparables directamente — declarar la métrica usada

ENGAGEMENT RATE — social orgánico:
  Definición varía por plataforma. No comparar directamente.
  Para normalizar: (interacciones totales / alcance) × 100
  → Usar esta fórmula consistentemente para todos los canales

QUALITY SCORE (Google Ads) — sin equivalente en otras plataformas:
  Indica eficiencia del ad vs. la competencia por ese espacio
  Impacta directamente el CPC real pagado
```

---

## 01.3 Tabla de conversión para consolidado cross-canal

Usar esta tabla para construir el reporte consolidado:

```markdown
| Canal | Inversión | Alcance | Impresiones | Clicks | CTR | Conversiones | CPA | ROAS |
|-------|-----------|---------|-------------|--------|-----|-------------|-----|------|
| Google Ads | $X | N/A | X | X | X% | X | $X | X:1 |
| Meta Ads | $X | X | X | X | X% | X | $X | X:1 |
| TikTok Ads | $X | X | X | X | X% | X | $X | X:1 |
| LinkedIn Ads | $X | N/A | X | X | X% | X | $X | N/A |
| Email | $X | N/A | X abiertos | X clicks | X% | X | $X | N/A |
| OOH/Radio/TV | $X | estimado | estimado | N/A | N/A | atribuido | estimado | N/A |
| **TOTAL** | **$X** | **X** | **X** | **X** | **X%** | **X** | **$X** | **X:1** |
```

Notas obligatorias al pie de la tabla:
- Fuente de datos por canal (plataforma de ads / GA4 / CRM)
- Modelo de atribución usado
- Si hay double-counting identificado
- Datos faltantes declarados explícitamente
