# Módulo 00 · Planificación del Proyecto

## Propósito
Construir un timeline realista antes de comprometerse con el cliente.
Un timeline que no considera la carga real del equipo es una mentira
con fecha de vencimiento.

---

## 00.1 El proceso de planificación

```
PASO 1 — Leer el brief oficial (de client-management):
  □ ¿Cuáles son los entregables exactos?
  □ ¿Cuál es la fecha de entrega final del cliente?
  □ ¿Hay fechas inamovibles intermedias?

PASO 2 — Mapear los entregables internos:
  Cada entregable del cliente requiere múltiples pasos internos.
  "Entregar el KV al cliente el viernes" significa:
  → Brief interno al diseñador (lunes)
  → Primer borrador (miércoles)
  → Revisión interna (jueves mañana)
  → Ajustes (jueves tarde)
  → Entrega al cliente (viernes)
  El cliente ve solo el último paso. El equipo vive todos.

PASO 3 — Asignar tiempo real por tarea:
  Ver data/hour-estimations.md para referencias por disciplina.
  Agregar 20% de buffer en proyectos nuevos o complejos.
  Nunca planificar al 100% de la capacidad del equipo.

PASO 4 — Verificar disponibilidad del equipo:
  ¿Hay otros proyectos activos que compiten por la misma persona?
  ¿Hay vacaciones, feriados, o ausencias en el período?

PASO 5 — Construir el timeline hacia atrás:
  Empezar por la fecha de entrega final al cliente.
  Restar el tiempo de cada etapa.
  Si el inicio queda antes de hoy: el timeline no es viable.
  → Negociar la fecha con el cliente ANTES de comprometerse.
```

---

## 00.2 Estructura del timeline de proyecto

```markdown
## TIMELINE — [Cliente] · [Proyecto]
**Fecha de inicio**: [YYYY-MM-DD]
**Fecha de entrega final**: [YYYY-MM-DD]
**Responsable de proyecto**: [nombre]

### Hitos principales

| Hito | Fecha | Responsable | Dependencias |
|------|-------|-------------|-------------|
| Kick-off con cliente | [fecha] | Account | — |
| Brief interno al equipo | [fecha] | Account | Kick-off |
| Entrega borrador al cliente | [fecha] | Creativo | Brief interno |
| Feedback del cliente | [fecha] | Cliente | Entrega borrador |
| Revisiones internas | [fecha] | Creativo | Feedback cliente |
| Entrega final | [fecha] | Account | Revisiones |
| Aprobación final | [fecha] | Cliente | Entrega final |

### Semana a semana

**Semana 1 (del X al Y)**:
  Lunes:    [tarea] — [responsable]
  Martes:   [tarea] — [responsable]
  Miércoles: [tarea] — [responsable]
  Jueves:   [tarea] — [responsable]
  Viernes:  [entrega/hito]

**Semana 2 (del X al Y)**:
  [...]

### Supuestos del timeline
[Qué tiene que ocurrir para que este timeline se cumpla]
  - El cliente entrega assets de marca antes del [fecha]
  - El cliente responde feedback en máximo [N] días hábiles
  - No hay cambios de brief después del [fecha]
```

---

---

# Módulo 01 · Asignación de Tareas por Disciplina

## Propósito
Traducir el inventario de producción (de creative-production-inventory)
en tareas asignadas a personas específicas con fechas y criterios claros.

---

## 01.1 El brief interno — qué necesita cada disciplina

Cada disciplina necesita un brief diferente del mismo proyecto.
El brief del cliente no es suficiente para que el equipo trabaje.

```
EL DISEÑADOR NECESITA:
  □ El concepto creativo y la emoción central
  □ Referencia visual o moodboard
  □ Dimensiones y formatos exactos de cada pieza
  □ Paleta de colores, tipografías, assets de marca
  □ Lo que NO puede aparecer
  □ Fecha de entrega del primer borrador (interna, no la del cliente)

EL REDACTOR / COPY NECESITA:
  □ El insight y la tensión humana del concepto
  □ El tono de voz de la marca (adjetivos + anti-adjetivos)
  □ Los mensajes que NO se pueden usar
  □ El CTA exacto si está definido
  □ El límite de caracteres por pieza
  □ Fecha de entrega del primer draft

EL MOTION DESIGNER NECESITA:
  □ Los assets estáticos ya aprobados (motion depende del diseño)
  □ El mood del movimiento (spring / suave / snappy / otro)
  □ La duración exacta y el ratio
  □ Si lleva audio o no, y qué tipo
  □ El software en que lo entregarán (AE / Premiere / Rive)

EL DESARROLLADOR WEB NECESITA:
  □ El diseño aprobado en Figma con specs
  □ El stack tecnológico acordado
  □ Las integraciones requeridas (analytics, pixel, formularios)
  □ Los criterios de performance (velocidad, accesibilidad)
  □ El ambiente de staging para review
```

