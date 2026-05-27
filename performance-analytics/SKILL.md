---
name: performance-analytics
version: 1.0.0
description: >
  Análisis e interpretación de performance de campañas y canales de comunicación.
  Recibe datos en cualquier formato (archivos adjuntos, datos pegados, o acceso
  via MCP), los normaliza, los evalúa contra benchmarks, y produce diagnósticos
  accionables. Usar cuando el usuario necesite: evaluar el rendimiento de una
  campaña, comparar canales, identificar qué funcionó y qué no, redistribuir
  presupuesto basado en datos, o preparar un reporte de resultados. Siempre
  solicita el contexto mínimo antes de analizar. Un número sin contexto no es
  un dato, es ruido.
---

# Performance Analytics — Análisis e Interpretación de Resultados

El análisis de performance no es describir números. Es responder tres preguntas:
¿qué pasó? ¿por qué pasó? ¿qué hacemos ahora? Esta skill transita las tres.

---

## Arquitectura

```
PROTOCOLO (siempre primero)
  references/00-data-intake-protocol.md  ← Recibir, validar, estructurar datos

LÓGICA DE ANÁLISIS
  references/01-normalization.md         ← Equivalencias cross-canal de métricas
  references/02-metric-hierarchy.md      ← Qué medir y en qué orden
  references/03-channel-analysis.md      ← Lógica específica por canal
  references/04-cross-channel.md         ← Síntesis y comparación entre canales
  references/05-diagnostic-framework.md  ← Del dato al diagnóstico a la acción
  references/06-reporting-formats.md     ← Formatos de output por audiencia

DATOS DE REFERENCIA
  data/channel-benchmarks.md             ← Benchmarks por canal y mercado
  data/attribution-models.md             ← Modelos de atribución
```

---

## Modos de entrada de datos

```
MODO 1 — Archivos adjuntos (modo principal)
  CSV, Excel, PDF exportado de cualquier plataforma
  El usuario adjunta el archivo y describe de dónde viene

MODO 2 — Datos pegados directamente
  El usuario copia y pega los números en el chat
  Útil para KPIs puntuales o análisis rápido

MODO 3 — Descripción verbal
  "Tuvimos X impresiones, Y clicks, Z conversiones"
  Para diagnóstico básico. Declarar: análisis con datos no verificados

MODO 4 — MCP (cuando disponible en el entorno)
  Google Analytics MCP, Meta Business MCP, etc.
```

---

## Protocolo de activación

```
PASO 1 — Recibir y validar (00-data-intake-protocol.md)
PASO 2 — Normalizar (01-normalization.md)
PASO 3 — Evaluar por canal y en síntesis (02 + 03 + 04)
PASO 4 — Diagnosticar y conectar al ecosistema (05)
PASO 5 — Reportar en el formato correcto (06)
```

---

## Jerarquía de fuentes

```
1. CRM propio / datos de ventas reales          ← Siempre prevalece
2. Google Analytics 4 / analytics primera parte
3. Plataforma de ads (tiende a sobreatribuir)
4. Reportes de agencia / third-party tools

Conflicto entre fuentes → declarar, usar jerarquía, nunca sumar sin deduplicar
```

---

## Privacidad

```
Los reportes pueden incluir datos personales identificables.
Instrucción: trabajar solo con agregados y métricas.
No reproducir datos personales individuales en ningún output.
Si el archivo contiene PII: confirmar autorización antes de procesar.
```

---

## Conexión con el ecosistema

```
Creative performance bajo     → neurocreativity
Canal con ROI bajo            → media-planning (redistribuir)
Landing convierte mal         → market-intelligence Módulo 03
Audiencia no responde         → advertising-insight
CPL alto persistente          → brand-strategy
```

---

## Principio de no-complacencia

```
❌ No describir números sin interpretarlos
❌ No reportar solo lo que funcionó
❌ No usar alcance/impresiones como éxito sin conectar con negocio
❌ No comparar períodos con condiciones distintas sin declararlo
❌ No aceptar atribución de la plataforma como verdad sin cuestionar
```
