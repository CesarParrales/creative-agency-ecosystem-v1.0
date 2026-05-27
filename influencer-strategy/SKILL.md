---
name: influencer-strategy
version: 1.0.0
description: >
  Estrategia completa de influencer marketing — desde la definición del
  objetivo hasta la medición del ROI. Cubre: estrategia por tipo de campaña,
  identificación y calificación de perfiles, briefing creativo, negociación,
  gestión de relaciones, contratos, y métricas de efectividad real.
  Usar cuando el cliente necesite: definir una estrategia de influencers,
  seleccionar perfiles para una campaña, briefear a un creador, medir el
  impacto real de una activación con influencers, o construir un programa
  de embajadores de largo plazo. Va más allá del brief express que existe
  en creative-production-inventory — esta skill cubre la estrategia completa.
---

# Influencer Strategy — Estrategia Completa de Influencer Marketing

El influencer marketing no es pagar a alguien con seguidores para que diga cosas buenas.
Es encontrar a personas que ya tienen la confianza de la audiencia correcta
y crear condiciones para que la conexión entre esa audiencia y la marca sea genuina.

---

## Arquitectura

```
LÓGICA (references/)
  00-strategy-framework.md   ← Cuándo, por qué, y qué tipo de influencer
  01-profile-qualification.md ← Cómo evaluar y seleccionar perfiles reales
  02-creative-brief.md        ← Brief creativo para el influencer
  03-negotiation-contracts.md ← Negociación, tarifas, y términos legales
  04-relationship-management.md ← Gestión de relaciones de largo plazo
  05-measurement.md           ← Medición real del ROI de influencer

DATOS (data/)
  tier-benchmarks.md          ← Benchmarks de tarifas y performance por tier
  legal-requirements.md       ← Requisitos legales por mercado
```

---

## Protocolo de activación

```
"Necesitamos influencers para la campaña"    → 00 + 01
"Cómo hacemos el brief"                      → 02
"Cuánto les pagamos / qué firmamos"          → 03
"Queremos embajadores de largo plazo"        → 04
"Cómo medimos si funcionó"                   → 05
```

---

## Principio fundamental

```
El influencer no es un canal de distribución — es una persona
con una relación de confianza construida con su audiencia.

Cuando esa relación se monetiza de forma inauténtica:
  → La audiencia lo detecta antes que el anunciante
  → El influencer pierde credibilidad
  → La marca no obtiene el resultado esperado

La mejor activación es aquella donde el influencer elige a la marca
porque encaja genuinamente en su vida y su contenido.
El dinero facilita la decisión — no la debería crear.
```

---

## Módulo 00 · Framework Estratégico

### Cuándo usar influencer marketing

```
ALTA EFECTIVIDAD:
  □ Lanzamiento de producto que necesita credibilidad de terceros
  □ Categorías donde la recomendación de pares domina la decisión de compra
    (belleza, moda, tecnología, fitness, alimentos, viajes)
  □ Audiencias jóvenes (18-35) que confían más en creadores que en medios
  □ Generación de UGC y prueba social a escala
  □ Alcance en nichos específicos difíciles de targeting en pauta masiva

BAJA EFECTIVIDAD:
  □ Productos de alta complejidad técnica o regulatoria
  □ Marcas con restricciones severas de mensaje (farmacéuticos, finanzas reguladas)
  □ Cuando el objetivo es conversión directa sin awareness previo
  □ Presupuestos muy bajos que no permiten perfiles con audiencia real
```

### Los tipos de campaña con influencers

```
CAMPAÑA DE AWARENESS:
  Objetivo: que la audiencia del influencer conozca la marca
  Métrica: alcance, impresiones, brand recall
  Perfil óptimo: macro o mega (alcance > engagement)
  Formato: menciones naturales, unboxing, review

CAMPAÑA DE CONSIDERACIÓN:
  Objetivo: que la audiencia evalúe la marca como opción
  Métrica: engagement, clicks, saves, comentarios de intención
  Perfil óptimo: micro (comunidad comprometida)
  Formato: reviews profundas, tutorials, before/after

CAMPAÑA DE CONVERSIÓN:
  Objetivo: venta o lead directa
  Métrica: clicks a link, código de descuento usado, ventas atribuidas
  Perfil óptimo: micro con audiencia muy alineada + link en bio
  Formato: código personalizado, link trackeado, urgencia temporal

PROGRAMA DE EMBAJADORES:
  Objetivo: relación de largo plazo que construye equity de marca
  Métrica: LTV del influencer, cobertura sostenida, autenticidad
  Perfil óptimo: perfiles auténticamente afines a la marca
  Formato: contrato de exclusividad parcial, contenido recurrente
```

---

## Módulo 01 · Calificación de Perfiles

### Los 7 criterios de calificación real

