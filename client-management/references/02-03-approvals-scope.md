# Módulo 02 · Gestión de Aprobaciones y Revisiones

## Propósito
Estructurar el proceso de revisión y aprobación para que sea predecible,
respetado, y documentado. El proceso de revisión mal gestionado es la fuente
número uno de proyectos que se retrasan y relaciones que se deterioran.

---

## 02.1 El sistema de rondas de revisión

```
ESTABLECER ANTES DE EMPEZAR — no durante la primera revisión:

Número de rondas incluidas: [N] (estándar: 2)
Tiempo de respuesta del cliente por ronda: [N] días hábiles
Alcance de cada ronda:
  Ronda 1: dirección y estrategia (¿vamos por el camino correcto?)
  Ronda 2: ajustes de detalle (¿está correcto el detalle?)
  Ronda 3+: cambio de scope — requiere nuevo presupuesto y timeline

LO QUE NUNCA SE NEGOCIA SIN DOCUMENTAR:
  Si el cliente pide una "pequeña revisión adicional" en ronda 3:
  1. Agradecer el feedback
  2. Evaluar si entra en el scope original
  3. Si entra: hacerla y documentarla como excepción
  4. Si no entra: emitir una solicitud de cambio (ver 03-scope-change.md)
  Nunca absorber trabajo extra silenciosamente — erosiona el margen
  y enseña al cliente que el scope es infinitamente flexible.
```

---

## 02.2 El flujo de aprobación por entregable

```
PASO 1 — Envío formal:
  Email con el entregable, contexto del trabajo, y deadline de respuesta.
  Nunca enviar un entregable en un mensaje de WhatsApp sin contexto.
  El entregable merece el mismo cuidado en la presentación que en la producción.

PASO 2 — Acuse de recibo:
  Confirmar que el cliente recibió y que el deadline de respuesta es viable.
  Si no hay acuse en 24h: hacer seguimiento.

PASO 3 — Revisión del cliente:
  El cliente tiene [N] días hábiles para responder con feedback consolidado.
  "Feedback consolidado" = una sola versión del feedback, no mensajes
  de múltiples personas en distintos momentos.

PASO 4 — Documentar el feedback:
  Si llega por WhatsApp o verbal en reunión: convertirlo a email
  y enviarlo al cliente con: "Para confirmar, los cambios solicitados son: [lista]"
  El cliente confirma. Ese email es el registro oficial.

PASO 5 — Cierre de ronda:
  Al entregar la versión revisada: confirmar qué cambios se implementaron
  y cuáles no (con razón), y declarar en qué ronda de revisión se está.

PASO 6 — Aprobación final:
  Una aprobación explícita, por escrito, antes de pasar a producción.
  "Genial!" o "Me gusta!" no son aprobaciones.
  "Aprobado para producción" sí lo es.
```

---

## 02.3 Señales de alerta en el proceso de aprobación

```
🚨 El cliente da feedback contradictorio entre rondas
   → Preguntar: "En la ronda anterior acordamos X. Ahora propones Y.
     ¿Cambiamos la dirección o ajustamos Y para que sea coherente con X?"

🚨 Múltiples personas del cliente dan feedback simultáneamente
   → Solicitar un feedback consolidado de una sola persona.
   → "Para que el proceso sea más ágil, necesitamos que el feedback
     llegue en una sola versión consolidada. ¿Quién será el punto
     de contacto para esta revisión?"

🚨 El feedback llega fuera del deadline acordado
   → Notificar el impacto en el timeline antes de absorberlo.
   → "Recibimos tu feedback el [fecha], [N] días después del deadline
     acordado. El nuevo timeline de entrega es [fecha]."

🚨 El cliente aprueba verbalmente pero no por escrito
   → No avanzar a producción sin confirmación escrita.
   → "Perfecto, para poder arrancar con la producción necesito
     tu confirmación por email o WhatsApp."
```

---

---

# Módulo 03 · Manejo de Scope Creep y Cambios

## Propósito
Proteger el proyecto, la rentabilidad, y la relación con el cliente cuando
aparecen solicitudes que van más allá de lo acordado originalmente.
El scope creep bien manejado puede ser una oportunidad. Mal manejado, destruye
proyectos y resentimientos.

---

## 03.1 Qué es y qué no es scope creep

```
SÍ ES SCOPE CREEP:
  □ "¿Podrían hacer también la versión para TikTok?"
    (nuevo canal no incluido en el brief)
  □ "Necesitamos agregar 3 slides más al deck"
    (más entregables sobre los acordados)
  □ "¿Pueden rehacer esta sección con un enfoque diferente?"
    (cambio de dirección en ronda 3+)
  □ "¿Pueden adaptar esto para el mercado de Colombia también?"
    (nuevo mercado no contemplado)

NO ES SCOPE CREEP:
  □ Correcciones que respondan a feedback dentro de las rondas acordadas
  □ Ajustes menores de copy, color, o formato dentro de la misma pieza
  □ Errores cometidos por la agencia — esos siempre se corrigen sin costo
```

---

## 03.2 El proceso de solicitud de cambio

```
Cuando llega una solicitud fuera del scope:

PASO 1 — No decir ni sí ni no inmediatamente:
  "Entendido. Déjame revisar el impacto en el timeline y presupuesto
   y te confirmo en [N] horas."

PASO 2 — Evaluar internamente:
  □ ¿Cuántas horas adicionales requiere?
  □ ¿Impacta el timeline de entrega?
  □ ¿Afecta otras entregas en curso?
  □ ¿Cuánto cuesta producirlo?

PASO 3 — Emitir la solicitud de cambio (Change Order):
  Documento formal con: descripción del cambio, costo adicional,
  impacto en timeline, y firma de aprobación del cliente.

PASO 4 — Esperar aprobación antes de ejecutar:
  Nunca ejecutar un cambio de scope sin aprobación escrita del change order.

EXCEPCIÓN — Cambios de bajo costo o alta urgencia:
  Si el cambio es trivial ($0 impacto) o si la urgencia no permite el proceso:
  documentarlo en un email y obtener confirmación antes de avanzar.
```

---

## 03.3 Plantilla de solicitud de cambio (Change Order)

```markdown
## SOLICITUD DE CAMBIO — [Cliente] · [Proyecto]
**Número**: CO-[N]
**Fecha**: [YYYY-MM-DD]
**Solicitado por**: [nombre del cliente]
**Recibido por**: [nombre de la agencia]

### Descripción del cambio solicitado
[Descripción clara y específica de lo que el cliente pide,
en sus propias palabras si es posible]

### Análisis de impacto
**Horas adicionales**: [N] horas
**Costo adicional**: $[X] + impuestos
**Impacto en timeline**: [fecha de entrega original] → [nueva fecha]
**Otras entregas afectadas**: [si aplica]

### Condiciones de ejecución
Este cambio se ejecutará una vez recibida la aprobación escrita del cliente
y el pago del costo adicional según las condiciones acordadas.

### Aprobación
**Aprobado por el cliente**: _______________ Fecha: _______________
**Aceptado por la agencia**: _______________ Fecha: _______________
```
