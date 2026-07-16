# Módulo 03 · Estimación de Horas y Costos de Producción

## Propósito
Calcular cuánto cuesta producir cada pieza antes de comprometer el precio al cliente.
Las agencias que no estiman bien trabajan gratis — sin saberlo.

---

## 03.1 Metodología de estimación

```
PASO 1 — Descomponer el trabajo en tareas específicas
  No estimar "diseñar el KV" — estimar:
  → Brief interno y moodboard (2h)
  → Bocetos conceptuales (4h)
  → Primera propuesta desarrollada (8h)
  → Ajustes post-revisión interna (2h)
  → Ajustes post-feedback cliente (3h)
  Total KV: ~19h

PASO 2 — Aplicar el valor por hora de cada perfil
  Ver data/hour-estimations.md para referencias por disciplina.

PASO 3 — Agregar el tiempo de gestión de proyecto
  10-15% del total de horas de producción.
  Este tiempo siempre existe y raramente se cotiza — es la causa
  más frecuente de proyectos no rentables.

PASO 4 — Agregar buffer según la complejidad
  Proyecto conocido / cliente habitual: +10%
  Proyecto nuevo / cliente nuevo: +20%
  Proyecto con tecnología o categoría desconocida: +30%

PASO 5 — Calcular el costo de producción externo
  Fotografía, video, locaciones, actores, música licenciada,
  imprenta, medios pagados (si se incluyen en la propuesta).
  Estas siempre van a precio de costo + margen de gestión (10-20%).
```

---

## 03.2 La trampa de la estimación optimista

```
Los creativos estiman el tiempo ideal para hacer el trabajo.
Los project managers deben estimar el tiempo real incluyendo:
  → El tiempo de espera del cliente entre rondas
  → Las reuniones y calls para alinear expectativas
  → El tiempo de correo y comunicación formal
  → Los imprevistos técnicos (el archivo que no abre, el servidor caído)
  → Las revisiones adicionales que "no son scope creep pero..."

Una estimación que no incluye estos tiempos es ficción bien intencionada.
```

---

---

# Módulo 04 · Gestión de Proveedores y Freelancers

## Propósito
Integrar trabajo externo (fotógrafos, productoras, desarrolladores freelance,
ilustradores, músicos) al proyecto de forma que no cree dependencias ni riesgos.

---

## 04.1 El brief al proveedor externo

Un proveedor externo necesita exactamente la misma claridad que el equipo interno.
La diferencia: no tiene el contexto del proyecto ni de la relación con el cliente.

```
EL BRIEF AL PROVEEDOR INCLUYE:
  □ Contexto del proyecto (cliente, campaña, objetivo)
  □ El trabajo específico que se le pide
  □ Los entregables exactos (formato, dimensiones, cantidad)
  □ El timeline (fecha de entrega al proveedor y margen para revisiones)
  □ El presupuesto aprobado
  □ A quién reporta y quién aprueba su trabajo
  □ Los assets que necesita de la agencia
  □ Las restricciones de marca y legales
  □ Condiciones de pago

LO QUE NUNCA SE HACE:
  □ Dar acceso directo del proveedor al cliente
     (la agencia es el punto de contacto único)
  □ Compartir el presupuesto total del cliente con el proveedor
  □ Comprometer al proveedor antes de tener el presupuesto aprobado
```

---

## 04.2 Checklist de cierre con proveedor

```
Al terminar el trabajo de un proveedor externo:
  □ Confirmar que todos los entregables fueron recibidos
  □ Confirmar que los archivos fuente / editables fueron entregados
  □ Confirmar que los derechos de uso están documentados
    (música, fotografía, ilustración — especialmente)
  □ Confirmar la factura y los términos de pago
  □ Documentar la experiencia para referencias futuras
    (calidad del trabajo, cumplimiento de tiempos, comunicación)
```

---

---

# Módulo 05 · Retrospectiva de Proyecto

## Propósito
Aprender de cada proyecto antes de que el equipo olvide lo que ocurrió.
Una agencia que no hace retrospectivas comete los mismos errores en ciclos.

---

## 05.1 El formato de retrospectiva

Realizar dentro de los 5 días hábiles después de cerrar el proyecto.
Participan todos los que trabajaron en él.