```
CRITERIO 1 — ALINEACIÓN DE AUDIENCIA (el más importante):
  No es suficiente que el influencer tenga la demografía correcta.
  La audiencia debe tener la psicografía correcta.
  Verificar: ¿los comentarios de sus posts reflejan el perfil del ICP?
  Tools: Instagram Insights (si hay acceso), Modash, Heepsy, HypeAuditor

CRITERIO 2 — ENGAGEMENT REAL (no vanity metrics):
  Engagement rate = (likes + comentarios) / seguidores × 100
  Benchmarks 2025 (ver data/tier-benchmarks.md):
    Nano (<10k):   5-8% (aceptable mínimo: 4%)
    Micro (10-100k): 2-5% (aceptable mínimo: 2%)
    Macro (100k-1M): 1-3% (aceptable mínimo: 1%)
    Mega (1M+):    0.5-1.5%

  RED FLAGS de engagement falso:
    □ Comentarios genéricos: "Great post!" "🔥🔥🔥" sin texto real
    □ Ratio likes/comentarios extremo (miles de likes, 3 comentarios)
    □ Picos de seguidores seguidos de caídas (compra de seguidores)
    □ Audiencia concentrada en países de bajo costo sin relación con el perfil

CRITERIO 3 — AUTENTICIDAD DE CONTENIDO:
  □ ¿Su contenido tiene voz propia o es genérico?
  □ ¿Sus colaboraciones anteriores son coherentes con su contenido orgánico?
  □ ¿Cuántas marcas ha promovido en los últimos 30 días?
    > 5 colaboraciones/mes = posible saturación de patrocinios
  □ ¿Ha promovido marcas de la competencia recientemente?

CRITERIO 4 — HISTORIAL DE MARCA:
  □ Buscar el nombre del influencer + polémicas / controversias
  □ Revisar últimos 3-6 meses de contenido para detectar posibles conflictos
  □ Verificar que no haya asociaciones con causas que contradigan los valores de la marca

CRITERIO 5 — CAPACIDAD DE PRODUCCIÓN:
  □ ¿La calidad de producción es coherente con los estándares de la marca?
  □ ¿Puede producir el formato requerido? (video largo, Reels, carrusel)
  □ ¿Cumple sus timelines? (verificar con marcas anteriores si es posible)

CRITERIO 6 — TARIFAS VS. PRESUPUESTO:
  □ ¿La tarifa es coherente con el tier y la industria?
  □ ¿El CPM implícito es competitivo vs. pauta directa?
  □ ¿Hay margen para negociar entregables adicionales?

CRITERIO 7 — AFINIDAD GENUINA CON LA MARCA:
  □ ¿Ha mencionado la marca o categoría orgánicamente antes?
  □ ¿Usa el tipo de producto que va a promover?
  □ ¿Sus valores declarados son coherentes con los de la marca?
  El influencer que ya es fan es el mejor embajador posible.
```

---

## Módulo 02 · Brief Creativo para Influencer

```
El brief del influencer no es el brief del equipo creativo.
Es más corto, más directo, y deja más espacio a la voz del creador.

ESTRUCTURA DEL BRIEF:

CONTEXTO DE LA CAMPAÑA (1 párrafo):
  Qué es la marca, qué se lanza o comunica, y por qué es relevante
  para la audiencia del influencer. En el lenguaje del influencer,
  no en el lenguaje corporativo del cliente.

EL MENSAJE CLAVE (1 oración):
  Lo que la audiencia debe recordar o sentir después de ver el contenido.
  No es un slogan — es una idea. El influencer la expresa con su propia voz.

ENTREGABLES EXACTOS:
  □ Número de posts / stories / reels
  □ Formato específico (video 30s, carrusel 5 slides, story con link)
  □ Fecha de publicación (o ventana de publicación)
  □ Plataformas

ELEMENTOS OBLIGATORIOS:
  □ Mención de marca (tag, @ o mención verbal)
  □ Hashtag oficial
  □ Link o código de descuento (si aplica)
  □ Declaración de publicidad (#Ad #Publicidad) — OBLIGATORIO legalmente

ELEMENTOS PROHIBIDOS:
  □ [Lista específica y breve — no más de 5 items]
  □ Mencionar a la competencia
  □ Claims no verificados del producto

LIBERTAD CREATIVA:
  "El concepto, el tono, el formato narrativo, y el estilo son tuyos.
   Lo que necesitamos es que [el mensaje clave] llegue de forma auténtica
   a tu audiencia. Confiamos en tu criterio para lograrlo."

PROCESO DE APROBACIÓN:
  □ Enviar el contenido para revisión [N] días antes de publicar
  □ Feedback en [N] horas hábiles
  □ Máximo [N] rondas de revisión
  □ Aprobación final por escrito antes de publicar

CONTACTO:
  [Nombre y canal de comunicación del responsable de la campaña]
```

---

## Módulo 03 · Negociación y Contratos

### Estructura de tarifas por tier (referencias LATAM 2025)

