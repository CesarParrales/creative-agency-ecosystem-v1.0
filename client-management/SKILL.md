---
name: client-management
version: 1.0.0
description: >
  Gestión de la relación con el cliente desde el onboarding hasta el cierre
  del proyecto. Cubre: onboarding de cliente nuevo, documentación del brief
  oficial, gestión de aprobaciones, control de versiones de documentos
  estratégicos, comunicación formal con el cliente, y manejo de cambios de
  scope. Usar cuando se necesite: iniciar un nuevo cliente, documentar un
  brief, redactar comunicaciones formales, gestionar una aprobación,
  o manejar una solicitud de cambio. Esta skill opera del lado del cliente —
  la coordinación interna del equipo está en project-ops.
---

# Client Management — Gestión de la Relación con el Cliente

La relación con el cliente no es un conjunto de emails y reuniones.
Es un sistema de confianza que se construye con claridad, consistencia,
y documentación impecable. Los proyectos fallan más por falta de claridad
en la relación que por falta de talento creativo.

---

## Arquitectura

```
LÓGICA (references/)
  00-client-intake.md         ← Onboarding de cliente nuevo
  01-brief-documentation.md   ← Brief oficial y sus versiones
  02-approval-management.md   ← Flujo de aprobaciones y revisiones
  03-scope-change.md          ← Manejo de cambios y scope creep
  04-communication-formats.md ← Emails, actas, reportes de status

DATOS (data/)
  document-templates.md       ← Plantillas de documentos clave
  communication-templates.md  ← Plantillas de comunicación por situación
```

---

## Protocolo de activación

```
El usuario menciona un cliente nuevo         → 00-client-intake.md
El usuario necesita documentar un brief      → 01-brief-documentation.md
Hay una entrega o aprobación pendiente       → 02-approval-management.md
El cliente pide algo que no estaba acordado  → 03-scope-change.md
Necesita redactar una comunicación           → 04-communication-formats.md
```

---

## Principio fundamental

```
Todo lo que se acuerda verbalmente no existe.
Todo lo que existe está documentado y aprobado por ambas partes.

Esto no es burocracia — es protección:
  Para el cliente: sabe exactamente qué está comprando
  Para la agencia: sabe exactamente qué debe entregar
  Para el proyecto: tiene un punto de verdad cuando hay desacuerdo

La documentación bien hecha hace las reuniones más cortas,
los proyectos más predecibles, y las relaciones más duraderas.
```

---

## Estándar de escritura en comunicaciones con el cliente

Ver `writing-standards/SKILL.md` — aplica a todo.

Específico para comunicaciones con clientes:
```
Tono: profesional, directo, sin hedging innecesario
  Malo:  "Quizás podríamos considerar..."
  Bueno: "Proponemos X porque Y."

Malas noticias: directas, con contexto y con solución
  Malo:  "Lamentablemente habrá un retraso..."
  Bueno: "La entrega se pospone al [fecha] por [razón].
          El nuevo timeline es [descripción]."

Aprobaciones: siempre con deadline explícito
  Malo:  "Por favor revisar cuando puedas"
  Bueno: "Necesitamos tu aprobación antes del [fecha] para
          mantener el timeline de lanzamiento."

Scope: nunca ambiguo
  Malo:  "Podríamos incluir algunas variaciones adicionales"
  Bueno: "Este presupuesto incluye exactamente:
          [lista]. Cualquier elemento adicional
          se cotiza por separado."
```
