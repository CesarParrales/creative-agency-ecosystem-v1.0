# Módulo 05 · Ad Spend Allocator

## Propósito
Distribuir el presupuesto de pauta entre canales con lógica estratégica,
no por intuición. Integrado con los datos de mercado de media-planning
para mercados específicos.

---

## 05.1 Intake

```
□ Presupuesto total disponible para medios: $___
□ Duración de la campaña: ___ semanas/meses
□ Objetivo principal:
  [ ] Awareness    [ ] Consideración    [ ] Conversión    [ ] Retención
□ Mercado: [país/ciudad]
□ Target: [descripción del segmento]
□ ¿Hay datos de campañas anteriores? [sí/no]
□ ¿Hay formatos creativos disponibles? [video / imagen / audio / otro]
```

---

## 05.2 Principio de distribución (Binet & Field)

```
REGLA BASE:
  60% → Brand building (canales emocionales, largo plazo, reach)
  40% → Sales activation (performance, conversión, corto plazo)

MODIFICADORES:
  Marca nueva:              70-80% brand / 20-30% performance
  Lanzamiento:              60% brand / 40% performance
  Campaña de activación:    40% brand / 60% performance
  Retención/loyalty:        20% brand / 80% CRM y retención

CRUCE CON MEDIA-PLANNING:
  Para mercados específicos, cargar data de media-planning
  para ajustar la distribución a los benchmarks del mercado local.
  Los CPMs varían significativamente por mercado y canal.
```

---

## 05.3 Distribución por escenario de presupuesto

```
MICRO (< $5,000):
  Concentrar en 2 canales máximo.
  Ser muy presente en pocos canales > estar débilmente en muchos.
  Recomendación: Meta (awareness) + Google SEM (conversión)

PEQUEÑO ($5,000 - $25,000):
  3 canales. Uno de reach, uno de consideración, uno de conversión.
  Ver recomendaciones específicas por mercado en media-planning.

MEDIO ($25,000 - $100,000):
  4-5 canales. Añadir OOH o YouTube para brand building.
  Incluir reserva de 10% para optimización.

GRANDE (> $100,000):
  Mix completo posible. TV si el target y mercado lo justifica.
  Programmatic como amplificador del mix principal.
```

---

## 05.4 Output del allocator

```markdown
## DISTRIBUCIÓN DE PRESUPUESTO — [Campaña] · [Mercado] · [Período]

Presupuesto total: $[X]
Objetivo: [awareness/consideración/conversión]
Split brand/activation: [X%/Y%]

| Canal | Rol | Presupuesto | % | Justificación |
|-------|-----|------------|---|---------------|
| [Canal 1] | [brand/activation] | $[X] | [X%] | [razón] |
| [Canal 2] | ... | $[X] | [X%] | [razón] |

Reserva de optimización: $[X] (10%)
Total ejecutable: $[X]

Nota de fuentes:
  Benchmarks de CPM: [fuente + fecha]
  Si datos > 3 meses: validar antes de comprometer presupuesto
```

---

---

# Módulo 06 · Email Sequence Writer

## Propósito
Construir secuencias de email con estructura narrativa real —
no plantillas genéricas. Cada secuencia tiene un objetivo,
una audiencia, y una lógica de progresión.

---

## 06.1 Intake del módulo

```
□ ¿Hay contexto de marca disponible? (brand-strategy / advertising-insight outputs)
□ Producto/servicio:
□ Audiencia de la secuencia: [descripción específica]
□ Tipo de secuencia:
  [ ] Welcome / onboarding (nuevo suscriptor o cliente)
  [ ] Nurture (lead no convertido)
  [ ] Post-compra (cliente nuevo)
  [ ] Re-engagement (inactivos)
  [ ] Lanzamiento de producto
  [ ] Otro: ___
□ Número de emails: ___
□ Intervalo entre emails: ___
□ Objetivo final de la secuencia (la acción que buscamos): ___
□ Tono de voz de la marca: [referencia al brand platform si existe]
```

---

## 06.2 Estructura de secuencias por tipo

### Welcome / Onboarding
```
Email 1 (inmediato):    Entregar lo prometido. Un solo enlace. Sin venta.
Email 2 (día 2-3):      Caso de uso más importante o historia de éxito.
Email 3 (día 4-5):      Responder la objeción principal del ICP.
Email 4 (día 6-7):      Prueba social específica (nombre real + resultado real).
Email 5 (día 8-10):     Ask suave — siguiente paso natural.

Regla: cada email tiene UNA idea y UN CTA.
Error clásico: meter todo en el email 1 "para aprovechar la atención".
```

