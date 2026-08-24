# Módulo 03 · Integración en la Cadena del Ecosistema

## Propósito

Definir handoffs explícitos: qué recibe esta skill, qué entrega, y cuándo
escalar a otras skills del suite.

---

## 03.1 Entradas esperadas

| Skill upstream | Qué aporta a frontend-taste |
|---|---|
| `brand-strategy` | Audiencia, posicionamiento, personalidad, diferenciación |
| `brand-management` | Guidelines, assets, tokens, restricciones de uso |
| `neurocreativity` | Territorio visual, emoción, principios de atención/memoria |
| `advertising-insight` | Tensión humana (informa tono, no copy final) |
| `full-stack-marketing` | Objetivo de conversión, propuesta de valor, CTA primario |
| `creative-production-inventory` | Brief web §04.4, secciones, specs, herramienta |
| `market-intelligence` | Landing Page Audit → alimenta `redesign-existing-projects` |
| `prompt-engineer` | Prompts optimizados para imagegen o referencias visuales |

---

## 03.2 Salidas típicas

```
ENTREGABLES DE CÓDIGO
  - Landing / micrositio (React/Next.js + Tailwind v4 default upstream)
  - Componentes UI de campaña reutilizables
  - Redesign incremental de codebase existente
  - DESIGN.md (si se usa stitch-skill upstream)

ENTREGABLES DE DISEÑO (sin código)
  - Referencias visuales vía imagegen-* o brandkit
  - Audit de redesign documentado

DOCUMENTACIÓN PARA EL EQUIPO
  - Design Read declarado
  - Lista de assets usados vs. placeholders pendientes
  - Checklist pre-flight completado
  - Deuda técnica señalada (accesibilidad, performance)
```

---

## 03.3 Escalado a software-engineering-sdlc

Pasar de frontend-taste a SDLC cuando el brief incluye:

```
□ Autenticación de usuarios
□ Base de datos y persistencia
□ API propia o integraciones backend
□ Multi-tenant o roles de usuario
□ CI/CD, staging, producción
□ App mobile nativa (no solo responsive web)
□ SLA, monitoring, incident response
```

frontend-taste puede **iniciar** el frontend de un MVP, pero la arquitectura
completa pertenece a `software-engineering-sdlc`.

---

## 03.4 Integración con creative-production-inventory

```
FASE INVENTARIO (creative-production-inventory)
  → Define QUÉ piezas web existen, specs, plazos, herramientas

FASE EJECUCIÓN (frontend-taste)
  → Implementa las piezas web del inventario aprobadas

FEEDBACK LOOP
  → Cambios de scope web → client-management + project-ops
  → Nuevas secciones → actualizar inventario antes de codear
```

Piezas web típicas del inventario que esta skill ejecuta:

- Landing de campaña
- Micrositio de producto
- Página de registro / thank-you
- Componentes embed (widget, banner interactivo)
- Variante mobile-first de landing

---

## 03.5 Integración con agency-deck

Si el entregable incluye presentación al cliente:

```
1. frontend-taste produce la interfaz o mockups
2. agency-deck empaqueta screenshots + Design Read + rationale
3. No mezclar código crudo en el deck ejecutivo — capturas + link a preview
```

---

## 03.6 Integración con performance-analytics

Post-lanzamiento:

```
- Core Web Vitals: specs en creative-production-inventory/data/
- Landing Page Audit previo: market-intelligence
- A/B de CTA/copy: full-stack-marketing + performance-analytics
- frontend-taste implementa variantes visuales, no diseña el experimento
```

---

## 03.7 Integración con writing-standards

Todo copy visible en UI (headlines, labels, errores, CTAs) sigue
`writing-standards/SKILL.md`:

- Verbos conjugados en microcopy
- Paralelismo en listas de features
- Registro consistente con la marca
- Términos en inglés solo cuando el producto los usa (CTA "Sign up" en SaaS US)

La skill upstream genera copy en inglés por default. **Adaptar al idioma
del mercado** definido en brand-strategy.
