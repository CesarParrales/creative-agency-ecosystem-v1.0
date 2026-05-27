# Módulo 04 · Sistema Visual — Look & Feel Moderno

## Filosofía de diseño

```
EDITORIAL SOBRE CORPORATIVO
  Los mejores decks de agencia hoy se parecen más a una revista
  de diseño que a una presentación de PowerPoint de 2015.
  Tipografía grande. Espacio. Color con intención. Muy poco texto.

LOS TRES PRINCIPIOS:
  1. Una jerarquía visual por slide (hay un elemento dominante)
  2. Espacio en blanco intencional (lo vacío también diseña)
  3. Texto que impacta, no que informa
```

---

## Sistema tipográfico moderno

### Tamaños y jerarquía

```
HERO / IMPACTO:    60-80pt bold  → Para el insight principal, el concepto
TÍTULO DE SLIDE:   36-44pt bold  → El mensaje de la slide
SUBTÍTULO:         24-28pt       → El contexto o la explicación
DATO GRANDE:       64-80pt bold  → Para números protagonistas
BODY:              16-18pt       → Texto de soporte (mínimo)
CAPTION / FUENTE:  10-12pt       → Fuentes, notas al pie
LABEL:             11-13pt bold  → Etiquetas, categorías
```

### Fuentes recomendadas para estilo moderno

```
COMBINACIÓN 1 — Editorial bold (premium, agencia)
  Título:  Calibri Bold / Arial Black
  Body:    Calibri Light / Calibri

COMBINACIÓN 2 — Tecnológico limpio
  Título:  Arial Black o Trebuchet MS Bold
  Body:    Calibri o Arial

COMBINACIÓN 3 — Corporativo moderno
  Título:  Georgia Bold (si el cliente es más conservador)
  Body:    Calibri

REGLA UNIVERSAL:
  Solo 2 fuentes por deck — nunca más.
  La variedad tipográfica se logra con tamaño y peso, no con fuentes distintas.
```

### Uso de uppercase y espaciado

```
UPPERCASE + LETTER SPACING = señal de sofisticación

Uso correcto:
  Labels de sección:  "ESTRATEGIA DE MARCA"  [12pt, charSpacing: 4-6]
  Subtítulos cortos:  "MERCADO ECUADOR 2025"  [14pt, charSpacing: 3]
  Tags de categoría:  "INSIGHT"  [11pt, charSpacing: 5]

NO usar uppercase en:
  Títulos de slide largos (más de 4 palabras)
  Body text
  Bullets
```

---

## Sistema de color

### Estructura de paleta por deck

```
COLOR DOMINANTE (60-70% del deck):
  Generalmente el fondo base.
  Puede ser blanco puro, negro, o un gris muy oscuro.
  Define si el deck es "claro" u "oscuro".

COLOR SECUNDARIO (20-30%):
  Superficie de slides de contenido.
  Complementa al dominante.

COLOR ACENTO (5-10%):
  Solo para elementos de alto impacto: números, palabras clave,
  bordes de slides hero, iconos activos.
  Un solo color de acento. Nunca dos.
```

### Paletas modernas recomendadas para agencia