```markdown
## RETROSPECTIVA — [Cliente] · [Proyecto]
**Fecha**: [YYYY-MM-DD]
**Participantes**: [lista]
**Facilitador**: [nombre]

### Lo que funcionó bien
*(Lo que definitivamente debemos repetir)*
- [hallazgo 1]
- [hallazgo 2]

### Lo que no funcionó
*(Lo que nos generó fricción, retrasos, o costos extra)*
- [problema 1]: causa raíz → [qué lo provocó]
- [problema 2]: causa raíz → [qué lo provocó]

### Lo que haríamos diferente
*(Acciones específicas para el próximo proyecto similar)*
- [acción 1] — responsable: [nombre]
- [acción 2] — responsable: [nombre]

### Rentabilidad del proyecto
Horas estimadas: [N]h · Horas reales: [N]h · Variación: [+/-N]h ([%])
¿Fue rentable? [sí/no/marginal] — [razón en una oración]

### Para el próximo cliente similar
[Una o dos oraciones de lo más importante que aprendimos]
```

---

---

# Datos: Timelines Estándar y Estimaciones de Horas

```yaml
---
data_file: production-timelines-hours
last_updated: 2026-07-16
validity_period: 12 months
next_update_expected: 2027-07-16
notes: "Estas estimaciones son referencias para proyectos estándar.
        Ajustar según la complejidad del cliente y la madurez del equipo.
        Revisión julio 2026: los timelines se conservan; considerar que la
        adopción de IA generativa en producción puede comprimir las fases
        de desarrollo de piezas — calibrar contra los últimos proyectos reales."
---
```

## Timelines estándar por tipo de proyecto

```
CAMPAÑA DE BRANDING / POSICIONAMIENTO
  Duración típica: 6-10 semanas
  Hitos:
    Semana 1-2:  Research e insight (market-intelligence + advertising-insight)
    Semana 3:    Plataforma de marca (brand-strategy)
    Semana 4:    Concepto creativo (neurocreativity)
    Semana 5-6:  Desarrollo del KV y sistema visual
    Semana 7-8:  Aprobaciones y ajustes
    Semana 9-10: Producción de piezas y entrega

CAMPAÑA DIGITAL (sin branding previo)
  Duración típica: 4-6 semanas
  Hitos:
    Semana 1:    Brief + concepto creativo
    Semana 2:    KV + copy + plan de medios
    Semana 3-4:  Producción de piezas digitales
    Semana 5:    Aprobaciones
    Semana 6:    Implementación y lanzamiento

LANDING PAGE / MICROSITIO
  Duración típica: 3-4 semanas
  Hitos:
    Semana 1:    Brief + wireframes + copy
    Semana 2:    Diseño visual
    Semana 3:    Desarrollo
    Semana 4:    QA + lanzamiento

REPORTE DE RESULTADOS (performance-analytics)
  Duración típica: 3-5 días hábiles
  Requiere datos del cliente con 48h de anticipación
```

## Estimaciones de horas por disciplina y pieza

```
DISEÑO GRÁFICO:
  KV principal (1 concepto + 2 formatos):    16-24h
  Adaptaciones del KV (por formato):          2-4h cada una
  Email template:                             4-8h
  Banner display (set IAB completo):          8-12h
  Deck de presentación (15-20 slides):       12-20h

MOTION DESIGN:
  Animación del KV (loop 3-6s):              8-16h
  Reel de Instagram (15-30s):               12-20h
  Story animada:                              6-10h
  DOOH (loop 10-15s):                        8-12h

AUDIOVISUAL:
  Hero film (producción + post, 30-60s):    40-80h (depende del equipo)
  Behind the scenes (1 día de rodaje):      16-24h
  Testimonial (entrevista + edición):       12-20h

WEB / DESARROLLO:
  Landing page (diseño + desarrollo):       24-40h
  Micrositio (hasta 5 secciones):          40-80h
  Email HTML desde template:                 8-12h

ESTRATEGIA Y CUENTAS:
  Brief de campaña completo:                  8-12h
  Plan de medios:                             6-10h
  Informe de resultados:                      4-8h
  Gestión de proyecto (por semana activa):    4-6h

NOTA: Estas estimaciones incluyen una ronda de revisión interna
      y una ronda de feedback del cliente. Cada ronda adicional
      suma 20-30% del tiempo original de producción.
```
