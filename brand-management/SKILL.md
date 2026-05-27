---
name: brand-management
version: 1.0.0
description: >
  Gestión operativa de marca — el trabajo cotidiano que asegura que la
  estrategia definida en brand-strategy se ejecute con consistencia en
  cada punto de contacto. Cubre: auditoría de consistencia de materiales,
  aprobación de piezas de producción contra los lineamientos de marca,
  onboarding de proveedores y equipos a los brand guidelines, gestión de
  la evolución de la identidad, y protección del equity de marca.
  Usar cuando se necesite: revisar si un material respeta la marca,
  aprobar o rechazar piezas de producción, entrenar a un proveedor en
  los guidelines, o gestionar una evolución de identidad visual.
  Esta skill opera entre brand-strategy (define) y
  creative-production-inventory (produce).
---

# Brand Management — Gestión Operativa de Marca

brand-strategy define quién es la marca.
creative-production-inventory produce las piezas.
brand-management asegura que lo que se produce sea coherente
con quién la marca dice ser.

Sin este eslabón, la estrategia más sólida se erosiona pieza a pieza
en manos de distintos diseñadores, agencias, y proveedores que
interpretan los guidelines a su manera.

---

## Arquitectura

```
LÓGICA (references/)
  00-brand-audit.md           ← Auditoría de consistencia de marca
  01-approval-protocol.md     ← Protocolo de aprobación de materiales
  02-guidelines-onboarding.md ← Onboarding de proveedores y equipos
  03-brand-evolution.md       ← Gestión de evolución de identidad
  04-brand-protection.md      ← Protección del equity y uso incorrecto

DATOS (data/)
  common-brand-errors.md      ← Errores frecuentes documentados por categoría
  approval-checklist.md       ← Checklist de aprobación por tipo de pieza
```

---

## Posición en el ecosistema

```
brand-strategy          → Define: posicionamiento, plataforma, personalidad
        ↓
brand-management        ← AQUÍ: asegura coherencia en la ejecución
        ↓
creative-production-inventory → Produce: piezas, formatos, adaptaciones
```

---

## Protocolo de activación

```
"¿Esta pieza respeta la marca?"         → 00-brand-audit.md
"¿Puedo aprobar este material?"         → 01-approval-protocol.md
"Hay un proveedor nuevo en el equipo"   → 02-guidelines-onboarding.md
"Queremos actualizar la identidad"      → 03-brand-evolution.md
"Encontré un uso incorrecto de la marca" → 04-brand-protection.md
```

---

## Principio fundamental

```
La consistencia de marca no es estética — es confianza.
Cada vez que la marca se ve diferente en dos puntos de contacto,
el consumidor actualiza su percepción de la marca hacia abajo.

La consistencia no significa rigidez.
Significa que cada variación es una decisión consciente
que respeta el espíritu de la marca — no un error de
un diseñador que no leyó los guidelines.

El Brand Manager no es el policía del logo.
Es el guardián del significado de la marca.
```

---

## Estándar de escritura

Ver `writing-standards/SKILL.md` — aplica a todos los outputs.

En brand-management específicamente:
```
Los feedbacks de aprobación son claros y específicos.
  Malo:  "No se ve bien como marca"
  Bueno: "El peso tipográfico usado no corresponde al definido
          en los guidelines (se usó Regular donde corresponde Bold).
          Ajustar a Helvetica Neue Bold para el headline principal."

Los rechazos incluyen siempre la corrección específica.
Aprobar o rechazar sin explicación no construye capacidades en el equipo.
```
