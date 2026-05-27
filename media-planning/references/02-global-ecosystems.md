# Módulo 02 · Ecosistema Digital Global — CAPA DE LÓGICA

## ⚠️ Este archivo es un stub de enrutamiento (v2)

Los datos de ecosistemas globales se encuentran en:
  → data/global-ecosystems.md

Este módulo de lógica define CÓMO interpretar y aplicar esos datos,
no los datos en sí mismos. Los datos se actualizan independientemente.

---

## Cómo usar los datos globales

### Paso 1 — Verificar vigencia
Antes de aplicar cualquier dato de data/global-ecosystems.md:
  □ Revisar los metadatos: `last_updated` y `next_update_expected`
  □ Si `next_update_expected` ya pasó → tratar como Tier 4, alertar al usuario
  □ Verificar si hay datos de Tier 1 o Tier 2 en `/data/client-sources.md`
    o `/data/injected-research.md` que los reemplacen para este mercado

### Paso 2 — Seleccionar el nivel de granularidad correcto
Regla: siempre usar el dato más específico disponible.
  Ciudad > País > Subregión > Región > Global

Ejemplo: para una campaña en Guayaquil, NSE A/B:
  1. Buscar en data/client-sources.md (Tier 1) — dato específico de ese cliente
  2. Buscar en data/injected-research.md (Tier 2) — estudio de Ecuador/Guayaquil
  3. Buscar en data/ecuador-andean.md (Tier 3) — dato Ecuador por NSE
  4. Solo si ninguno de los anteriores existe: usar data/global-ecosystems.md

### Paso 3 — Aplicar las 4 variables estructurales
Ver data/global-ecosystems.md sección "Variables estructurales" para:
  □ TV vs. internet (según NSE y geografía del target)
  □ Velocidad de conexión (qué formatos son viables)
  □ Modelo regulatorio (qué restricciones aplican)
  □ Madurez del ecosistema (programmatic vs. compra directa)

### Paso 4 — Alertar si hay incertidumbre
Si los datos de un mercado específico no están cubiertos con suficiente
granularidad, declarar explícitamente en el plan:
"Dato estimado con referencia regional — validar con fuente local antes
de comprometer presupuesto en este mercado."

