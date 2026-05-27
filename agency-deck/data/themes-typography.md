---
data_file: color-themes
last_updated: 2025-05-26
validity_period: 24 months
next_update_expected: 2027-05-26
---

# Datos: Temas de Color por Categoría de Cliente

## Cómo elegir el tema correcto

```
PASO 1: ¿El cliente tiene brand guidelines con paleta definida?
  SÍ → usar su color primario como acento, construir en neutros
  NO → ir al PASO 2

PASO 2: ¿Cuál es la categoría del cliente?
  → Ver tabla de categorías abajo

PASO 3: ¿Cuál es el tono de la presentación?
  Premium/lujo/ejecutivo → temas oscuros (Dark Premium, Deep Blue)
  Moderno/digital/startup → temas claros (White Editorial, Gradient Slate)
  Cálido/propósito/FMCG → temas cálidos (Terracotta Warm)
  Corporativo/financiero → temas formales (Deep Blue Executive)
```

## Temas por categoría de cliente

```
AUTOMOTRIZ / LLANTAS / MOTORIZADO:
  Primero: Dark Premium (#0A0A0A + #FF6B35)
  Alternativa: Deep Blue Executive (#0D1B2A + #00A8E8)

LUJO / FASHION / PREMIUM:
  Primero: Dark Premium (#0A0A0A + #C9A96E dorado)
  Alternativa: White Editorial (#FFFFFF + #1A1A2E)

TECNOLOGÍA / SaaS / FINTECH:
  Primero: Gradient Slate (#1C1C2E + #7B2FBE)
  Alternativa: Deep Blue Executive (#0D1B2A + #00A8E8)

FMCG / ALIMENTOS / BEBIDAS:
  Primero: Terracotta Warm (#FAFAFA + #B85042)
  Alternativa: White Editorial (#FFFFFF + #2C5F2D verde)

FINANCIERO / SEGUROS / LEGAL:
  Primero: Deep Blue Executive (#0D1B2A + #FFD700)
  Alternativa: White Editorial (#FFFFFF + #1A1A2E)

SALUD / WELLNESS / FARMACÉUTICO:
  Primero: White Editorial (#FFFFFF + #028090 teal)
  Alternativa: Terracotta Warm con verde como acento

RETAIL / E-COMMERCE:
  Primero: White Editorial (#FFFFFF + #E63946 rojo)
  Alternativa: Gradient Slate

TURISMO / HOSPITALIDAD:
  Primero: Dark Premium con acento dorado
  Alternativa: White Editorial con azul oceánico

EDUCACIÓN / ONG / PROPÓSITO:
  Primero: Terracotta Warm (#FAFAFA + #2C5F2D)
  Alternativa: White Editorial con verde como acento

B2B / INDUSTRIAL / SERVICIOS:
  Primero: Deep Blue Executive
  Alternativa: White Editorial con azul marino

AGENCIA (pitch de la agencia misma):
  Dark Premium o el tema que mejor represente la personalidad de la agencia
```

## Especificaciones hex completas de cada tema

