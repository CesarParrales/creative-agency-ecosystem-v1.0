---
name: creative-production-inventory
version: 1.0.0
description: >
  Convierte un concepto creativo validado en un inventario completo de piezas de producción para el equipo digital y creativo. Usar SIEMPRE cuando el usuario necesite: generar el listado de piezas de una campaña, saber qué producir después de definir el concepto, crear briefs de producción por disciplina, generar prompts de IA generativa para bocetos o prototipos, o cuando diga "¿qué piezas necesitamos?", "dame el inventario de producción", "¿qué le entrego al equipo?", "¿qué formatos necesitamos?", "¿cuánto cuesta producir esto?". Esta skill es el eslabón final de la cadena creativa: recibe el output de advertising-insight y neurocreativity, y lo convierte en trabajo ejecutable.
---

# Creative Production Inventory — Del Concepto a la Producción

Este skill transforma una idea validada en un inventario ejecutable. No genera conceptos — los recibe. No planifica medios — los asume del plan. Su trabajo es hacer la pregunta que el equipo creativo raramente responde con suficiente detalle: **¿exactamente qué se produce, para qué canal, en qué formato, con qué especificaciones, en cuánto tiempo, y con qué herramientas?**

---

## Posición en la cadena de skills

```
advertising-insight      → La tensión humana + el insight
        ↓
neurocreativity          → El concepto validado neurológicamente
        ↓
full-stack-marketing     → Estrategia y posicionamiento
        ↓
media-planning v2        → Dónde y cómo se distribuye
        ↓
creative-production-inventory  → Qué se produce y cómo
        ↓
frontend-taste           → Implementación web/UI anti-slop (Taste Skill)
```

---

## Arquitectura de dos capas

```
LÓGICA (references/) — no cambia con el tiempo
  00-intake-from-creative.md    Leer el concepto y mapearlo
  01-inventory-logic.md         Construir el inventario por velocidad
  02-design-system-check.md     Verificar assets de marca
  03-genai-workflow-logic.md    Flujos de IA generativa por suite
  04-production-brief-format.md Brief por disciplina
  05-reactive-protocol.md       Sistema de reacción a tendencias social
  06-approval-versions.md       Gestión de versiones y aprobaciones

DATOS (data/) — se actualizan independientemente
  platform-specs.md             Dimensiones por plataforma (trimestral)
  video-audio-specs.md          Specs audiovisual + audio branding
  web-app-specs.md              Web, micrositios, PWA, apps
  genai-suites.md               Suites de producción generativa
  design-trends-current.md      Tendencias de diseño — vigencia 6-12 meses
  influencer-brief-templates.md Templates por plataforma y categoría
```

---

## Protocolo de activación

### Paso 0 — Leer el concepto creativo
Cargar `references/00-intake-from-creative.md`.
Extraer: insight, tensión emocional, concepto central, plataforma de comunicación, mercado, target, y plan de medios si existe.
**Sin concepto definido: no generar inventario.** El inventario sin concepto produce piezas sin alma.

### Paso 1 — Verificar el sistema de diseño
Cargar `references/02-design-system-check.md`.
Confirmar qué assets de marca existen antes de especificar piezas.

### Paso 2 — Construir el inventario en dos velocidades
Cargar `references/01-inventory-logic.md`.
Separar siempre:
- **Inventario planificado** (KV, medios, web, mailing — todo lo que se diseña con tiempo)
- **Inventario reactivo** (capacidad de reacción en social — no piezas, sino protocolo)

### Paso 3 — Especificar formatos y generar prompts de IA
Cargar los archivos de datos relevantes de `/data/`.
Cargar `references/03-genai-workflow-logic.md` para los prompts.

### Paso 4 — Generar briefs por disciplina
Cargar `references/04-production-brief-format.md`.

---

## Las dos velocidades — principio fundamental

```
VELOCIDAD 1 — PLANIFICADA (KV y sistema visual)
  Qué es: Todo lo que se diseña, aprueba y produce antes del lanzamiento
  Vida útil: Duración de la campaña (semanas a meses)
  Tendencias aplicables: Diseño gráfico, tipografía, paleta, composición
                         (vigencia 6-12 meses — van en data/design-trends-current.md)
  Regla: Cada pieza es una expresión del mismo sistema visual.
         La consistencia es el medio. El KV se potencializa con los medios.

VELOCIDAD 2 — REACTIVA (social media en tiempo real)
  Qué es: La capacidad de reaccionar a una tendencia cuando aparece
  Vida útil: Horas a días — lo viral de hoy es arqueología mañana
  Tendencias aplicables: NINGUNA puede planificarse en advance.
                         La skill provee el PROTOCOLO, no las tendencias.
  Regla: No existe "tendencia de TikTok" en el inventario.
         Existe un slot de reacción con recursos pre-aprobados.
```

---

## Output del inventario

El inventario final tiene dos partes:

**Parte A — Inventario planificado**
Tabla completa de piezas con: nombre, disciplina, canal/plataforma, formato/dimensiones, versiones, propósito en el funnel, suite de producción recomendada, prompts de IA generativa, estimación de horas, y responsable sugerido.

**Parte B — Protocolo reactivo social**
No una lista de piezas sino un sistema: señales de activación, flujo de aprobación express, templates pre-adaptados, recursos reservados, y brief de influencer rápido.

---

## Preguntas que cambian el inventario — hacer si no están en el brief

```
□ ¿Existe un sistema de diseño o brand guidelines para esta marca?
□ ¿Qué formatos creativos ya están producidos o en producción?
□ ¿Cuántos idiomas necesita la campaña?
□ ¿Hay restricciones de accesibilidad (WCAG, subtítulos obligatorios)?
□ ¿Cuál es el presupuesto estimado de producción (aparte de medios)?
□ ¿Hay fechas inamovibles de entrega por canal?
□ ¿El equipo es interno, agencia, o mixto?
□ ¿Qué suites de IA generativa tiene acceso el equipo?
```
