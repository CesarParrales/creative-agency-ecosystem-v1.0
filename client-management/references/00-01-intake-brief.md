# Módulo 00 · Onboarding de Cliente Nuevo

## Propósito
Estructurar el proceso de inicio de una relación con un cliente nuevo.
El onboarding mal hecho crea malentendidos que persisten durante todo el proyecto.

---

## 00.1 El checklist de onboarding

```
ANTES DE LA PRIMERA REUNIÓN:
  □ ¿Quién es el cliente? (empresa, industria, tamaño, mercado)
  □ ¿Quién es el contacto principal? (nombre, cargo, nivel de decisión)
  □ ¿Hay más stakeholders con poder de aprobación? (identificar todos)
  □ ¿Hay una propuesta económica firmada o está pendiente?
  □ ¿Hay un NDA o contrato de confidencialidad requerido?

EN LA PRIMERA REUNIÓN (kick-off):
  □ Presentar el equipo de la agencia con roles claros
  □ Confirmar el objetivo del proyecto en una oración
  □ Confirmar el timeline general y las fechas clave
  □ Definir los canales de comunicación (email / WhatsApp / reuniones)
  □ Definir la frecuencia de actualización de status
  □ Identificar quién aprueba qué (matriz de aprobaciones)
  □ Confirmar el proceso de revisión (cuántas rondas, en qué tiempo)

DESPUÉS DEL KICK-OFF:
  □ Enviar acta del kick-off (ver 04-communication-formats.md)
  □ Compartir el timeline detallado
  □ Solicitar los assets de marca (logos, guidelines, fotos)
  □ Abrir el canal de comunicación acordado
  □ Agendar la próxima reunión o checkpoint
```

---

## 00.2 La matriz de stakeholders

Antes de arrancar cualquier proyecto, mapear quién tiene qué poder:

```markdown
## Matriz de Stakeholders — [Cliente] · [Proyecto]

| Nombre | Cargo | Rol en el proyecto | Poder de aprobación | Canal preferido |
|--------|-------|--------------------|--------------------|----|
| [nombre] | [cargo] | Contacto principal | Aprueba todo | Email |
| [nombre] | [cargo] | Reviewer técnico | Solo insumos | Teams |
| [nombre] | [cargo] | Aprobador final | Solo si hay conflicto | — |

NOTA: Solo una persona tiene la última palabra de aprobación.
Si hay dos personas con igual poder: aclararlo antes del primer entregable.
Los proyectos con aprobadores múltiples sin jerarquía clara
generan revisiones contradictorias que paralizan la producción.
```

---

## 00.3 Preguntas de onboarding que revelan cómo trabajar con este cliente

```
"¿Cómo fue la experiencia con agencias anteriores?"
  → Revela expectativas, frustraciones, y qué no repetir

"¿Cuál fue el proyecto más exitoso que han tenido con una agencia?"
  → Revela su definición de éxito

"¿Hay algo que definitivamente no quieren que hagamos?"
  → Revela límites no declarados antes de que sean un problema

"¿Quién más dentro de su organización necesita estar informado?"
  → Revela stakeholders ocultos que aparecerán en la revisión final

"¿Cómo prefieren recibir las noticias difíciles?"
  → Previene conflictos en el momento más delicado
```

---

---

# Módulo 01 · Brief Oficial y Documentación

## Propósito
Convertir el brief verbal o informal del cliente en un documento oficial
aprobado por ambas partes. El brief oficial es el contrato creativo del proyecto.

---

## 01.1 La diferencia entre el brief del cliente y el brief de trabajo

```
BRIEF DEL CLIENTE (lo que llega):
  Lo que el cliente comunica sobre su necesidad.
  Puede ser vago, incompleto, o enfocado en la solución en lugar del problema.
  No se puede usar directamente para trabajar.

BRIEF OFICIAL DE PROYECTO (lo que se construye):
  La interpretación estratégica del brief del cliente.
  Documentada, revisada, y aprobada por el cliente.
  Este es el documento que rige el trabajo.

El proceso:
  Brief del cliente → análisis del equipo → brief oficial borrador →
  revisión con el cliente → ajustes → aprobación → trabajo comienza

Nunca empezar a trabajar con solo el brief del cliente sin este proceso.
"Pero nos dio mucho detalle" no es excusa — el detalle no reemplaza la aprobación.
```

---

## 01.2 Estructura del brief oficial de proyecto

```markdown
## BRIEF OFICIAL DE PROYECTO

**Cliente**: [nombre]
**Proyecto**: [descripción corta]
**Fecha**: [YYYY-MM-DD]
**Versión**: 1.0
**Estado**: [Borrador / En revisión / Aprobado]

---

### 1. Contexto del negocio
[Por qué existe este proyecto. El problema o la oportunidad de negocio.
En 2-3 párrafos. Sin tecnicismos de marketing — en el lenguaje del cliente.]

### 2. Objetivo del proyecto
[UNA oración. Lo que debe haber cambiado cuando el proyecto termine.
No "hacer una campaña". Sí "aumentar el conocimiento de marca entre X audiencia
en Y mercado hasta Z%", o "lanzar el producto X con Y leads calificados en Z semanas".]

### 3. Audiencia objetivo
[Descripción del target con el nivel de especificidad necesario.
No "adultos entre 25 y 45 años". Sí el perfil con tensiones y motivaciones.]

### 4. Mensaje central
[Lo que el target debe pensar, sentir, o hacer después de la campaña.
Una oración. No una lista de beneficios.]

### 5. Alcance del trabajo
[Lista explícita de lo que está INCLUIDO en este proyecto.
Cada entregable nombrado específicamente.]

### 6. Lo que NO está incluido
[Lista de lo que explícitamente queda fuera.
Esto previene el scope creep más que cualquier contrato.]

### 7. Restricciones
[Presupuesto, timeline, restricciones de marca, legales, o de mercado.
Todo lo que limita el trabajo.]

### 8. Criterios de éxito
[Cómo se mide que el proyecto fue exitoso.
Con métricas específicas y verificables.]

### 9. Timeline de entregables
[Fechas de cada entrega principal. Ver project-ops para el timeline detallado.]

### 10. Aprobaciones
[Firma o confirmación escrita de ambas partes.]

---

**Aprobado por el cliente**: [nombre] — [fecha]
**Aprobado por la agencia**: [nombre] — [fecha]
```

---

## 01.3 Control de versiones del brief

```
NOMENCLATURA:
  Brief_[Cliente]_[Proyecto]_v1.0_[YYYYMMDD].pdf
  Brief_[Cliente]_[Proyecto]_v1.1_[YYYYMMDD].pdf (revisión menor)
  Brief_[Cliente]_[Proyecto]_v2.0_[YYYYMMDD].pdf (cambio significativo)

REGISTRO DE CAMBIOS (al pie de cada versión):
  v1.0 — [fecha] — Versión inicial enviada al cliente
  v1.1 — [fecha] — Ajuste en alcance según reunión del [fecha]
  v2.0 — [fecha] — Reformulación del objetivo tras cambio de estrategia

REGLA DE ORO:
  Cuando el brief cambia, el timeline y el presupuesto se revisan.
  No hay cambio de brief sin conversación de consecuencias.
  Documentarlo siempre antes de que el equipo ajuste su trabajo.
```