```
Ver data/tier-benchmarks.md para el detalle completo.

NANO (< 10k seguidores):
  Canje / producto: frecuente, efectivo para categorías de ticket bajo
  Fee: $50-$300 USD por post según plataforma

MICRO (10k - 100k):
  Fee Instagram post: $150-$800 USD
  Fee Reel: $300-$1,500 USD
  Fee Story (3 slides): $100-$500 USD
  Fee TikTok: $200-$1,000 USD

MACRO (100k - 1M):
  Fee post: $800-$5,000 USD
  Fee Reel/TikTok: $1,500-$8,000 USD

MEGA (1M+):
  Fee: $5,000-$50,000+ USD por entregable
  Generalmente representados por agencia — negociar con el manager

FACTORES QUE AJUSTAN LA TARIFA:
  □ Exclusividad de categoría: +30-50%
  □ Derechos de uso del contenido para pauta: +30-100%
  □ Larga duración o múltiples entregables: descuento por volumen
  □ Primera colaboración: posibilidad de negociar a la baja
```

### Términos contractuales mínimos

```
Todo acuerdo con un influencer debe incluir por escrito:

□ Entregables exactos (número, formato, plataforma)
□ Fechas de entrega y publicación
□ Tarifa total y condiciones de pago (% al firmar / % al publicar)
□ Número de rondas de revisión incluidas
□ Declaración de publicidad obligatoria (#Ad)
□ Exclusividad: ¿puede trabajar con la competencia durante el período?
□ Derechos de uso: ¿puede la marca usar el contenido para pauta?
  (Si sí: en qué plataformas, por cuánto tiempo, a qué costo adicional)
□ Qué pasa si el influencer incumple (retraso, contenido no aprobado)
□ Qué pasa si la marca cancela la campaña
□ Propiedad del contenido: generalmente el influencer retiene el derecho,
  la marca tiene licencia de uso según lo acordado
□ Confidencialidad si aplica
```

---

## Módulo 04 · Gestión de Relaciones de Largo Plazo

```
LA DIFERENCIA ENTRE TRANSACCIÓN Y RELACIÓN:

TRANSACCIÓN (campaña puntual):
  → El influencer recibe el brief, produce, publica, cobra.
  → Resultado: contenido que se ve patrocinado porque lo es.

RELACIÓN (embajador de marca):
  → El influencer conoce la marca de verdad y la usa.
  → La audiencia lo sabe — y eso hace que la recomendación sea real.
  → Resultado: el influencer defiende la marca en comentarios,
    la menciona orgánicamente, genera confianza duradera.

CÓMO CONSTRUIR LA RELACIÓN:
  □ Enviar el producto antes de la campaña — para uso real, no para el post
  □ Invitar a eventos de marca (lanzamientos, behind the scenes)
  □ Compartir información exclusiva del negocio antes que el público general
  □ Dar feedback genuino sobre su contenido (no solo el de la marca)
  □ Reconocer su trabajo más allá de la transacción económica
  □ Mantener contacto entre campañas — no solo cuando se necesita algo

SEÑALES DE UNA RELACIÓN SANA:
  □ El influencer menciona la marca orgánicamente sin contrato
  □ Defiende la marca en comentarios negativos de forma espontánea
  □ Propone ideas de contenido proactivamente
  □ Recomienda la marca a su red de creadores
```

---

## Módulo 05 · Medición Real del ROI

```
EL PROBLEMA CON EL ROI DE INFLUENCER:
  La mayoría de los reportes de influencer marketing muestran:
  → Impresiones (la plataforma las infla)
  → Likes y comentarios (vanity metrics)
  → "Alcance potencial" (multiplicar seguidores por número de posts)

  Ninguno de estos números mide si la campaña funcionó para el negocio.

LAS MÉTRICAS QUE REALMENTE IMPORTAN:

PARA AWARENESS:
  □ Alcance real (no potencial) verificado en las estadísticas del post
  □ Variación en búsquedas orgánicas de marca (Google Trends)
  □ Nuevos seguidores de la marca provenientes del periodo de campaña
  □ Brand lift (si hay presupuesto para encuesta pre/post)

PARA CONSIDERACIÓN:
  □ Clicks al link trackeado (UTM específico por influencer)
  □ Saves y shares del contenido (señal de intención real)
  □ Tráfico web desde el período de campaña (GA4)
  □ Calidad de comentarios: ¿hay preguntas de compra?

PARA CONVERSIÓN:
  □ Código de descuento usado (atribuible directamente)
  □ Link trackeado con UTM (conversiones en GA4)
  □ Ventas durante el período vs. período equivalente anterior
  □ CPV (costo por venta real): fee del influencer / ventas atribuidas

PARA EMBAJADORES:
  □ Menciones orgánicas generadas fuera del contrato
  □ UGC de terceros inspirado en el contenido del embajador
  □ NPS de clientes que llegaron por el influencer vs. otros canales

PLANTILLA DE REPORTE:
  Para cada influencer activado:
  □ Plataforma / Tier / Seguidores
  □ Entregables publicados
  □ Alcance real obtenido
  □ Engagement (tasa y calidad)
  □ Clicks trackeados
  □ Conversiones / códigos usados
  □ Fee pagado
  □ CPM implícito (fee / alcance × 1000)
  □ CPA real (si hay conversiones)
  □ Evaluación: ¿repetir? ¿en qué términos?
```