```
PALETA 1 — Dark Premium (para clientes de lujo / premium)
  Dominante:  #0A0A0A (negro casi puro)
  Secundario: #1A1A1A (negro suave)
  Acento:     #FF6B35 (naranja energético) o #C9A96E (dorado)
  Texto:      #FFFFFF / #CCCCCC
  Ideal para: automotriz premium, lujo, tecnología B2B

PALETA 2 — White Editorial (clean, agencia moderna)
  Dominante:  #FFFFFF (blanco)
  Secundario: #F4F4F4 (gris muy suave)
  Acento:     #1A1A2E (azul marino oscuro) o #E63946 (rojo)
  Texto:      #1A1A1A / #555555
  Ideal para: consumer goods, retail, startups

PALETA 3 — Deep Blue Executive (confianza, seriedad)
  Dominante:  #0D1B2A (azul marino muy oscuro)
  Secundario: #1B2A3B
  Acento:     #00A8E8 (azul eléctrico) o #FFD700 (dorado)
  Texto:      #FFFFFF / #B0C4DE
  Ideal para: financiero, legal, corporativo

PALETA 4 — Terracotta Warm (marca con propósito)
  Dominante:  #FAFAFA (blanco cálido)
  Secundario: #F5EDE0 (crema muy suave)
  Acento:     #B85042 (terracota) o #2C5F2D (verde bosque)
  Texto:      #2C2C2C / #666666
  Ideal para: FMCG, alimentos, wellness, marcas con purpose

PALETA 5 — Gradient Slate (tecnológico moderno)
  Dominante:  #1C1C2E (slate oscuro)
  Secundario: #2D2D44
  Acento:     #7B2FBE (púrpura) o #00F5D4 (teal neón)
  Texto:      #FFFFFF / #AAAACC
  Ideal para: tech, SaaS, fintech, gaming

PALETA PERSONALIZADA (cuando el cliente tiene brand guidelines):
  Tomar el color primario de la marca como acento.
  Construir el resto en neutros (blanco/negro/gris).
  Nunca imponer la paleta de la agencia sobre la del cliente.
```

---

## Reglas visuales no negociables

```
✓ Márgenes mínimos: 0.5" en todos los lados (0.75" ideal)
✓ Un elemento dominante por slide (el ojo necesita donde ir primero)
✓ Texto alineado a la izquierda siempre (excepto slide hero centrado)
✓ Números grandes: siempre con contexto en texto pequeño
✓ Imágenes: siempre con overlay si hay texto encima
✓ Colores: máximo 3 por slide (dominante + secundario + acento)

✗ NUNCA líneas decorativas bajo títulos (señal de IA 2023)
✗ NUNCA barras de color en header o footer
✗ NUNCA texto en Arial 12pt sin jerarquía visual
✗ NUNCA más de 5 bullets por slide
✗ NUNCA fondo crema/beige por defecto
✗ NUNCA logos flotando sin propósito en cada slide
✗ NUNCA clip art o íconos de stock gratuito de baja calidad
```

---

---

# Módulo 05 · Patrones de Layout por Tipo de Slide

## Coordenadas para pptxgenjs (LAYOUT_16x9: 10" x 5.625")

### Layout Hero — Texto grande centrado

```javascript
// Fondo de color sólido
slide.addShape(pptx.shapes.RECTANGLE, {
  x: 0, y: 0, w: 10, h: 5.625, fill: { color: "0A0A0A" }
});

// Label de sección (uppercase)
slide.addText("INSIGHT", {
  x: 0.6, y: 0.5, w: 8.8, h: 0.3,
  fontSize: 11, bold: true, color: "FF6B35",
  charSpacing: 5
});

// El mensaje principal (grande)
slide.addText("El consumidor que nunca pensó en sus llantas", {
  x: 0.6, y: 1.2, w: 8.8, h: 2.5,
  fontSize: 44, bold: true, color: "FFFFFF",
  valign: "middle"
});

// Línea de contexto (pequeña)
slide.addText("El insight que cambia la estrategia de Continental Ecuador", {
  x: 0.6, y: 4.2, w: 7, h: 0.5,
  fontSize: 14, color: "AAAAAA"
});
```

### Layout Split — Mitad imagen, mitad texto

```javascript
// Bloque izquierdo (color / imagen)
slide.addShape(pptx.shapes.RECTANGLE, {
  x: 0, y: 0, w: 4.8, h: 5.625, fill: { color: "1A1A2E" }
});

// Número o dato grande en el bloque izquierdo
slide.addText("74%", {
  x: 0.3, y: 1.5, w: 4.2, h: 2,
  fontSize: 80, bold: true, color: "FF6B35",
  align: "center", valign: "middle"
});

slide.addText("de propietarios de autos premium", {
  x: 0.3, y: 3.8, w: 4.2, h: 0.8,
  fontSize: 13, color: "CCCCCC", align: "center"
});

// Contenido en bloque derecho
slide.addText("El espacio disponible", {
  x: 5.2, y: 0.6, w: 4.4, h: 0.7,
  fontSize: 24, bold: true, color: "1A1A1A"
});

// Puntos de contenido
slide.addText([
  { text: "APY habla al consumidor promedio", options: { breakLine: true } },
  { text: "GTE lidera en volumen y cobertura", options: { breakLine: true } },
  { text: "Nadie habla al conductor premium", options: { breakLine: true } },
  { text: "Continental puede ser ese territorio", options: { breakLine: false } }
], {
  x: 5.2, y: 1.6, w: 4.4, h: 2.5,
  fontSize: 16, color: "333333",
  bullet: { code: "2013", color: "FF6B35" }
});
```

