---
name: frontend-taste
version: 1.0.0
upstream: Leonxlnx/taste-skill @ tasteskill.dev
upstream_default_skill: design-taste-frontend
description: >
  Capa de ejecución frontend anti-slop del ecosistema. Usar cuando el usuario
  necesite: landing page, micrositio, portfolio, redesign de web existente,
  UI de campaña, prototipo en código, pantallas mobile, brand kit visual en
  código, o cuando diga "hazme la web", "no quiero que se vea genérica",
  "rediseña esta página", "implementa el KV en web", "landing de la campaña".
  Conecta el contexto de marca (brand-strategy, brand-management,
  neurocreativity) con Taste Skill upstream. No reemplaza estrategia ni concepto:
  traduce brief validado en interfaces que no parecen template de IA.
---

# Frontend Taste — Ejecución Anti-Slop del Ecosistema

Esta skill es el **adaptador** entre el ecosistema creativo-estratégico y
[Taste Skill](https://www.tasteskill.dev) (framework open source de Leon Lin).
No duplica las reglas técnicas completas upstream: las **enriquece con contexto
de marca** y **enruta a la variante correcta**.

---

## Posición en la cadena

```
brand-strategy          → Posicionamiento, audiencia, tono de marca
        ↓
advertising-insight     → Tensión humana, insight
        ↓
neurocreativity         → Territorio visual, emoción, concepto
        ↓
creative-production-inventory → Piezas web/landing en el inventario
        ↓
frontend-taste          ← AQUÍ: implementación frontend con calidad de agencia
        ↓
software-engineering-sdlc   (solo si el entregable es producto/app completo)
```

**Regla de nivel:** esta skill opera en **ejecución UI/frontend**. No genera
posicionamiento, no escribe copy de campaña, no planifica medios.

---

## Arquitectura de dos capas

```
LÓGICA (references/) — estable, adaptada al ecosistema
  00-ecosystem-intake.md       Intake desde skills upstream del suite
  01-variant-routing.md        Qué variante Taste Skill cargar
  02-brand-bridge.md           Mapeo marca → Design Read → dials
  03-chain-integration.md      Handoffs con producción y SDLC
  04-upstream-install.md       Instalación y sincronización upstream
  05-design-read-protocol.md   Protocolo Design Read + pre-flight adaptado

DATOS (data/) — actualizables
  upstream-catalog.md          Catálogo de 13 skills Taste Skill
  upstream-sync.md             Versión upstream, install, next_update_expected
```

---

## Protocolo de activación

### Paso 0 — Verificar contexto de marca
Cargar `references/00-ecosystem-intake.md`.

Si hay outputs de `brand-strategy`, `brand-management` o `neurocreativity`
en la sesión, extraer: audiencia, tono, paleta, tipografía, restricciones,
territorio visual y emoción central.

**Sin brief mínimo:** tipo de página, audiencia y referencia de tono →
preguntar antes de generar código (máximo 3 preguntas, priorizadas por impacto).

### Paso 1 — Declarar Design Read
Cargar `references/05-design-read-protocol.md`.
Emitir una línea **Design Read** antes de cualquier código o diseño.

### Paso 2 — Enrutar variante upstream
Cargar `references/01-variant-routing.md`.
Elegir la skill Taste Skill correcta (default: `design-taste-frontend` v2).

### Paso 3 — Instalar o verificar upstream
Cargar `references/04-upstream-install.md`.
Si la skill upstream no está instalada, ejecutar el comando de install
antes de implementar.

### Paso 4 — Aplicar puente de marca
Cargar `references/02-brand-bridge.md`.
Traducir plataforma de marca y concepto creativo a dials y restricciones
de Taste Skill (VARIANCE / MOTION / DENSITY).

### Paso 5 — Implementar con pre-flight
Seguir las reglas de la variante upstream instalada.
El pre-flight del ecosistema (§14 upstream + checklist en
`05-design-read-protocol.md`) debe pasar antes de entregar.

---

## Cuándo NO usar esta skill

- Dashboards, tablas de datos densas, flujos multi-paso de producto SaaS
  → usar `software-engineering-sdlc` + design system del cliente.
- Solo estrategia o concepto, sin implementación
  → quedarse en `brand-strategy` / `neurocreativity`.
- Solo inventario de piezas
  → `creative-production-inventory` (esta skill entra después).
- Email HTML transaccional
  → specs en `creative-production-inventory/data/video-audio-web-specs.md`.

---

## Instalación upstream (resumen)

```bash
# Default recomendado — v2 experimental, nombre estable
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth

# Variante GPT/Codex con más varianza de layout
npx skills add Leonxlnx/taste-skill --skill gpt-tasteskill --full-depth

# Redesign de proyecto existente
npx skills add Leonxlnx/taste-skill --skill redesign-existing-projects --full-depth
```

Detalle completo: `references/04-upstream-install.md` y `data/upstream-sync.md`.

---

## Cross-references

| Necesidad | Skill |
|---|---|
| Posicionamiento, audiencia, plataforma de marca | `brand-strategy` |
| Assets existentes, guidelines, consistencia | `brand-management` |
| Territorio visual, emoción, concepto | `neurocreativity` |
| Brief web, specs, inventario de piezas | `creative-production-inventory` |
| Prompts para generación de referencias visuales | `prompt-engineer` |
| App completa, arquitectura, CI/CD | `software-engineering-sdlc` |
| Calidad de texto en UI y microcopy | `writing-standards` |

---

## Fuente upstream

- Sitio: https://www.tasteskill.dev
- Repo: https://github.com/Leonxlnx/taste-skill
- Licencia upstream: MIT (ver repo upstream)
- Crédito: framework por Leon Lin (@lexnlin). Este adaptador es propiedad del ecosistema creativo.
