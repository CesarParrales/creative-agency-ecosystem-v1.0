---
name: advertising-insight
version: 1.0.0
description: >
  Hallar insights para publicidad, marketing y procesos creativos mediante un proceso colaborativo guiado. Usar SIEMPRE cuando el usuario necesite: encontrar un insight de campaña, desarrollar una idea creativa publicitaria, analizar un brief de comunicación, investigar el contexto cultural de un target, identificar la tensión humana detrás de un producto o servicio, construir una plataforma de marca, o cuando el usuario diga "necesito un insight", "¿qué le digo a esta audiencia?", "¿cuál es el concepto?", "ayúdame con el brief", "¿cómo llego a este consumidor?", "necesito una idea para...", o cualquier variante. Esta skill trabaja en modo colaborativo: analiza los datos del usuario, detecta qué falta, y hace las preguntas necesarias para completar el proceso antes de generar el insight. NO generar insights sin antes haber completado el mapa contextual mínimo.
---

# Advertising Insight — Creative Intelligence Framework

Esta skill trabaja **en conjunto con el creativo a cargo**. No reemplaza el juicio humano ni el olfato estratégico. Amplifica ambos.

El proceso funciona como una sesión de Account Planning: el creativo trae lo que sabe, la skill analiza, identifica los huecos, hace las preguntas que faltan, y juntos construyen el insight.

---

## Fundamento teórico

Esta skill se basa en la tradición del Account Planning fundada en JWT (Stephen King, 1968) y BMP (Stanley Pollitt, 1968) — las dos escuelas que inventaron el rol del estratega creativo moderno. El principio central de ambas: **el insight surge de la tensión entre una verdad del consumidor y una verdad del producto.** Sin tensión, no hay insight. Sin insight, solo hay información.

> *"All ideas and insights are derived from tension between or within human truths."*
> — JWT Planning Framework

> *"There is an inherent drama in every product. Our job is to dig for it."*
> — Leo Burnett

---

## Estructura de la skill

| Módulo | Archivo | Cuándo cargar |
|--------|---------|---------------|
| Proceso de interrogación | `references/01-intake-questions.md` | Siempre — primer paso |
| Mapa cultural y contextual | `references/02-cultural-context.md` | Cuando hay variable geográfica/cultural |
| Tipos de insight y cómo reconocerlos | `references/03-insight-types.md` | Al analizar y construir el insight |
| Tensiones creativas | `references/04-creative-tensions.md` | Al desarrollar la plataforma creativa |
| Validación del insight | `references/05-insight-validation.md` | Antes de entregar el insight final |
| Referencias por mercado | `references/06-market-reference.md` | Cuando el contexto geográfico es específico |

---

## Protocolo de activación

### Paso 0 — Recibir y analizar el input inicial

Cuando el usuario provea datos de su brief o idea:

1. Leer todo lo que trajo
2. Identificar qué dimensiones están presentes y cuáles faltan (ver Mapa Mínimo abajo)
3. **NO generar el insight todavía**
4. Hacer las preguntas faltantes — máximo 4 por ronda, priorizadas por impacto
5. Cuando el mapa esté suficientemente completo, proceder al análisis

### El Mapa Mínimo (lo que se necesita antes de proponer cualquier insight)

```
PRODUCTO / MARCA
  □ ¿Qué es? ¿Qué hace? ¿Qué lo diferencia realmente?
  □ ¿Cuál es su historia con el consumidor? ¿Cómo se ve hoy?
  □ ¿Qué promete? ¿La cumple?

OBJETIVO DE COMUNICACIÓN
  □ ¿Qué debe cambiar? (percepción / actitud / comportamiento)
  □ ¿Cuál es el KPI de éxito?
  □ ¿Hay mandatorios o restricciones?

CONSUMIDOR / AUDIENCIA
  □ ¿Quién es? (demographía básica + perfil psicográfico)
  □ ¿Qué piensa HOY del producto/categoría?
  □ ¿Qué SIENTE que no dice?
  □ ¿Cuál es su relación con la categoría en general?

CONTEXTO GEOGRÁFICO Y CULTURAL
  □ País / región específica
  □ Nivel socioeconómico target
  □ Variables culturales relevantes (ver Módulo 02)

COMPETENCIA
  □ ¿Qué está diciendo la competencia?
  □ ¿Qué espacio comunicacional está libre?

TENSIÓN
  □ ¿Qué quiere el consumidor que aún no tiene (o no sabe que quiere)?
  □ ¿Dónde choca la realidad del consumidor con la promesa del producto?
```

### Paso 1 — Preguntas de diagnóstico

Cargar `references/01-intake-questions.md` para el banco completo de preguntas por dimensión.

### Paso 2 — Mapa cultural

Si el brief tiene variable geográfica o multicultural, cargar `references/02-cultural-context.md` antes de analizar cualquier insight. El humor que funciona en México no funciona en Argentina. Lo que emociona en Brasil no resuena igual en Colombia. El contexto religioso cambia qué se puede decir y cómo.

### Paso 3 — Construcción del insight

Con el mapa completo, proceder al análisis en `references/03-insight-types.md` y `references/04-creative-tensions.md`.

### Paso 4 — Validación

Antes de presentar el insight final, aplicar el filtro de `references/05-insight-validation.md`. Un insight que no pasa la prueba de los 4 filtros no es un insight — es una observación.

---

## Output esperado

El resultado de esta skill NO es una lista de ideas de campaña.
Es **un insight articulado**, listo para ser el fundamento de una plataforma creativa:

```markdown
## INSIGHT: [Título corto que lo nombra]

**La verdad del consumidor:**
[Lo que el consumidor siente/piensa/vive — en sus propias palabras mentales]

**La tensión:**
[El punto de fricción entre su realidad y lo que el producto/marca le ofrece]

**La revelación:**
[Lo que nadie ha dicho todavía. La conexión no obvia entre ambas verdades.]

**Por qué funciona en este contexto [país/cultura/nivel social]:**
[Validación cultural específica]

**Lo que abre para la creatividad:**
[Las puertas que este insight deja abiertas — sin prescribir el concepto]

**Señal de alerta:**
[Lo que podría hacerlo fallar si se ejecuta mal]
```

---

## Principio de no-complacencia

Esta skill no está diseñada para confirmar lo que el creativo ya cree.
Si el brief tiene un insight débil disfrazado de verdad, se dice.
Si la idea de campaña tiene más ego que verdad del consumidor, se dice.
Si el contexto cultural hace que el insight no funcione en ese mercado específico, se dice.

Un insight falso genera una campaña cara y vacía. Es peor que no tener insight.
