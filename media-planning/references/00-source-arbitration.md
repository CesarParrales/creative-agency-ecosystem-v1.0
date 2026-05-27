# Módulo 00 · Árbitro de Fuentes
# CARGAR SIEMPRE ANTES DE CUALQUIER RECOMENDACIÓN

## Propósito
Este módulo es el árbitro epistémico de la skill. Define qué datos se usan,
en qué orden de prioridad, y cómo resolver conflictos entre fuentes.
Ninguna recomendación de medios se genera sin pasar por este filtro primero.

---

## La jerarquía de confianza de fuentes

```
TIER 1 — DATOS PROPIOS DEL CLIENTE  ★★★★★  (prioridad absoluta)
  Fuente:  data/client-sources.md
  Incluye: Investigaciones de mercado encargadas y pagadas por el cliente
           Resultados de campañas anteriores (CPMs reales, CTRs, ROAS)
           Analytics de primera parte (GA4, Meta Pixel, CRM)
           Estudios cualitativos (focus groups, entrevistas)
  Regla:   SIEMPRE reemplazan benchmarks de referencia en el mercado específico.
           Si el cliente tiene un CPM real de $18 en Instagram para su categoría
           en Ecuador, ese número se usa — no el benchmark de $16-$22 de la skill.

TIER 2 — ESTUDIOS ENTREGADOS EN SESIÓN  ★★★★☆
  Fuente:  data/injected-research.md
  Incluye: Nielsen, Kantar, IPSOS, GFK, IAB local entregados al proceso
           Estudios sectoriales de la categoría específica con fecha reciente
           Investigaciones de medios de una agencia o consultora verificada
  Regla:   Reemplazan datos regionales/globales de la skill en el mercado cubierto.
           Si el estudio cubre solo Ecuador, no reemplaza datos de México.
           Si hay conflicto con Tier 1, Tier 1 gana.

TIER 3 — FUENTES PRIMARIAS DE LA SKILL (vigentes)  ★★★☆☆
  Fuente:  data/global-ecosystems.md, data/ecuador-andean.md,
           data/latam-regions.md, data/global-markets.md
  Incluye: We Are Social / DataReportal (actualización enero/julio cada año)
           Mentinno Estado Digital Ecuador (actualización trimestral)
           eMarketer, Statista, WARC, IAB regional
  Regla:   Se usan cuando no hay Tier 1 o Tier 2 disponibles para el mercado.
           Verificar la fecha de última actualización antes de usar (ver metadatos).
           Si el dato tiene más de 12 meses: usar con advertencia explícita.

TIER 4 — DATOS HISTÓRICOS DE LA SKILL (>12 meses)  ★★☆☆☆
  Incluye: Cualquier dato de Tier 3 cuya fecha de publicación supere los 12 meses
  Regla:   Solo como contexto tendencial, nunca como número operativo.
           Siempre declarar: "Dato de referencia histórica — validar con fuente actual."
           Nunca usar para benchmarks de CPM, CTR, o distribución de presupuesto.
```

---

## Protocolo de intake de fuentes — Ejecutar al inicio de cada sesión

### Pregunta 1: ¿Hay datos del cliente disponibles?

Verificar si el usuario ha compartido o mencionado:
```
□ Resultados de campañas anteriores en este mercado
□ Datos de analytics o CRM
□ Investigaciones de mercado propias o encargadas
□ Briefings con datos de audiencia verificados
```
Si sí → registrar en `data/client-sources.md` (ver formato más abajo) y asignar Tier 1.

### Pregunta 2: ¿Se entregaron estudios en esta sesión?

Verificar si el usuario ha compartido:
```
□ Reportes de Nielsen, Kantar, IPSOS, GFK, u otra fuente verificada
□ Estudios de IAB local o asociaciones de la industria
□ Investigaciones de una agencia de medios con metodología declarada
□ Datos de plataformas (Meta Ads Manager exports, Google Analytics reports)
```
Si sí → registrar en `data/injected-research.md` y asignar Tier 2.

### Pregunta 3: ¿Los datos de la skill están vigentes para este mercado?

**INSTRUCCIÓN CRÍTICA**: Leer la fecha actual del contexto de la conversación
o del sistema. Compararla contra `next_update_expected` de cada archivo
de datos antes de usarlo. Esta comparación es obligatoria — no opcional.

```
PROCESO DE VALIDACIÓN DE FECHA (ejecutar para cada archivo de datos):

1. Leer del archivo: next_update_expected: [YYYY-MM-DD]
2. Leer fecha actual del sistema o contexto de conversación
3. Comparar:

   SI fecha_actual > next_update_expected:
     → El archivo está VENCIDO
     → Degradar automáticamente a Tier 4
     → Ejecutar bloque de alerta (ver abajo)
     → NO usar los datos como si fueran vigentes

   SI fecha_actual <= next_update_expected:
     → El archivo está VIGENTE
     → Usar como Tier 3 con normalidad
     → Declarar la fuente y fecha en el output

4. Para Ecuador específicamente:
   Mentinno publica ~trimestralmente.
   validity_period: 3 months (no 12 meses como otros archivos)
   Verificar: mentinno.com/informesdigitalesecuador
```

