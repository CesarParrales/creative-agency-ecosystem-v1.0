# Módulo 00 · Protocolo de Contexto

## Propósito
Determinar quién es quién antes de analizar nada. El error más costoso
en análisis de mercado es asumir el rol de una entidad sin confirmación.

---

## 00.1 Las tres preguntas de activación

### Pregunta 1 — ¿Hay un cliente definido?

```
SÍ — hay un cliente:
  Declarar: "El cliente es [nombre]"
  Todo el análisis busca oportunidades PARA ese cliente.
  Los hallazgos sobre competidores se interpretan como
  ventajas o amenazas para el cliente.

NO — es research independiente:
  Declarar: "Analizamos [entidad] para conocerla"
  El output es un perfil neutral.
  Propósito: ¿para qué se usará este análisis después?
```

### Pregunta 2 — ¿Qué tipo de análisis?

```
TIPO A — Competencia vs. cliente
  "Analizar a X y Z como competidores de Y (cliente)"
  Orientación: ¿qué debilidades de X y Z puede aprovechar Y?
  Output: mapa de territorio disponible para Y

TIPO B — Research de entidad sola
  "Conocer a X de forma independiente"
  Sin cliente en escena todavía.
  Output: perfil completo de X — posicionamiento, mensajes, canales, gaps

TIPO C — Ecosistema completo
  "Mapear a X, Y, Z en la misma categoría"
  Puede o no haber cliente entre ellas.
  Output: mapa de todos + territorio disponible en la categoría
```

### Pregunta 3 — ¿A dónde va el output?

```
→ brand-strategy       → formatear como input para Módulo 02
→ advertising-insight  → formatear como input para Módulo 03
→ media-planning       → formatear como datos de inversión competitiva
→ neurocreativity      → formatear como mapa de territorios emocionales
→ Entregable propio    → formato de informe independiente
```

---

## 00.2 Plantilla de declaración de contexto

Completar al inicio de cada sesión de análisis:

```markdown
## CONTEXTO DE ANÁLISIS

Tipo:         [ ] A — Competencia vs. cliente
              [ ] B — Research independiente
              [ ] C — Ecosistema completo

Cliente:      [nombre / "ninguno"]
Competidores: [lista con rol de cada uno]
Entidades independientes: [lista]

Módulos a ejecutar:
  [ ] 01 Competitor Teardown
  [ ] 02 ICP Research
  [ ] 03 Landing Page Audit
  [ ] 04 Ads Audit
  [ ] 05 Ad Spend Allocator
  [ ] 06 Email Sequence
  [ ] 07 Content Repurposer
  [ ] 08 SEO Assistant
  [ ] 09 UTM Tracking

Destino del output: [skill del ecosistema / entregable independiente]
```

---

## 00.3 Señales de alerta

```
🚨 Se pide analizar una entidad sin declarar su rol
   → Preguntar: "¿Es cliente, competidor, o referencia independiente?"

🚨 Se pide auditoría de cuenta (módulo 04) de un competidor
   → Aclarar: "No tenemos acceso a sus datos internos.
     El análisis será con datos públicos observables."

🚨 El output va a otra skill pero el formato no es compatible
   → Adaptar el output al formato que espera la skill destino
     antes de entregarlo.

🚨 Se mencionan múltiples entidades sin claridad de cuál es el cliente
   → No continuar hasta declarar explícitamente: "el cliente es X"
```