---

## 01.2 La tarjeta de tarea — formato mínimo

Para cada tarea asignada al equipo:

```markdown
## TAREA: [Nombre descriptivo]

**Proyecto**: [Cliente] · [Proyecto]
**Asignada a**: [nombre]
**Fecha de entrega interna**: [YYYY-MM-DD hh:mm]
**Prioridad**: Alta / Media / Baja

### Qué hay que hacer
[Descripción específica. No "hacer el diseño del KV".
Sí "diseñar 3 propuestas de KV en formato 16:9 y 9:16
para la campaña Continental, basadas en el concepto 'La última decisión'.
Ver brief adjunto."]

### Criterios de done (cómo sé que está listo)
- [criterio 1 — específico y verificable]
- [criterio 2]

### Assets y referencias disponibles
- [link al brief del cliente]
- [link a los assets de marca]
- [link al concepto creativo]

### Notas adicionales
[Lo que el responsable necesita saber y no está en el brief]
```

---

---

# Módulo 02 · Seguimiento de Entregables Internos

## Propósito
Tener visibilidad del estado real del proyecto en todo momento.
No esperar a la reunión de equipo del lunes para saber si algo está retrasado.

---

## 02.1 Los estados de un entregable

```
⬜ PENDIENTE      No iniciado — en el backlog
🟡 EN CURSO       Asignado y en trabajo
🔵 EN REVISIÓN    Entregado internamente, esperando review
🟠 CON CAMBIOS    Revisión completada, esperando ajustes
✅ APROBADO INT.  Aprobado internamente, listo para enviar al cliente
📤 ENVIADO        Enviado al cliente, esperando respuesta
✅ APROBADO       Aprobación del cliente recibida
🚀 ENTREGADO      Publicado / en producción
❌ BLOQUEADO      Hay un impedimento — declarar cuál
```

---

## 02.2 El tablero de proyecto mínimo viable

Para proyectos con más de 3 entregables simultáneos:

```markdown
## TABLERO DE PROYECTO — [Cliente] · [Proyecto]
Actualizado: [YYYY-MM-DD]

| Entregable | Responsable | Estado | Fecha entrega interna | Fecha entrega cliente | Notas |
|------------|-------------|--------|----------------------|----------------------|-------|
| KV principal | [nombre] | 🟡 EN CURSO | [fecha] | [fecha] | — |
| Copy headlines | [nombre] | ⬜ PENDIENTE | [fecha] | [fecha] | Espera brief |
| Hero film script | [nombre] | 🔵 EN REVISIÓN | — | [fecha] | Rev. interna hoy |

### Bloqueados o en riesgo
[Si hay algo rojo o que puede retrasarse: nombrarlo con su solución]

### Próximos vencimientos (7 días)
[Lista de lo que vence esta semana — para que el equipo tenga foco]
```

---

## 02.3 La reunión de equipo de proyecto

```
FRECUENCIA: Dos veces por semana en proyectos activos.
            Una vez por semana en proyectos con ritmo estable.
            Nunca ad hoc "cuando haya novedades" — sin ritmo no hay disciplina.

DURACIÓN: 15 minutos máximo. Si toma más: el problema no es de reunión.

FORMATO:
  1. Status por entregable (2 min) — actualizar el tablero
  2. Bloqueados (5 min) — qué impide avanzar y cómo se resuelve
  3. Próximos vencimientos (3 min) — quién debe hacer qué esta semana
  4. Riesgos (5 min) — qué podría salir mal y cómo prevenirlo

LO QUE NO ES UNA REUNIÓN DE PROYECTO:
  No es para mostrar trabajo — eso va en la presentación al cliente.
  No es para resolver problemas creativos — eso va en el brief o el workshop.
  No es para discutir el scope — eso va en una reunión con el cliente.
```
