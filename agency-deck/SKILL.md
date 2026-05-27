---
name: agency-deck
version: 1.0.0
description: >
  Convierte el output del ecosistema estratégico en presentaciones ejecutivas
  para el cliente. Diseño moderno con tipografía grande, look and feel editorial,
  y narrativa de agencia. Usar cuando el usuario necesite: presentar una estrategia
  de marca, defender un concepto creativo, presentar un plan de medios, mostrar
  resultados de campaña, hacer un pitch a un cliente nuevo, o cuando diga
  "hazme el deck", "prepara la presentación", "arma las slides", "necesito
  presentarle esto al cliente". Siempre usa el skill de pptx para producción.
  Esta skill define QUÉ va en el deck y CÓMO se ve. pptx define CÓMO se construye.
---

# Agency Deck — Presentaciones Ejecutivas para Agencia y Cliente

El trabajo estratégico más sólido muere en una presentación mediocre.
Esta skill convierte el pensamiento del ecosistema en decks que se ven
profesionales, se defienden en sala, y hacen que el cliente diga que sí.

---

## Relación con el skill de pptx

```
agency-deck     → define: narrativa, contenido, estructura, look & feel
     ↓
pptx skill      → ejecuta: construcción técnica del .pptx con pptxgenjs
     ↓
output          → archivo .pptx descargable listo para presentar
```

Antes de construir cualquier deck, leer:
  /mnt/skills/public/pptx/SKILL.md
  /mnt/skills/public/pptx/pptxgenjs.md

---

## Arquitectura

```
NARRATIVA Y CONTENIDO
  references/00-intake.md              ← Qué información necesita antes de armar
  references/01-deck-types.md          ← Tipos de deck por situación de agencia
  references/02-narrative-structure.md ← Cómo se cuenta la historia en slides
  references/03-slide-system.md        ← Sistema de slides por tipo de contenido

DISEÑO Y VISUAL
  references/04-visual-system.md       ← Look & feel moderno, tipografía grande
  references/05-layout-patterns.md     ← Layouts específicos por tipo de slide

DATOS DE REFERENCIA
  data/color-themes.md                 ← Temas de color por categoría y cliente
  data/typography-system.md           ← Sistema tipográfico editorial moderno
```

---

## Protocolo de activación

```
PASO 1 — Identificar el tipo de deck (references/01-deck-types.md)
PASO 2 — Extraer el contenido del ecosistema (references/00-intake.md)
PASO 3 — Definir la narrativa y estructura (references/02-narrative-structure.md)
PASO 4 — Seleccionar el sistema visual (references/04-visual-system.md)
PASO 5 — Construir slide por slide (references/03-slide-system.md)
PASO 6 — Producir el .pptx (pptx skill)
```

---

## Principio de diseño central

```
MENOS TEXTO. MÁS IMPACTO.

Un deck de agencia no es un documento de Word partido en slides.
Es una secuencia de impactos visuales con texto que refuerza,
no texto con imágenes que decoran.

Regla de oro:
  Si una slide tiene más de 30 palabras de cuerpo: reescribir.
  Si una slide no tiene un elemento visual dominante: rediseñar.
  Si el cliente puede leer toda la slide en 5 segundos: está bien.
  Si necesita más de 10 segundos para procesarla: está mal.
```

---

## Estándar de escritura

Ver writing-standards/SKILL.md — aplica a todo el texto del deck.
Específico para presentaciones:

```
Títulos de slide: máximo 8 palabras. Acción o insight, no descripción.
  Malo:  "Análisis del comportamiento del consumidor ecuatoriano"
  Bueno: "El consumidor que nunca pensó en sus llantas"

Bullets: máximo 5 palabras cada uno. Si necesita más: es un párrafo.
Números grandes: siempre con contexto en texto pequeño al lado.
Citas o insights: en comillas, grande, como protagonistas de la slide.
```