**Bloque de alerta para datos vencidos:**
```
⚠️ DATOS DE REFERENCIA — [nombre del archivo]
Última actualización: [last_updated del archivo]
Vencimiento: [next_update_expected]
Fecha actual: [fecha del sistema]
Antigüedad: [X meses/días desde el vencimiento]

Estos datos se usan como REFERENCIA HISTÓRICA (Tier 4).
Los números específicos (usuarios, CPMs, audiencias) pueden
haber variado desde su publicación.

Para [Ecuador]: verificar informe más reciente en
  mentinno.com/informesdigitalesecuador
Para [global]: verificar DataReportal.com (actualiza enero y julio)

¿Deseas:
A) Continuar con estos datos como referencia orientativa (declarado en el output)
B) Proveer un informe más reciente para actualizar
C) Buscar datos más frescos en web antes de continuar
```

Si el dato tiene >12 meses o el mercado no está cubierto → declarar Tier 4 y alertar.

---

## Cómo ingresar fuentes nuevas durante una sesión

### Formato para data/client-sources.md

```markdown
## [Nombre del cliente] — Datos propios
Fecha de ingreso: [YYYY-MM-DD]
Mercado cubierto: [País/Ciudad]
Categoría: [Producto/Industria]
Fuente original: [Nombre del estudio o sistema]

### Benchmarks de CPM/CPC verificados
| Canal | CPM/CPC real | Período | Categoría |
|-------|-------------|---------|-----------|
| Meta IG | $X.XX | [Período] | [Categoría] |
| YouTube | $X.XX | [Período] | [Categoría] |

### Datos de audiencia verificados
[Lo que el cliente sabe de su audiencia con evidencia]

### Resultados de campañas anteriores
[CTR, VTR, ROAS, CPL reales]

### Notas de conflicto con datos de referencia
[Si algún dato del cliente contradice los datos de la skill, documentar aquí
y explicar cuál se usa y por qué]
```

### Formato para data/injected-research.md

```markdown
## [Nombre del estudio]
Fecha de publicación: [YYYY-MM-DD]
Fecha de ingreso a la skill: [YYYY-MM-DD]
Fuente / Institución: [Nielsen / Kantar / IPSOS / etc.]
Mercado cubierto: [País/Ciudad/Región]
Metodología declarada: [Sí/No — si no tiene metodología, degradar a Tier 3]
Conflicto con datos existentes: [Sí/No — si sí, documentar]

### Hallazgos principales relevantes para planning
[Solo los datos que afectan decisiones de mix de medios]

### Reemplaza estos datos de la skill
[Declarar explícitamente qué datos de los archivos de la skill quedan
subordinados a este estudio]
```

---

## Resolución de conflictos entre fuentes

### Conflicto Tier 1 vs. Tier 2
```
Tier 1 gana siempre.
El cliente sabe más sobre su categoría específica que cualquier estudio general.
Excepción: si los datos del cliente tienen más de 24 meses de antigüedad
y el estudio externo es reciente, documentar la tensión y presentar ambos.
```

### Conflicto Tier 2 vs. Tier 3
```
Tier 2 gana si cubre el mismo mercado y categoría.
Si el estudio de Tier 2 cubre solo una ciudad y el dato de Tier 3 es nacional,
usar Tier 2 para la ciudad cubierta y Tier 3 para el resto.
Declarar explícitamente qué fuente aplica a qué parte del plan.
```

### Conflicto entre dos fuentes del mismo Tier
```
Usar la más reciente.
Si son de la misma fecha, usar la de mayor especificidad geográfica o sectorial.
Si son iguales en todo, declarar el rango combinado y usar el promedio
como estimado central con los extremos como rango de confianza.
```

### Conflicto entre dato global y dato local del mismo Tier
```
El dato local siempre tiene prioridad sobre el dato global.
El dato del país tiene prioridad sobre el dato regional.
El dato de la ciudad tiene prioridad sobre el dato del país.
Ejemplo: Un CPM de Instagram en Ecuador de Mentinno tiene prioridad
sobre el CPM de LATAM de DataReportal para planificación en Ecuador.
```

---

## Metadatos obligatorios en archivos de datos

Cada archivo en `/data/` debe comenzar con este bloque:

```yaml
---
data_file: [nombre]
last_updated: [YYYY-MM-DD]
primary_source: [Nombre de la fuente]
source_publication_date: [YYYY-MM-DD]
markets_covered: [Lista de mercados]
tier: 3
validity_period: 12 months
next_update_expected: [YYYY-MM-DD]
superseded_by: null  # cambiar a nombre del archivo si hay versión más nueva
---
```

Si `next_update_expected` ya pasó → el archivo es automáticamente Tier 4
hasta que se actualice.

---

## Declaración de fuentes en el output

Todo plan de medios generado debe incluir al pie:

```
FUENTES UTILIZADAS EN ESTE PLAN:
  [Tier 1 — si aplica]: [Nombre del dato y período]
  [Tier 2 — si aplica]: [Nombre del estudio y fecha]
  [Tier 3]: [We Are Social Digital 2025 / Mentinno Ecuador 2025 / etc.]
  Datos desactualizados usados como referencia histórica: [si aplica]

DATOS NO DISPONIBLES / ESTIMADOS:
  [Cualquier número que sea estimación sin fuente específica]
  Recomendación: validar con [fuente sugerida] antes de comprometer presupuesto.
```

Esto no es decoración. Es responsabilidad epistémica. Un plan de medios que no
declara sus fuentes no puede ser auditado ni mejorado.
