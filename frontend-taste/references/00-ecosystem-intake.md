# Módulo 00 · Intake desde el Ecosistema

## Propósito

Antes de tocar código o diseño, extraer del ecosistema todo lo que Taste Skill
upstream no conoce: marca, campaña, mercado y restricciones del cliente.

---

## 00.1 Fuentes de contexto (orden de prioridad)

```
1. Brief explícito del usuario en esta sesión
2. Output de brand-management (assets, guidelines, tokens)
3. Output de brand-strategy (posicionamiento, audiencia, tono)
4. Output de neurocreativity (territorio visual, emoción central)
5. Output de creative-production-inventory (brief web §04.4)
6. Output de full-stack-marketing (objetivo de conversión, CTA)
```

Si hay conflicto entre fuentes, **brand-management gana** en assets visuales
y **brand-strategy gana** en posicionamiento y audiencia.

---

## 00.2 Checklist de intake mínimo

Extraer o confirmar antes de implementar:

```
MARCA Y CAMPAÑA
  □ Nombre de marca y categoría
  □ Mercado / idioma / registro (formal vs. cercano)
  □ ¿Es pieza de campaña o sitio evergreen?

AUDIENCIA Y OBJETIVO
  □ Audiencia primaria (quién decide, quién consume)
  □ Acción deseada (registro, compra, contacto, awareness)
  □ Nivel de sofisticación visual esperado por la audiencia

ASSETS EXISTENTES
  □ Logo (SVG/PNG), paleta HEX, tipografías licenciadas
  □ KV de campaña o moodboard aprobado
  □ Design system / Figma / Storybook (si existe)
  □ Restricciones legales o de compliance (salud, finanzas, sector público)

TIPO DE ENTREGABLE
  □ Landing de campaña
  □ Micrositio / sitio de producto
  □ Portfolio / sitio institucional
  □ Redesign de sitio existente
  □ Pantallas mobile (app o responsive)
  □ Solo referencia visual (brand kit / mockups)

REFERENCIAS
  □ URLs, screenshots o marcas de referencia nombradas
  □ Anti-referencias ("no queremos que se vea como X")
```

---

## 00.3 Estados de brief y respuesta

```
ESTADO A — Brief completo con outputs del ecosistema
  → Declarar Design Read y proceder sin preguntas adicionales.

ESTADO B — Brief parcial (tipo de página + audiencia, sin assets)
  → Proceder con Design Read explícito sobre supuestos documentados.
  → Marcar assets faltantes en el entregable.

ESTADO C — Solo "hazme una landing" sin contexto
  → Preguntar máximo 3 cosas, en este orden:
    1. Audiencia y objetivo de conversión
    2. Tono visual (ej.: premium / playful / trust-first / editorial)
    3. ¿Hay marca existente o es greenfield?

ESTADO D — Conflicto estrategia vs. estética pedida
  → Señalar el conflicto antes de implementar.
  → Ejemplo: marca trust-first B2B + estética "Awwwards experimental"
    requiere decisión explícita del usuario.
```

---

## 00.4 Qué NO inferir

- No inventar paleta corporativa si el cliente tiene guidelines.
- No cambiar posicionamiento de marca por preferencia estética del modelo.
- No asumir mercado: lo que funciona en LATAM consumer ≠ B2B enterprise US.
- No mezclar niveles: copy de campaña completo pertenece a
  `full-stack-marketing` / concepto, no a esta skill (salvo microcopy de UI).

---

## 00.5 Handoff desde creative-production-inventory

Si el inventario incluye landing o micrositio (§04.4 del brief web):

```
Del brief web extraer:
  - Objetivo de la página
  - Secciones requeridas (hero, features, social proof, CTA, legal)
  - Herramienta de prototipo declarada (Figma, v0, Framer, código directo)
  - Specs de performance (Core Web Vitals en data/web-app-specs.md)
  - Assets derivados del KV que deben reutilizarse
```

Si el inventario marca `Figma` o `v0.dev` como herramienta, esta skill puede
**implementar en código** cuando el usuario pida pasar de prototipo a producción.
