# Módulo 04 · Instalación y Sincronización Upstream

## Propósito

Instalar Taste Skill desde el repo upstream sin romper la convención del
ecosistema. Mantener skills actualizadas.

---

## 04.1 Comando base (recomendado)

```bash
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth
```

**Siempre usar `--full-depth`:** instala `main` actual del repo.
Sin ese flag, `skills add` puede servir un blob de skills.sh desactualizado
(varias horas de retraso).

---

## 04.2 Instalación por variante

```bash
# Core v2 (default)
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth

# GPT/Codex — más varianza de layout
npx skills add Leonxlnx/taste-skill --skill gpt-tasteskill --full-depth

# Redesign audit-first
npx skills add Leonxlnx/taste-skill --skill redesign-existing-projects --full-depth

# Image-first workflow
npx skills add Leonxlnx/taste-skill --skill image-to-code --full-depth

# Anti-placeholders
npx skills add Leonxlnx/taste-skill --skill output-skill --full-depth

# v1 legacy (solo si v2 rompe algo específico)
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend-v1 --full-depth

# Set completo (solo bajo pedido explícito — 13 skills, contexto pesado)
npx skills add Leonxlnx/taste-skill --all --full-depth
```

---

## 04.3 Dónde se instalan

Cursor y agentes compatibles escriben en:

```
.agents/skills/<nombre-upstream>/
.cursor/skills/<nombre-upstream>/
~/.cursor/skills/   (global)
```

Esta skill del ecosistema (`frontend-taste/`) vive en el **repo del suite**
y no se sobrescribe al instalar upstream.

---

## 04.4 Orden de carga recomendado

```
1. frontend-taste (ecosistema)     → intake + brand bridge + routing
2. design-taste-frontend (upstream) → reglas técnicas completas
3. Variante auxiliar si aplica      → output-skill, redesign, etc.
```

El agente debe leer **frontend-taste primero** en proyectos del ecosistema
para aplicar contexto de marca antes de las reglas genéricas upstream.

---

## 04.5 Verificación post-install

```bash
# Listar skills instaladas (depende del agente)
ls .agents/skills/ 2>/dev/null || ls .cursor/skills/ 2>/dev/null

# Confirmar que design-taste-frontend existe y SKILL.md es v2
head -5 .agents/skills/design-taste-frontend/SKILL.md 2>/dev/null
```

Señales de v2 en upstream: secciones §0 Brief Inference, §14 Hard Pre-flight,
§2 Brief → Design System Map.

---

## 04.6 Actualización

```bash
# Re-instalar la misma skill sobrescribe con main actual
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth -y
```

Consultar `data/upstream-sync.md` para versión registrada y
`next_update_expected`.

---

## 04.7 Seguridad

El registry skills.sh reporta riesgo **Med** en algunas skills upstream
(análisis Gen/Snyk). Antes de usar en repos de cliente:

```
□ Revisar SKILL.md y scripts/ de la variante instalada
□ No ejecutar scripts upstream sin inspeccionar
□ Preferir install en proyecto de campaña, no en repo del suite global
```

Detalle: https://skills.sh/Leonxlnx/taste-skill

---

## 04.8 Atribución

Taste Skill es open source por Leon Lin (MIT).
Sitio: https://www.tasteskill.dev
Repo: https://github.com/Leonxlnx/taste-skill

Este módulo no modifica el upstream; documenta cómo el ecosistema lo consume.
