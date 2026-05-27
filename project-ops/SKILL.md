---
name: project-ops
version: 1.0.0
description: >
  Coordinación interna del equipo creativo de agencia. Cubre: planificación
  de timelines de producción, asignación de tareas por disciplina, control
  de entregables internos, estimación de horas y costos, gestión de
  proveedores y freelancers, y retrospectivas de proyecto. Usar cuando
  se necesite: armar el timeline de un proyecto, asignar trabajo al equipo,
  hacer seguimiento de entregables internos, o calcular cuánto cuesta producir
  algo. Esta skill opera del lado interno — la relación con el cliente está
  en client-management.
---

# Project Ops — Coordinación Interna del Equipo Creativo

La operación de un proyecto creativo tiene dos mundos paralelos:
lo que el cliente ve y lo que el equipo vive. Esta skill gestiona
el segundo. Un equipo bien coordinado produce mejor trabajo,
con menos estrés, y en los tiempos acordados.

---

## Arquitectura

```
LÓGICA (references/)
  00-project-planning.md     ← Timeline, hitos, y estructura del proyecto
  01-task-assignment.md      ← Asignación de trabajo por disciplina
  02-production-tracking.md  ← Seguimiento de entregables internos
  03-estimation.md           ← Estimación de horas y costos de producción
  04-vendor-management.md    ← Proveedores, freelancers, y terceros
  05-retrospective.md        ← Qué aprender de cada proyecto

DATOS (data/)
  production-timelines.md    ← Timelines estándar por tipo de proyecto
  hour-estimations.md        ← Referencia de horas por disciplina y pieza
```

---

## Protocolo de activación

```
Inicio de proyecto nuevo          → 00-project-planning.md
Asignar trabajo al equipo         → 01-task-assignment.md
Revisar el status interno         → 02-production-tracking.md
Cotizar o estimar un proyecto     → 03-estimation.md
Hay proveedores o freelancers     → 04-vendor-management.md
El proyecto terminó               → 05-retrospective.md
```

---

## Principio fundamental

```
El timeline es una promesa — al cliente y al equipo.
Construirlo sin considerar la carga real del equipo
produce promesas que no se pueden cumplir.

Mejor un timeline honesto que tarde el cliente no acepta
que un timeline optimista que el equipo no puede cumplir.

La diferencia entre una agencia que crece y una que sangra:
  Una gestiona sus proyectos. La otra los sufre.
```