### Nurture (lead frío)
```
Emails 1-3:  Contenido educativo — demostrar expertise sin vender
Emails 4-5:  Articular el problema que el lead tiene (sin nombrar el producto)
Emails 6-7:  Presentar la solución con prueba social
Email 8:     Oferta o invitación directa

Regla: la nutrición sin educación es spam.
       La educación sin orientación a acción es contenido, no nurture.
```

### Re-engagement
```
Email 1:  "¿Sigues interesado?" + recordatorio del valor
Email 2:  Algo nuevo que no sabían (novedad o actualización)
Email 3:  Oferta especial por reactivación
Email 4:  "¿Deseas darte de baja?" (paradoja de la libertad — convierte)
```

---

## 06.3 Principios de escritura para email

```
Subject line: El único trabajo es lograr la apertura.
  Curiosidad:   "El error que comete el 80% de [personas como ellos]..."
  Beneficio:    "[Resultado específico] en [tiempo]"
  Personal:     "[Nombre], tengo una pregunta"
  Directo:      "[Novedad/producto] ya disponible"

Preview text: Extiende el subject line — nunca "Ver en navegador".

Cuerpo:
  Una idea por email.
  Párrafos cortos (2-3 líneas máximo).
  Tono de persona a persona, no de empresa a lista.
  El CTA completa: "Quiero ___" → eso es el texto del botón.

Longitud:
  Corto (< 150 palabras): para emails de acción directa
  Medio (150-400 palabras): para nurture y educación
  Largo (> 400 palabras): solo si el contenido lo justifica
  El "punto muerto": 250 palabras de nada interesante = baja de lista.
```

---

---

# Módulo 07 · Content Repurposer

## Propósito
Extraer el máximo valor de un contenido existente redistribuyéndolo
en formatos y canales distintos sin perder la esencia del mensaje.

---

## 07.1 Intake

```
□ Contenido fuente: [tipo — blog post / video / podcast / webinar / thread / informe]
□ URL o descripción del contenido:
□ Mensaje central del contenido en una oración:
□ Audiencia original del contenido:
□ Canales de destino:
  [ ] LinkedIn (post largo / carrusel / artículo)
  [ ] Instagram (reel / carrusel / story)
  [ ] TikTok (video corto)
  [ ] Twitter/X (thread)
  [ ] Email (newsletter / nurture)
  [ ] YouTube (short / video largo)
  [ ] Blog (artículo derivado)
  [ ] Otro: ___
□ Tono de voz de la marca: [referencia]
```

---

## 07.2 Árbol de reutilización

```
CONTENIDO LARGO (blog post / video largo / webinar / informe)
  └─ Extrae 5-7 ideas principales
       ├─ LinkedIn carrusel (1 idea por slide, 5-7 slides)
       ├─ LinkedIn post largo (la idea más polémica o contraintuitiva)
       ├─ 3-5 tweets / posts de X (una stat o quote por post)
       ├─ Email para la lista (el aprendizaje principal + enlace)
       ├─ Instagram carrusel (versión visual del LinkedIn carrusel)
       ├─ 2-3 Reels / TikToks (las 3 ideas más visualizables)
       └─ Thread de Twitter (el argumento completo en formato hilo)

CONTENIDO CORTO (tweet / post / quote / stat)
  └─ Expandir en:
       ├─ Blog post (el argumento completo detrás del post)
       ├─ LinkedIn artículo (reflexión extendida con contexto)
       └─ Email (la historia detrás de la idea)
```

---

## 07.3 Reglas de adaptación por canal

```
LINKEDIN:
  Registro: profesional pero con voz personal
  Estructura: hook fuerte en línea 1 (antes del "ver más")
  Longitud: 800-1,200 palabras para artículos / 150-300 para posts
  No: hablar de la empresa en tercera persona en posts personales

INSTAGRAM CARRUSEL:
  Slide 1: el hook — pregunta o claim que genera curiosidad
  Slides 2-7: desarrollo — un punto por slide
  Slide final: CTA claro
  Máximo 8 slides para retención óptima

TIKTOK / REELS:
  Los primeros 2 segundos deciden todo
  El hook debe ser la información más sorprendente o útil
  No guardar lo mejor para el final

EMAIL:
  El contenido reutilizado debe sentirse como contexto, no como reciclaje
  Agregar perspectiva nueva que no estaba en el contenido original
  El subject line no puede ser el mismo título del contenido fuente
```