```
DARK PREMIUM:
  bg_primary:    "0A0A0A"   (fondo oscuro dominante)
  bg_secondary:  "1A1A1A"   (superficies de contenido)
  bg_card:       "252525"   (tarjetas y bloques)
  accent:        "FF6B35"   (naranja — o "C9A96E" dorado para lujo)
  text_primary:  "FFFFFF"
  text_secondary:"CCCCCC"
  text_muted:    "888888"
  border:        "333333"

WHITE EDITORIAL:
  bg_primary:    "FFFFFF"
  bg_secondary:  "F4F4F4"
  bg_card:       "EBEBEB"
  accent:        "1A1A2E"   (azul marino — o "E63946" rojo)
  text_primary:  "1A1A1A"
  text_secondary:"555555"
  text_muted:    "999999"
  border:        "E0E0E0"

DEEP BLUE EXECUTIVE:
  bg_primary:    "0D1B2A"
  bg_secondary:  "1B2A3B"
  bg_card:       "243447"
  accent:        "00A8E8"   (azul eléctrico — o "FFD700" dorado)
  text_primary:  "FFFFFF"
  text_secondary:"B0C4DE"
  text_muted:    "6B8CAD"
  border:        "2A3F54"

TERRACOTTA WARM:
  bg_primary:    "FAFAFA"
  bg_secondary:  "F5EDE0"
  bg_card:       "EDE0D0"
  accent:        "B85042"   (terracota — o "2C5F2D" verde)
  text_primary:  "2C2C2C"
  text_secondary:"666666"
  text_muted:    "999999"
  border:        "D4C4B0"

GRADIENT SLATE:
  bg_primary:    "1C1C2E"
  bg_secondary:  "2D2D44"
  bg_card:       "3A3A54"
  accent:        "7B2FBE"   (púrpura — o "00F5D4" teal neón)
  text_primary:  "FFFFFF"
  text_secondary:"AAAACC"
  text_muted:    "7777AA"
  border:        "444466"
```

---
data_file: typography-system
last_updated: 2025-05-26
validity_period: 24 months
next_update_expected: 2027-05-26
---

# Datos: Sistema Tipográfico para Decks Modernos

## Escala de tamaños completa

```
HERO (impacto máximo):
  fontSize: 64-80, bold: true
  Uso: insight central, concepto creativo, número protagonista

TITLE (título de slide):
  fontSize: 36-44, bold: true
  Uso: el mensaje de cada slide

HEADLINE (subtítulo o sección):
  fontSize: 24-28, bold: true
  Uso: contexto del título, header de sección

LABEL (etiquetas y categorías):
  fontSize: 11-13, bold: true, charSpacing: 4-6
  uppercase: true
  Uso: labels de sección, categorías, tags

BODY (texto de soporte):
  fontSize: 15-18
  Uso: explicaciones, contexto, bullets
  Regla: si hay más de 3 líneas de body, repensar la slide

DATA (números de datos):
  fontSize: 48-72, bold: true
  Uso: métricas, porcentajes, KPIs
  Siempre acompañar con label en fontSize: 12-14

CAPTION:
  fontSize: 10-12, color: text_muted
  Uso: fuentes, notas, disclaimers
```

## Combinaciones de fuentes disponibles en PowerPoint

```
Para decks que se abren en cualquier Mac/PC sin instalar fuentes:

SEGURAS UNIVERSALES:
  Arial Black + Calibri
  Georgia + Calibri
  Trebuchet MS + Calibri
  Impact + Arial

SEGURAS EN MAC (pueden no verse igual en PC):
  Helvetica Neue + Helvetica
  Futura + Gill Sans

PARA MEJOR COMPATIBILIDAD:
  Siempre usar Calibri para body
  Usar Arial Black o Calibri Bold para títulos grandes
  Evitar fuentes instaladas localmente que el cliente no tenga
```

## Instrucciones de aplicación en pptxgenjs

```javascript
// Sistema de constantes para consistencia
const FONT = {
  title: "Arial Black",
  body: "Calibri",
  label: "Calibri"
};

const SIZE = {
  hero:     72,
  title:    40,
  headline: 26,
  label:    12,
  body:     16,
  data:     60,
  caption:  11
};

// Uso correcto del charSpacing para uppercase labels
slide.addText("ESTRATEGIA DE MARCA", {
  fontFace: FONT.label,
  fontSize: SIZE.label,
  bold: true,
  charSpacing: 5,
  color: theme.accent
});

// Texto hero con línea de contexto
slide.addText("74%", {
  fontFace: FONT.title,
  fontSize: SIZE.data,
  bold: true,
  color: theme.accent
});

slide.addText("de propietarios de autos premium\nnunca ha pensado en las llantas", {
  fontFace: FONT.body,
  fontSize: 14,
  color: theme.text_secondary
});
```
