---
data_file: client-sources
last_updated: null
primary_source: Datos propios del cliente — se llenan durante la sesión
tier: 1
validity_period: per-session
notes: >
  Este archivo recibe datos propios del cliente durante cada sesión de planning.
  Tiene prioridad absoluta sobre todos los demás archivos de datos.
  Si está vacío, no hay Tier 1 disponible para este plan.
  Formato de ingreso: ver references/00-source-arbitration.md
---

# Fuentes Tier 1 — Datos Propios del Cliente

## Estado: VACÍO — sin datos del cliente ingresados

Para ingresar datos del cliente, el usuario debe proporcionar:
  - Resultados de campañas anteriores (CPMs reales, CTRs, ROAS)
  - Analytics de primera parte (GA4, Meta Pixel, CRM exports)
  - Investigaciones de mercado encargadas por el cliente
  - Briefings con datos de audiencia verificados

Una vez provistos, se documentan aquí con el formato definido en
references/00-source-arbitration.md y reemplazan automáticamente
los benchmarks de los archivos Tier 3.