### Layout Quote — Cita grande

```javascript
// Comilla decorativa
slide.addText("\u201C", {
  x: 0.4, y: 0.2, w: 1.5, h: 1.5,
  fontSize: 120, color: "FF6B35", bold: true
});

// La cita
slide.addText("El auto que elegiste no te preguntó si pensaste en las llantas. Nosotros sí.", {
  x: 0.6, y: 1.2, w: 8.8, h: 2.5,
  fontSize: 28, bold: true, color: "1A1A1A",
  italic: true
});

// La fuente
slide.addText("— Plataforma creativa Continental Ecuador, 2025", {
  x: 0.6, y: 4.5, w: 8, h: 0.4,
  fontSize: 12, color: "999999"
});
```

### Layout Grid — 2x2 o 3 columnas

```javascript
// Para 3 métricas o 3 canales
const cols = [
  { x: 0.5, label: "Meta", value: "$9,800", pct: "28%", desc: "Brand + Consideración" },
  { x: 3.8, label: "YouTube", value: "$8,400", pct: "24%", desc: "Storytelling + Brand" },
  { x: 7.1, label: "OOH Digital", value: "$7,000", pct: "20%", desc: "Salience física" }
];

cols.forEach(col => {
  // Card background
  slide.addShape(pptx.shapes.ROUNDED_RECTANGLE, {
    x: col.x, y: 0.8, w: 2.9, h: 3.8,
    fill: { color: "F4F4F4" }, line: { color: "E0E0E0", width: 0.5 }
  });
  // Canal label
  slide.addText(col.label, {
    x: col.x + 0.15, y: 1.1, w: 2.6, h: 0.4,
    fontSize: 11, bold: true, color: "FF6B35", charSpacing: 3
  });
  // Valor grande
  slide.addText(col.value, {
    x: col.x + 0.15, y: 1.7, w: 2.6, h: 1,
    fontSize: 36, bold: true, color: "1A1A1A"
  });
  // Porcentaje
  slide.addText(col.pct, {
    x: col.x + 0.15, y: 2.8, w: 2.6, h: 0.5,
    fontSize: 20, color: "555555"
  });
  // Descripción
  slide.addText(col.desc, {
    x: col.x + 0.15, y: 3.4, w: 2.6, h: 0.8,
    fontSize: 12, color: "888888"
  });
});
```

### Layout Timeline / Flight

```javascript
// Línea base del timeline
slide.addShape(pptx.shapes.LINE, {
  x: 0.8, y: 3.2, w: 8.5, h: 0,
  line: { color: "CCCCCC", width: 1 }
});

const fases = [
  { x: 0.8, w: 2.8, label: "ENCENDIDO", weeks: "Sem 1-3", color: "FF6B35" },
  { x: 3.8, w: 2.8, label: "CONSTRUCCIÓN", weeks: "Sem 4-7", color: "1A1A2E" },
  { x: 6.8, w: 2.3, label: "ACTIVACIÓN", weeks: "Sem 8-10", color: "B85042" }
];

fases.forEach(fase => {
  slide.addShape(pptx.shapes.ROUNDED_RECTANGLE, {
    x: fase.x, y: 1.0, w: fase.w, h: 1.8,
    fill: { color: fase.color }, line: { type: "none" }
  });
  slide.addText(fase.label, {
    x: fase.x + 0.1, y: 1.15, w: fase.w - 0.2, h: 0.6,
    fontSize: 11, bold: true, color: "FFFFFF",
    align: "center", charSpacing: 2
  });
  slide.addText(fase.weeks, {
    x: fase.x + 0.1, y: 2.0, w: fase.w - 0.2, h: 0.4,
    fontSize: 13, color: "FFFFFF", align: "center"
  });
});
```
