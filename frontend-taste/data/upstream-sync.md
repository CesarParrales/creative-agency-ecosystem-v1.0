---
data_file: upstream-sync
last_updated: 2026-08-24
validity_period: 1 month
next_update_expected: 2026-09-24
upstream_version_label: v2-experimental
upstream_default_install_name: design-taste-frontend
notes: >
  v2 es default pero aún experimental según upstream. Revisar CHANGELOG
  del repo Leonxlnx/taste-skill mensualmente. Fecha actual del sistema
  al verificar: comparar contra next_update_expected.
---

# Sincronización Upstream — Taste Skill

---

## Estado registrado (agosto 2026)

| Campo | Valor |
|---|---|
| Repo | https://github.com/Leonxlnx/taste-skill |
| Sitio | https://www.tasteskill.dev |
| Versión upstream | v2 (experimental) — default sobre v1 |
| Install name estable | `design-taste-frontend` |
| Skills totales | 13 (+ router interno) |
| Licencia | MIT |

---

## Comando de install verificado

```bash
npx skills add Leonxlnx/taste-skill --skill design-taste-frontend --full-depth
```

Alternativa interactiva (terminal humano):

```bash
npx skills add Leonxlnx/taste-skill --full-depth
```

---

## Verificación de vigencia

```
FECHA ACTUAL: [leer del contexto de la conversación]

Si fecha_actual > next_update_expected (2026-09-24):
  → Tier 4 automático para datos de install/version
  → Alertar al usuario ANTES de recomendar install
  → Ofrecer: A) continuar con advertencia
             B) usuario verifica tasteskill.dev
             C) buscar CHANGELOG upstream en GitHub
```

---

## Changelog upstream relevante (resumen)

- **v2 experimental:** rewrite 2026 — brief inference, design system map,
  dark mode, redesign protocol, pre-flight estricto.
- **Install name estable:** proyectos pinned a v1 usan `--skill design-taste-frontend-v1`.
- **--full-depth obligatorio** para agents: evita registry blob desactualizado.

Fuente: https://github.com/Leonxlnx/taste-skill/blob/main/CHANGELOG.md

---

## Security assessment (skills.sh)

| Skill | Gen | Socket | Snyk |
|---|---|---|---|
| design-taste-frontend | Med | 0 alerts | Med |
| hyperframes-animation | Med | 0 alerts | Med |

Revisar skills con scripts antes de install en entornos sensibles.
Detalle: https://skills.sh/Leonxlnx/taste-skill

---

## Relación con frontend-taste (ecosistema)

```
frontend-taste/          ← Adaptador permanente en el repo del suite
.agents/skills/...       ← Upstream instalado por proyecto/campaña
```

No vendorizar el repo upstream completo en el suite: se desactualiza rápido.
El adaptador `frontend-taste` es la capa estable; upstream se refresca con npx.
