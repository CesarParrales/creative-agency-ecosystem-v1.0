---
name: media-planning
version: 2.0.0
description: >
  Planificación de medios estratégica — digital y 360 — para cualquier mercado del mundo. Usar SIEMPRE cuando el usuario necesite: plan de medios, estrategia de medios, mix de canales, distribución de presupuesto por medio, selección de plataformas digitales o tradicionales, alcance y frecuencia, recomendaciones por mercado/país/región, análisis de ecosistema digital local, o cuando diga "¿en qué medios pongo la campaña?", "dame un mix de medios", "cómo distribuyo el presupuesto", "qué medios usar en [país]", "plan de pauta", "planificación de medios", "¿dónde comunico esto?". Esta skill trabaja en modo colaborativo: si el brief es insuficiente hace las preguntas más importantes antes de proponer cualquier estrategia. Una recomendación de medios sin contexto suficiente es cara y equivocada.
---

# Media Planning v2 — Estrategia de Medios Digital y 360°

---

## Arquitectura de dos capas (v2)

La skill está dividida en **capa de lógica** y **capa de datos**.
Son independientes. La lógica no cambia. Los datos se actualizan solos.

```
CAPA DE LÓGICA (no cambia con el tiempo)
  references/00-source-arbitration.md   ← Árbitro de fuentes — CARGAR SIEMPRE PRIMERO
  references/01-brief-intake.md         ← Diagnóstico y preguntas críticas
  references/06-07-mix-measurement.md   ← Proceso de planificación y métricas

CAPA DE DATOS (se actualiza independientemente)
  data/global-ecosystems.md             ← Datos globales + metadatos de fecha
  data/ecuador-andean.md                ← Ecuador + andinos + metadatos
  data/latam-regions.md                 ← LATAM subregional + metadatos
  data/global-markets.md                ← Asia, Europa, Norteamérica, Oceanía
  data/client-sources.md                ← Fuentes del cliente (vacío por defecto)
  data/injected-research.md             ← Estudios recibidos en sesión (vacío por defecto)
```

**Regla de operación**: Los datos de `data/client-sources.md` e `data/injected-research.md`
tienen prioridad absoluta sobre cualquier dato en los otros archivos de la capa de datos.
Si hay conflicto entre fuentes, aplica la jerarquía definida en `references/00-source-arbitration.md`.

---

## Protocolo de activación (siempre en este orden)

### Paso 0 — Árbitro de fuentes (OBLIGATORIO antes de cualquier recomendación)
Cargar `references/00-source-arbitration.md`.

**INSTRUCCIÓN DE FECHA**: Antes de evaluar cualquier archivo de datos,
leer la fecha actual del sistema o del contexto de la conversación.
Usarla para comparar contra el campo `next_update_expected` de cada
archivo en `/data/`. Si ese campo ya pasó: el archivo es Tier 4 automáticamente
y debe dispararse el bloque de alerta al usuario antes de continuar.

No asumir que los datos del archivo están vigentes porque dicen "2025".
Verificar contra la fecha real de hoy, no contra el año del archivo.

### Paso 1 — Diagnóstico de brief
Cargar `references/01-brief-intake.md`.
Si el brief es insuficiente, preguntar antes de continuar.

### Paso 2 — Cargar datos del mercado correspondiente
Cargar el archivo de datos relevante de `/data/`.
Aplicar la jerarquía de fuentes definida en Paso 0.

### Paso 3 — Construir el plan
Cargar `references/06-07-mix-measurement.md`.
Generar la estrategia con los datos validados.

---

## Cuándo actualizar cada capa

```
CAPA DE LÓGICA — Actualizar cuando:
  □ Cambia la metodología de planificación
  □ Se agregan nuevos tipos de mercado o nuevos objetivos
  □ Se detecta un gap estructural en el proceso

CAPA DE DATOS — Actualizar cuando:
  □ We Are Social / DataReportal publica nuevo reporte (enero y julio)
  □ Mentinno publica nuevo Estado Digital Ecuador (trimestral)
  □ eMarketer actualiza proyecciones de inversión regional
  □ Una plataforma importante cambia significativamente su penetración
  □ El cliente entrega una investigación nueva
  □ Más de 12 meses desde la última actualización de un archivo de datos

DATOS DEL CLIENTE — Siempre disponibles, siempre prioritarios:
  □ El cliente puede entregar datos en cualquier momento de la sesión
  □ Se ingresan en data/client-sources.md o data/injected-research.md
  □ Inmediatamente reemplazan los datos de referencia en el mercado correspondiente
```

---

## Las preguntas que el cliente no ve pero que cambian todo

```
1. ¿A qué hora está la audiencia en cada canal?
2. ¿Cuál es la velocidad de internet del target real?
3. ¿Qué medios usa la competencia? ¿Qué territorio está libre?
4. ¿El target ve TV lineal o streaming?
5. ¿Hay estacionalidad cultural crítica?
6. ¿El presupuesto permite estar presente o solo hacer una aparición?
7. ¿Hay un canal de conversión o solo de comunicación?
```

---

## Principio de no-complacencia en medios

```
❌ No recomendar el canal "de moda" si el target no está ahí
❌ No distribuir presupuesto "equitativamente" para parecer comprehensivo
❌ No ignorar medios offline si el target los consume
❌ No asumir que "digital funciona en todos los mercados igual"
❌ No omitir el costo real de producción de contenido por canal
❌ No usar datos desactualizados cuando hay fuentes más recientes disponibles
❌ No ignorar datos del cliente en favor de benchmarks de referencia
```
