---
data_file: upstream-catalog
last_updated: 2026-08-24
validity_period: 3 months
next_update_expected: 2026-11-24
upstream_repo: Leonxlnx/taste-skill
upstream_site: https://www.tasteskill.dev
notes: >
  Catálogo de skills upstream de Taste Skill. Verificar en tasteskill.dev
  si hay skills nuevas o renombradas antes de next_update_expected.
  Install names tomados de la documentación oficial (agosto 2026).
---

# Catálogo Upstream — Taste Skill

13 skills publicadas en https://www.tasteskill.dev (v2 experimental default).

---

## Core

| Skill folder | Install `--skill` | Cuándo usar |
|---|---|---|
| taste-skill | `design-taste-frontend` | Default v2. Landing, portfolio, web nueva. Brief inference + design systems + pre-flight. |
| taste-skill-v1 | `design-taste-frontend-v1` | Legacy. Solo si v2 rompe un proyecto pinned. |
| gpt-tasteskill | `gpt-tasteskill` | Variante más estricta para GPT/Codex. Más varianza de layout y motion. |
| output-skill | `output-skill` | Complemento. Evita placeholders y entregas incompletas. |

---

## Workflows especializados

| Skill folder | Install `--skill` | Cuándo usar |
|---|---|---|
| redesign-skill | `redesign-existing-projects` | Audit-first upgrade de sitio/app existente. |
| image-to-code-skill | `image-to-code` | Generar referencia visual → analizar → implementar. |
| stitch-skill | `stitch-skill` | Reglas semánticas Google Stitch + export DESIGN.md. |

---

## Estilos visuales

| Skill folder | Install `--skill` | Cuándo usar |
|---|---|---|
| soft-skill | `high-end-visual-design` | Calmo, premium, whitespace, motion suave. |
| minimalist-skill | `minimalist-skill` | Editorial product UI, color contenido, jerarquía estricta. |
| brutalist-skill | `brutalist-skill` | Swiss/brutalista, tipografía dura, contraste alto. |

---

## Generación de imagen (sin código)

| Skill folder | Install `--skill` | Cuándo usar |
|---|---|---|
| imagegen-frontend-web | `imagegen-frontend-web` | Mockups web premium, art direction fuerte. |
| imagegen-frontend-mobile | `imagegen-frontend-mobile` | Pantallas mobile, flows multi-screen. |
| brandkit | `brandkit` | Brand kit visual: logo, color, type, mockups. |

---

## Mapeo ecosistema → upstream

| Brief del ecosistema | Skills upstream recomendadas |
|---|---|
| Landing campaña nueva | `design-taste-frontend` + opcional `output-skill` |
| Redesign post-audit | `redesign-existing-projects` |
| Concepto → web sin Figma | `image-to-code` o `design-taste-frontend` |
| Presentación brand kit | `brandkit` |
| SaaS B2B trust-first | `design-taste-frontend` (dials bajos, ver 02-brand-bridge) |
| Portfolio creativo | `design-taste-frontend` o `high-end-visual-design` |
| Mockups para deck cliente | `imagegen-frontend-web` → `agency-deck` |

---

## Contenido destacado v2 (upstream)

Secciones nuevas en `design-taste-frontend` (2026):

- §0 Brief inference
- §2 Brief → design system map (Material, Fluent, Carbon, shadcn, GOV.UK…)
- §8 Dark mode protocol
- §11 Redesign protocol
- §12 Block library schema
- §14 Hard pre-flight check

Detalle: https://www.tasteskill.dev/guides/skills
