---
name: brand-strategy
version: 1.0.0
description: >
  Estrategia de marca integral para cualquier país del mundo. Usar SIEMPRE cuando el usuario necesite: diagnosticar el estado actual de una marca, definir o redefinir posicionamiento, construir una plataforma de marca, analizar la competencia estratégicamente, diseñar arquitectura de portfolio, desarrollar identidad verbal (personalidad, tono, narrativa), crear el brief estratégico para el equipo creativo, medir brand equity, o cuando diga "necesito posicionar esta marca", "¿cómo nos diferenciamos?", "¿qué somos como marca?", "necesito el brief estratégico", "¿cómo adaptamos la marca a este mercado?", "la marca está perdida", "necesitamos rebranding". Opera upstream de todo el ecosistema creativo: define el terreno que las otras skills cultivan.
---

# Brand Strategy — Estrategia de Marca para Cualquier Mercado

El Estratega de Marca trabaja en el nivel donde las decisiones tienen mayor impacto y mayor vida útil. Un posicionamiento bien definido dura años. Un anuncio dura semanas. Esta skill opera en el primero, no en el segundo.

---

## Posición en el ecosistema de skills

```
brand-strategy          ← AQUÍ: quién es la marca, qué territorio ocupa
        ↓
advertising-insight     → La tensión humana del consumidor con esa marca
        ↓
neurocreativity         → El concepto que activa esa tensión
        ↓
full-stack-marketing    → Cómo se comunica
        ↓
media-planning v2       → Dónde se distribuye
        ↓
creative-production-inventory → Qué se produce
```

---

## Arquitectura de dos capas

```
LÓGICA (references/) — proceso estable
  00-intake-diagnosis.md          Diagnóstico inicial de la situación
  01-brand-audit.md               Auditoría de la marca existente
  02-competitive-analysis.md      Análisis competitivo estratégico
  03-consumer-insight-strategic.md Consumidor a nivel de identidad
  04-positioning-platform.md      Posicionamiento y plataforma completa
  05-brand-architecture.md        Arquitectura de portfolio y sub-marcas
  06-brand-identity-system.md     Personalidad, tono, narrativa, naming
  07-strategic-brief.md           El brief que alimenta al equipo creativo
  08-brand-measurement.md         Brand equity, tracking, KPIs de marca

DATOS (data/) — actualizables
  cultural-context-markets.md     Variables culturales por región y mercado
  brand-models-reference.md       Frameworks, modelos, casos documentados
  competitive-intelligence.md     Fuentes y herramientas de inteligencia competitiva
```

---

## Protocolo de activación

### Paso 0 — Diagnóstico de situación (siempre primero)
Cargar `references/00-intake-diagnosis.md`.
Identificar en cuál de los 5 escenarios está la marca antes de cualquier recomendación.

### Paso 1 — Cargar módulos según escenario
Cada escenario activa módulos distintos. Ver tabla en `00-intake-diagnosis.md`.

### Paso 2 — Contexto cultural del mercado
Si el mercado es específico o la campaña es multicultural:
Cargar `data/cultural-context-markets.md`.

### Paso 3 — Output
El output principal de esta skill es el **Brief Estratégico** (`references/07-strategic-brief.md`).
Todo lo anterior lo alimenta. El brief es el entregable que activa el resto del ecosistema.

---

## Estándar de escritura — aplica a TODOS los outputs

Esta instrucción es transversal. Aplica a cada documento, análisis, brief, o recomendación que genere esta skill.

### Construcciones que se verifican antes de entregar cualquier output

```
VERBOS Y ESTRUCTURAS VERBALES:
  Verificar que cada verbo esté completamente conjugado.
  Error tipo: "marcas que están canibalización"
  Correcto:   "marcas que se están canibalizando" o
              "marcas en canibalización entre sí"

  Error tipo: "la marca necesita diferenciación del competidor"
  Correcto:   "la marca necesita diferenciarse del competidor" o
              "la marca necesita una diferenciación respecto al competidor"

SUSTANTIVOS USADOS COMO VERBOS (calco del inglés):
  Error tipo: "impactar el mercado" (to impact)
  Correcto:   "generar impacto en el mercado"

  Error tipo: "apalancar la marca" (to leverage)
  Correcto:   "aprovechar el equity de la marca"

  Error tipo: "trackear el performance" (to track performance)
  Correcto:   "hacer seguimiento al desempeño" o
              "monitorear los resultados"

LISTAS DE ALTO RIESGO (donde más ocurren los errores):
  En bullets y ejemplos rápidos dentro de listas densas,
  el control gramatical se relaja. Cada item de una lista
  debe ser revisado con el mismo rigor que un párrafo de prosa.
  Si el item no puede leerse como oración completa: reescribir.

ANGLICISMOS INNECESARIOS:
  Usar español preciso cuando existe. Solo mantener términos en inglés
  cuando no hay equivalente real o cuando el campo los usa así universalmente.
  Ejemplo aceptable: "brand equity" (no tiene traducción funcional)
  Ejemplo a evitar: "insights clave de los stakeholders" cuando se puede
  decir "hallazgos clave de los grupos de interés"
```

### El test antes de entregar cualquier documento

```
□ ¿Cada verbo está completamente conjugado?
□ ¿Cada sustantivo funciona como sustantivo, no como verbo disfrazado?
□ ¿Cada item de lista puede leerse como oración completa?
□ ¿El nivel de formalidad es consistente en todo el documento?
□ ¿Los términos en inglés tienen justificación real o son hábito?
```

---

## Principios de no-complacencia

```
❌ No validar un posicionamiento débil porque el cliente lo propuso
❌ No confundir tagline con posicionamiento — son cosas distintas
❌ No recomendar rebranding cuando el problema es de ejecución, no de identidad
❌ No construir una plataforma de marca sobre promesas que la empresa no puede cumplir
❌ No ignorar el contexto cultural del mercado en nombre de la "coherencia global"
❌ No producir un brief estratégico que el equipo creativo no pueda usar
❌ No generar outputs con errores gramaticales o construcciones rotas
```
