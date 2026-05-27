---
name: market-intelligence
version: 1.0.0
replaces: irinabuht12-oss/marketing-skills (todas las skills de Ryze AI)
description: >
  Inteligencia de mercado, auditoría de marca, análisis competitivo, research de audiencias,
  auditoría de cuentas de ads, análisis de landing pages, estrategia de contenido, SEO, email,
  y tracking. Reemplaza el conjunto de skills de Ryze AI con arquitectura del ecosistema,
  protocolo de contexto obligatorio, y estándar de escritura integrado. Usar cuando se necesite:
  analizar un competidor, auditar cuentas propias de ads, investigar una audiencia, evaluar una
  landing page, construir secuencias de email, auditar SEO, o generar UTMs. SIEMPRE cargar el
  protocolo de contexto primero para determinar si el análisis es de competencia vs. cliente,
  research independiente, o ecosistema completo.
---

# Market Intelligence — Inteligencia de Mercado y Auditoría

Esta skill reemplaza las 17 skills de Ryze AI con una arquitectura coherente,
protocolo de contexto obligatorio, y conexión explícita con el ecosistema estratégico.
El contenido técnico de Ryze está preservado y mejorado. Lo que se agrega:
contexto estratégico, jerarquía de análisis, y estándar de escritura.

---

## Arquitectura

```
CAPA DE CONTEXTO (siempre primero)
  references/00-context-protocol.md    ← Quién es quién, qué tipo de análisis

RESEARCH ESTRATÉGICO
  references/01-competitor-teardown.md ← Posicionamiento, mensajes, territorio
  references/02-icp-research.md        ← Audiencia, pain points, decisión de compra

AUDITORÍA DE EJECUCIÓN
  references/03-landing-page-audit.md  ← CRO, conversión, mensajes
  references/04-ads-audit.md           ← Google, Meta, LinkedIn, Reddit
  references/05-ad-spend-allocator.md  ← Distribución de presupuesto

PRODUCCIÓN DE CONTENIDO
  references/06-email-sequence.md      ← Secuencias, lifecycle, drip
  references/07-content-repurposer.md  ← Reutilización de contenido

TÉCNICO
  references/08-seo-assistant.md       ← SEO técnico, on-page, programmatic
  references/09-utm-tracking.md        ← UTMs, tracking, atribución

DATOS DE REFERENCIA
  data/platform-benchmarks.md          ← Benchmarks de plataformas (actualizable)
  data/seo-ranking-factors.md          ← Factores de ranking actuales
```

---

## Protocolo de activación — OBLIGATORIO

Antes de ejecutar cualquier módulo, identificar el contexto:

```
PASO 1 — ¿Quién es quién?
  □ ¿Hay un cliente definido?
  □ ¿Qué entidades se van a analizar?
  □ ¿Cada entidad es cliente, competidor, o referencia independiente?

PASO 2 — ¿Qué tipo de análisis?
  TIPO A: Competencia vs. cliente
    → Todo el output se orienta a oportunidades PARA el cliente
  TIPO B: Research de entidad sola
    → Perfil neutral sin favorecer a nadie
  TIPO C: Ecosistema completo
    → Mapear todas las entidades + identificar territorio disponible

PASO 3 — ¿A dónde va el output?
  → brand-strategy Módulo 02 (mapa competitivo)
  → advertising-insight (tensiones del consumidor)
  → media-planning (inversión y canales de competencia)
  → neurocreativity (territorios emocionales ocupados)
  → Entregable independiente

Sin estas tres respuestas: preguntar antes de ejecutar.
```

---

## Conexión con el ecosistema estratégico

```
market-intelligence produce →  brand-strategy consume
  Competitor Teardown           Módulo 02: Análisis competitivo
  ICP Research                  Módulo 03: Consumidor estratégico

market-intelligence produce →  advertising-insight consume
  ICP Research                  Tensiones del consumidor
  Competitor Teardown           Puntos ciegos de la categoría

market-intelligence produce →  media-planning consume
  Ads Audit (datos públicos)    Mix de medios de la competencia
  Ad Spend Allocator            Benchmarks de inversión por canal

market-intelligence produce →  creative-production-inventory consume
  Landing Page Audit            Benchmarks de ejecución
  Email Sequence                Templates de referencia
```

---

## Estándar de escritura

Ver `writing-standards/SKILL.md` — aplica a todos los outputs.
Específico para esta skill:

```
Los análisis de competencia NO son opiniones — son observaciones verificables.
Separar siempre:
  Dato observado:     "Su landing page tiene 4 CTAs distintos"
  Interpretación:     "Lo que sugiere ausencia de un objetivo primario"
  Recomendación:      "Para el cliente: concentrar en un solo CTA"

Nunca asumir datos internos de un competidor sin fuente.
Declarar explícitamente cuando un dato es estimado vs. verificado.
```
