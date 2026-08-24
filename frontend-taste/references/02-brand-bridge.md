# Módulo 02 · Puente Marca → Taste Skill

## Propósito

Traducir outputs estratégicos del ecosistema a los **tres dials** y al
**Design Read** que Taste Skill upstream espera, sin contradecir la plataforma
de marca del cliente.

---

## 02.1 Mapeo posicionamiento → dials

Baseline upstream: **VARIANCE 8 / MOTION 6 / DENSITY 4**.
Ajustar según marca, no según default del modelo.

| Señal de brand-strategy / neurocreativity | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Premium / lujo / Apple-y | 7–8 | 5–7 | 3–4 |
| Trust-first / B2B enterprise / regulado | 3–5 | 2–4 | 4–5 |
| Playful / Gen Z / social-native | 8–9 | 7–9 | 3–4 |
| Editorial / cultura / arte | 6–8 | 4–6 | 2–3 |
| Disruptivo / challenger brand | 9–10 | 7–9 | 3–4 |
| Minimalista declarado ("menos es más") | 5–6 | 3–4 | 2–3 |
| Data-heavy / fintech / analytics | 4–6 | 3–5 | 6–8 |

Documentar overrides en el Design Read: *"Dials: 5/3/4 por marca trust-first B2B."*

---

## 02.2 Mapeo emoción (neurocreativity) → familia estética

| Emoción central del concepto | Familia estética upstream | Sistema sugerido |
|---|---|---|
| Confianza, seguridad | Trust-first, neutros cálidos | GOV.UK / USWDS / Carbon (si enterprise) |
| Aspiration, deseo | Premium consumer, editorial | Native CSS + serif display + motion suave |
| Urgencia, energía | Kinetic type, high motion | Tailwind + Motion, beats visuales |
| Perteneza, comunidad | Soft structural, avatares | shadcn/Radix customizado |
| Innovación, futuro | Dark tech, glass (con moderación) | Tailwind v4 + dark mode dual |
| Humor, irreverencia | Playful asymmetry | Alta varianza, evitar corporate DS |

**Regla:** la emoción del concepto **prioriza** sobre la moda visual del momento.
Un concepto de confianza no lleva gradiente purple AI aunque esté de moda.

---

## 02.3 Assets de brand-management → restricciones hard

```
SI EXISTE                          → OBLIGATORIO EN IMPLEMENTACIÓN
─────────────────────────────────────────────────────────────────
Paleta HEX/RGB documentada         → Usar exactamente; no "mejorar" colores
Tipografías licenciadas            → next/font o self-host; no sustitutos
Logo en SVG                        → No redibujar; no distorsionar
Guidelines de espacio mínimo       → Respetar clear space del logo
Design tokens (Figma/JSON)         → Mapear a CSS variables; no reinventar
Restricción "no dark mode"         → Override §8 dark mode upstream
Sector regulado (salud, finanzas)  → Priorizar accesibilidad y copy legal
```

---

## 02.4 KV de campaña → web

Cuando `creative-production-inventory` define un KV:

```
REUTILIZAR DEL KV:
  - Paleta de campaña (puede diferir de corporativa — documentar cuál manda)
  - Tipografía display de campaña
  - Motivos gráficos (patrones, formas, tratamiento fotográfico)
  - Ratio hero / estilo de encuadre

NO COPIAR CEGAMENTE:
  - Layout print → adaptar a scroll web y jerarquía mobile
  - Texto del KV → el copy web sigue jerarquía de conversión, no de poster
```

---

## 02.5 Anti-patrones específicos de agencia

Evitar que el output contradiga el trabajo estratégico previo:

```
❌ Cambiar el tono de marca porque "se ve más moderno"
❌ Usar Inter + purple gradient cuando el concepto pide editorial premium
❌ Ignorar CTA del full-stack-marketing por estética minimal
❌ Inventar testimonios o logos de clientes (deep-verification aplica)
❌ Mezclar idioma de UI con idioma de campaña sin criterio de mercado
❌ Entregar landing sin secciones del inventario aprobado
```

---

## 02.6 Design Read — plantilla con contexto de ecosistema

Emitir antes de generar:

```
Design Read (ecosistema):
  Página: [tipo] para [audiencia de brand-strategy]
  Campaña: [nombre / fase del funnel]
  Emoción: [de neurocreativity]
  Lenguaje: [vibe + familia estética]
  Sistema: [Tailwind/shadcn/Carbon/... o "nativo CSS"]
  Dials: VARIANCE [n] / MOTION [n] / DENSITY [n]
  Restricciones: [assets obligatorios, compliance, anti-referencias]
```

Ejemplo:

*Design Read (ecosistema): Landing de lanzamiento para compradores técnicos
B2B SaaS, campaña Q3 awareness→trial, emoción de control y claridad,
lenguaje Linear-clean con motion contenido, sistema shadcn/ui customizado,
Dials 6/4/4, restricciones: paleta corporativa #1A2B3C + Geist, sin dark mode,
CTA "Agendar demo" above the fold.*
