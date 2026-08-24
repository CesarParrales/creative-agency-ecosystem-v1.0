# Módulo 05 · Design Read y Pre-Flight (Adaptado al Ecosistema)

## Propósito

Condensar lo esencial de Taste Skill v2 §0 y §14, enriquecido con reglas
del ecosistema. Usar cuando upstream no está instalado o como capa previa
obligatoria cuando sí lo está.

Fuente canónica completa: skill upstream `design-taste-frontend`.

---

## 05.1 Design Read — obligatorio antes de código

Leer el brief (ver `00-ecosystem-intake.md`) e inferir:

1. **Tipo de página** — landing, portfolio, redesign, editorial
2. **Vibe words** — del usuario o del concepto creativo
3. **Referencias** — URLs, marcas, anti-referencias
4. **Audiencia** — define estética, no el gusto del modelo
5. **Assets de marca** — obligatorios si existen
6. **Restricciones** — compliance, accesibilidad, mercado

Emitir una línea (plantilla en `02-brand-bridge.md` §02.6).

Si el brief es ambiguo entre dos estéticas opuestas, **una pregunta**, no cinco.

---

## 05.2 Anti-default discipline (bans de alto impacto)

No usar por defecto (salvo que el Design Read lo pida explícitamente):

```
❌ Gradiente purple/blue "AI slop"
❌ Hero centrado sobre dark mesh genérico
❌ Tres feature cards iguales en fila
❌ Glassmorphism en todo
❌ Inter + slate-900 como combo default
❌ Lucide icons mezclados sin criterio (upstream prefiere Phosphor/Hugeicons)
❌ Animaciones loop infinitas en todo
❌ Placeholder "Lorem" o secciones "TODO"
❌ Logos de clientes inventados
❌ #000000 puro como fondo (usar off-black)
```

---

## 05.3 Stack default (si el proyecto no define otro)

Alineado con upstream v2:

```
Framework:     React / Next.js (RSC default)
Styling:       Tailwind v4
Animation:     Motion (import from "motion/react")
Fonts:         next/font o self-host — nunca Google Fonts <link> en prod
Icons:         @phosphor-icons/react (prioridad upstream)
State motion:  useMotionValue — no useState para scroll/pointer continuo
```

Si el cliente tiene design system (Material, Carbon, Polaris), **usar el
oficial** — ver upstream §2 Brief → Design System Map.

---

## 05.4 Pre-flight checklist (ecosistema + upstream)

Marcar honestamente antes de entregar:

```
ESTRATEGIA Y MARCA
  □ Design Read declarado con contexto de ecosistema
  □ Paleta/tipografía respetan brand-management (si existían)
  □ Emoción del concepto coherente con la UI
  □ CTA alineado con full-stack-marketing / brief web

CALIDAD VISUAL
  □ No hay patrones de la lista anti-default sin justificación
  □ Tipografía con jerarquía clara (display + body distintos)
  □ Espaciado generoso en marketing; denso solo si DENSITY dial lo pide
  □ Hover/focus/active en elementos interactivos
  □ Dark mode coherente si aplica (upstream §8)

TÉCNICO
  □ min-height: 100dvh — no height: 100vh en heroes
  □ Transform/opacity para animaciones — no top/left/width tweens
  □ Responsive: layout asimétrico colapsa bien en mobile
  □ Sin dependencias inventadas — package.json coherente
  □ Core Web Vitals considerados (ver creative-production-inventory/data/)

CONTENIDO
  □ Sin placeholders ni secciones omitidas (output-skill)
  □ Microcopy en idioma del mercado
  □ writing-standards aplicado a textos visibles
  □ Datos de demo realistas, no 99.99% redondo

ENTREGA
  □ Assets faltantes listados explícitamente
  □ Preview ejecutable o instrucciones claras de run
  □ Deuda técnica señalada si aplica
```

Si algún ítem falla, corregir antes de entregar — no declarar "listo".

---

## 05.5 Redesign — reglas adicionales

Si la tarea es redesign (variante `redesign-existing-projects`):

```
1. Auditar codebase existente — no reescribir desde cero sin motivo
2. Preservar funcionalidad y rutas
3. Mejorar tipografía, color, layout, estados — incremental
4. Documentar patrones genéricos encontrados y cómo se corrigieron
```

---

## 05.6 Image-first — reglas adicionales

Si la tarea usa `image-to-code`:

```
1. Generar referencia visual ANTES del código (si hay herramienta de imagen)
2. Analizar jerarquía, spacing, type del reference
3. Implementar fielmente — no "reinterpretar" hacia el default slop
4. Hero legible en laptop 13" — no comprimir todo en un board tiny
```

Coordinar prompts de imagen con `prompt-engineer` si el ecosistema está activo.
