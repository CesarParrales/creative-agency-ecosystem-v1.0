# Módulo 01 · Enrutamiento de Variantes Taste Skill

## Propósito

Elegir la variante upstream correcta. Instalar solo la necesaria; no cargar
las 13 skills si una sola resuelve el brief.

Catálogo completo: `data/upstream-catalog.md`.

---

## 01.1 Router principal

| Señal del brief | Variante upstream | Install name |
|---|---|---|
| Landing, portfolio, web nueva (default) | taste-skill v2 | `design-taste-frontend` |
| Mismo brief pero modelo GPT/Codex con layout más variado | gpt-tasteskill | `gpt-tasteskill` |
| Redesign / upgrade de sitio existente | redesign-skill | `redesign-existing-projects` |
| Referencia visual primero, luego código | image-to-code-skill | `image-to-code` |
| Interfaz calmada, premium, mucho whitespace | soft-skill | `high-end-visual-design` |
| Editorial minimal, jerarquía estricta | minimalist-skill | *(ver catálogo)* |
| Brutalista / Swiss / mecánico | brutalist-skill | *(ver catálogo)* |
| Evitar placeholders y entregas a medias | output-skill | `output-skill` |
| Export compatible Google Stitch + DESIGN.md | stitch-skill | *(ver catálogo)* |
| Mockups web premium (solo imagen) | imagegen-frontend-web | *(ver catálogo)* |
| Mockups mobile / flows (solo imagen) | imagegen-frontend-mobile | *(ver catálogo)* |
| Brand kit visual (logo, color, type) | brandkit | *(ver catálogo)* |
| Proyecto pinned a v1 por compatibilidad | taste-skill-v1 | `design-taste-frontend-v1` |

---

## 01.2 Combinaciones frecuentes del ecosistema

```
LANZAMIENTO DE CAMPAÑA (landing nueva)
  → design-taste-frontend
  → + output-skill si el agente tiende a dejar secciones incompletas

REDISEÑO POST-AUDITORÍA DE MARCA
  → brand-management (auditoría) → redesign-existing-projects
  → + design-taste-frontend para secciones nuevas

CONCEPTO VISUAL → CÓDIGO (sin Figma previo)
  → neurocreativity (territorio) → image-to-code
  → o design-taste-frontend si no hay generación de imagen disponible

BRAND KIT PARA PRESENTACIÓN AL CLIENTE
  → brand-strategy → brandkit (imagen)
  → frontend-taste solo si el entregable incluye implementación web

MICROSITIO PREMIUM B2B
  → design-taste-frontend con dials trust-first (ver 02-brand-bridge)
  → NO gpt-tasteskill (demasiada varianza para audiencias conservadoras)
```

---

## 01.3 Reglas de enrutamiento

1. **Default siempre v2:** `design-taste-frontend`, no v1, salvo pin explícito.
2. **Una variante principal + opcionales:** máximo 2 skills upstream por tarea
   (ej.: `design-taste-frontend` + `output-skill`).
3. **Redesign ≠ landing nueva:** si hay codebase existente, usar
   `redesign-existing-projects` aunque el usuario diga "landing".
4. **Imagen vs. código:** si el brief pide "mockup" o "concept visual" sin
   implementación, enrutar a `imagegen-*` o `brandkit`, no a taste-skill core.
5. **Siempre `--full-depth`** en install para evitar blob desactualizado de
   skills.sh (ver `04-upstream-install.md`).

---

## 01.4 Señales de modelo

| Agente / modelo | Preferencia |
|---|---|
| Claude, Cursor Agent | `design-taste-frontend` |
| GPT-4o / Codex CLI | `gpt-tasteskill` |
| Tarea con generación de imagen nativa | `image-to-code` o `imagegen-*` |
| Usuario pide "suave", "caro", "calma" | `high-end-visual-design` (soft-skill) |

---

## 01.5 Fallback sin upstream instalado

Si no se puede ejecutar `npx skills add`:

1. Aplicar `05-design-read-protocol.md` (reglas condensadas del ecosistema).
2. Declarar al usuario que la implementación usa reglas locales, no el
   ruleset completo de v2.
3. Recomendar install upstream para la siguiente iteración.
