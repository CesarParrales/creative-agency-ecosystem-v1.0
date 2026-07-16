---
name: crm-lifecycle
version: 1.0.0
description: >
  CRM y automatización de marketing: arquitectura de la base de datos,
  segmentación, lead scoring, flujos de lifecycle marketing, automatizaciones,
  e integración con ventas. Usar cuando el cliente necesite: estructurar su
  CRM, definir segmentos de audiencia, construir flujos automáticos de
  comunicación, implementar lead scoring, o conectar marketing con el equipo
  de ventas. Complementa a market-intelligence (que tiene email sequences
  tácticas) con la arquitectura estratégica del sistema completo de
  gestión de relaciones con clientes.
---

# CRM & Lifecycle Marketing — Arquitectura de la Relación con el Cliente

El email marketing táctico envía mensajes.
El lifecycle marketing construye el sistema que determina
qué mensaje recibe cada persona, cuándo, y por qué.
La diferencia es la que hay entre disparar y apuntar.

---

## Arquitectura de la skill

```
LÓGICA (references/)
  00-crm-architecture.md     ← Estructura de la base de datos y segmentación
  01-lead-scoring.md         ← Cómo calificar leads automáticamente
  02-lifecycle-stages.md     ← Las etapas del ciclo de vida del cliente
  03-automation-flows.md     ← Flujos automáticos por etapa y comportamiento
  04-sales-integration.md    ← Alineación marketing-ventas (SLA, handoff)

DATOS (data/)
  platform-comparison.md     ← Comparativa de plataformas de CRM/MAP
```

---

## Posición en el ecosistema

```
market-intelligence (email táctico) → piezas individuales de comunicación
crm-lifecycle → el sistema que orquesta cuándo y a quién van esas piezas

media-planning → trae tráfico al top of funnel
crm-lifecycle → convierte y retiene ese tráfico una vez dentro

performance-analytics → mide el resultado
crm-lifecycle → define qué se mide y en qué etapa
```

---

## Módulo 00 · Arquitectura del CRM

### Los datos que debe capturar el CRM

```
DATOS DEMOGRÁFICOS / FIRMOGRÁFICOS:
  B2C: nombre, email, teléfono, ciudad, edad (opcional), género (opcional)
  B2B: nombre, cargo, empresa, industria, tamaño de empresa, país

DATOS DE COMPORTAMIENTO (los más valiosos):
  □ Páginas visitadas y frecuencia
  □ Contenido descargado o consumido
  □ Emails abiertos y clicks
  □ Formularios completados
  □ Historial de compras (producto, valor, fecha, frecuencia)
  □ Interacciones con el equipo de ventas
  □ NPS / feedback dado

DATOS DE ORIGEN:
  □ Canal de adquisición (UTM source/medium/campaign)
  □ Primera interacción (landing page, contenido, evento)
  □ Campaña que generó el lead

DATOS DE ESTADO:
  □ Etapa del lifecycle (ver Módulo 02)
  □ Score del lead (ver Módulo 01)
  □ Propietario del contacto (sales rep asignado)
  □ Fecha del próximo follow-up
```

### Segmentación básica

```
Sin segmentación, el CRM es una lista de emails.
Con segmentación, es un sistema de comunicación personalizada.

SEGMENTACIÓN POR COMPORTAMIENTO (la más valiosa):
  Activos: abrieron un email o visitaron el sitio en los últimos 30 días
  Dormidos: sin actividad en 31-90 días
  Inactivos: sin actividad en más de 90 días
  → Cada segmento recibe comunicaciones distintas

SEGMENTACIÓN POR VALOR:
  Alto valor: clientes con LTV > [umbral] o leads con alto scoring
  Medio valor: clientes o leads en rango medio
  Bajo valor / volumen: leads fríos o clientes de bajo ticket

SEGMENTACIÓN POR ETAPA DEL FUNNEL:
  Ver Módulo 02 — cada etapa tiene su propia lógica de comunicación

SEGMENTACIÓN POR PRODUCTO / INTERÉS:
  Un contacto que descargó un contenido sobre X
  está señalando interés en X — comunicarle sobre X primero
```

---

## Módulo 01 · Lead Scoring

### Por qué el scoring importa

```
Sin scoring: el equipo de ventas llama a todos los leads por igual
             → pierde tiempo en leads fríos, pierde leads calientes que
               no se atendieron a tiempo

Con scoring: los leads más calificados se identifican automáticamente
             → ventas enfoca su tiempo en los que tienen más probabilidad
               de convertir

El scoring no reemplaza el criterio humano — lo prioriza.
```

### Modelo de scoring en dos dimensiones

```
DIMENSIÓN 1 — FIT (¿es el perfil correcto?)
  Mide qué tan cercano es el lead al ICP definido.
  Datos demográficos o firmográficos.

  Ejemplo para B2B:
    Cargo C-level o Director:     +20 puntos
    Gerente o Coordinador:        +10 puntos
    Sin cargo relevante:           +0 puntos
    Empresa 50-500 empleados:     +15 puntos
    Empresa 10-50 empleados:      +8 puntos
    Industria target:             +10 puntos
    País de operación correcto:   +10 puntos

DIMENSIÓN 2 — ENGAGEMENT (¿está mostrando interés?)
  Mide el comportamiento del lead en los canales propios.

  Ejemplo:
    Abrió 3+ emails en la última semana:      +15 puntos
    Visitó la página de precios:              +25 puntos
    Descargó un caso de estudio:             +20 puntos
    Completó un formulario de contacto:      +40 puntos
    Visitó el sitio 3+ veces esta semana:    +15 puntos
    No abrió emails en 30 días:             -10 puntos
    Se dio de baja de un email:             -20 puntos

UMBRALES DE ACCIÓN:
  Score 0-30:    Lead frío — nurture automático, sin intervención humana
  Score 31-60:   Lead tibio — nurture activo, monitorear
  Score 61-85:   Lead caliente — alertar a ventas, intervención pronta
  Score 86+:     Lead MQL (Marketing Qualified Lead) — pasar a ventas hoy
```

---

## Módulo 02 · Etapas del Lifecycle

```
ETAPA 1 — STRANGER (desconocido):
  Aún no está en la base de datos.
  Canal: marketing de atracción (SEO, ads, social, referidos)
  Objetivo: convertir en Lead

ETAPA 2 — LEAD (contacto captado):
  Está en la base de datos pero sin calificación suficiente.
  Canal: nurture automático, contenido educativo
  Objetivo: avanzar a MQL

ETAPA 3 — MQL (Marketing Qualified Lead):
  Score suficiente para pasar a ventas.
  Canal: outreach personalizado del equipo de ventas
  Objetivo: agendar una reunión / demo

ETAPA 4 — SQL (Sales Qualified Lead):
  Ventas confirmó que hay oportunidad real.
  Canal: proceso de ventas activo
  Objetivo: propuesta y cierre

ETAPA 5 — CLIENTE:
  Compró. Ahora empieza el trabajo de retención.
  Canal: onboarding, CSM, comunicaciones de cliente
  Objetivo: primera experiencia exitosa (activation)

ETAPA 6 — CLIENTE ACTIVO / LEAL:
  Usa el producto/servicio regularmente. Alta satisfacción.
  Canal: comunicaciones de valor, upsell, referidos
  Objetivo: aumentar LTV y generar advocacy

ETAPA 7 — EN RIESGO:
  Señales de churn: uso cayendo, tickets de soporte, NPS bajo.
  Canal: intervención proactiva del CSM o ventas
  Objetivo: retener antes de que se vaya

ETAPA 8 — INACTIVO / PERDIDO:
  Dejó de usar o canceló.
  Canal: win-back campaigns (limitadas)
  Objetivo: reactivar si es viable, aprender si no lo es
```

---

## Módulo 03 · Flujos de Automatización

### El mapa de automatizaciones mínimas viables

```
FLUJO 1 — WELCOME SEQUENCE (nuevos leads):
  Trigger: suscripción al newsletter o descarga de lead magnet
  Emails: 5 emails en 10 días
  Objetivo: entregar valor, establecer confianza, identificar interés
  Ver estructura completa en market-intelligence / email-sequence

FLUJO 2 — LEAD NURTURE (leads fríos/tibios):
  Trigger: lead con score < 60 y sin actividad de compra
  Frecuencia: 1-2 emails por semana con contenido educativo
  Objetivo: mantener el contacto hasta que el timing sea correcto

FLUJO 3 — MQL ALERT (handoff a ventas):
  Trigger: lead alcanza score MQL
  Acción automática: notificación al sales rep asignado
  Contenido de la notificación: historial del lead, páginas visitadas,
                                contenidos consumidos, score actual
  SLA: ventas debe contactar en [N] horas (ver Módulo 04)

FLUJO 4 — ONBOARDING DE CLIENTE NUEVO:
  Trigger: etapa cambia a "Cliente"
  Emails: secuencia de 4-6 emails en 30 días
  Objetivo: asegurar la activación — que el cliente use el producto/servicio
            y experimente el primer valor real

FLUJO 5 — DETECCIÓN DE RIESGO DE CHURN:
  Trigger: comportamiento que indica riesgo (uso cayendo, login sin actividad)
  Acción: alerta al CSM + email automático de check-in
  Objetivo: intervenir antes de que el cliente decida irse

FLUJO 6 — WIN-BACK (clientes inactivos):
  Trigger: sin actividad en [N] días / cancelación
  Emails: máximo 3 emails espaciados
  Objetivo: reactivar si hay propuesta de valor nueva / si el timing cambió
  Regla: si no hay respuesta al 3er email → mover a inactivo, no seguir molestando

FLUJO 7 — RE-ENGAGEMENT (leads dormidos):
  Trigger: sin apertura de email en 90+ días
  Emails: 3 emails con CTA de confirmación de interés
  Último email: "¿Deseas seguir recibiendo nuestros emails?"
  Acción si no hay respuesta: mover a inactivo o eliminar
  → Mantener la lista limpia es más valioso que mantenerla grande
```

### Reglas de automatización que se respetan siempre

```
□ Un contacto no puede estar en dos flujos activos simultáneamente
  que se contradigan en tono o mensaje
□ Los flujos tienen condiciones de salida claras
  (si el lead compra, sale del flujo de nurture inmediatamente)
□ Frecuencia máxima: no más de 2 emails por semana de la misma marca
  excepto en welcome sequence donde la expectativa es más alta
□ Siempre existe la opción de darse de baja en cada email
□ Los flujos se revisan y optimizan trimestralmente — no son set-and-forget
```

---

## Módulo 04 · Integración Marketing-Ventas

```
EL SLA (Service Level Agreement) ENTRE MARKETING Y VENTAS:

Marketing se compromete a:
  □ Definir y actualizar el ICP con criterios claros
  □ Pasar solo leads que alcancen el umbral MQL definido
  □ Incluir el contexto del lead en la notificación a ventas
    (historial, páginas visitadas, contenido consumido, score)
  □ No inflar el scoring para cumplir metas de volumen

Ventas se compromete a:
  □ Contactar los MQLs en menos de [N] horas de recibir la alerta
  □ Registrar el resultado del contacto en el CRM (contactado, no disponible,
    no calificado, en proceso)
  □ Dar feedback sobre la calidad de los MQLs mensualmente
    (¿el perfil que marketing define como MQL convierte?)
  □ No "perder" leads en su bandeja — el CRM es el sistema de verdad

EL FEEDBACK LOOP (crítico para mejorar el scoring):
  Mensualmente: ventas reporta
  → % de MQLs que se convirtieron en SQL (calidad del scoring)
  → % de SQL que se cerraron (calidad del proceso de ventas)
  → Características de los leads que sí convierten vs. los que no

  Marketing ajusta el scoring basándose en este feedback.
  Sin este loop: el scoring queda calibrado para el mercado de hace 6 meses.
```

---

## Datos: Comparativa de Plataformas CRM/MAP

```yaml
---
data_file: crm-platform-comparison
last_updated: 2026-07-16
validity_period: 12 months
next_update_expected: 2027-07-16
notes: "Revisión julio 2026: el panorama de plataformas (Mailchimp,
        ActiveCampaign, HubSpot, Salesforce) sigue estructuralmente igual.
        Verificar precios y tiers directamente con el proveedor antes
        de recomendar una implementación."
---
```

```
PLATAFORMAS PARA PEQUEÑAS EMPRESAS / AGENCIAS:
  Mailchimp:    Email marketing + automatizaciones básicas
                Bueno para: newsletters, welcome sequences simples
                Limitación: CRM muy básico, scoring limitado

  ActiveCampaign: Email + CRM + automatizaciones avanzadas
                  Bueno para: lifecycle completo en SMB
                  Precio: desde $15/mes (hasta 500 contactos)

  HubSpot (Free/Starter): CRM gratuito + marketing básico
                  Bueno para: empezar sin costo, escalar después
                  Limitación: funciones avanzadas requieren plan caro

PLATAFORMAS PARA EMPRESAS MEDIANAS:
  HubSpot Professional/Enterprise:
    CRM + marketing automation + ventas + servicio integrados
    El ecosistema más completo pero el más caro

  Salesforce + Pardot/Marketing Cloud:
    Para empresas con equipos de ventas grandes y procesos complejos
    Alta implementación, alto costo, alta potencia

  Klaviyo: Especializado en e-commerce
    Excelente para tiendas online (Shopify, WooCommerce)
    Integración nativa con datos de compra

PARA LATAM / MERCADOS HISPANOHABLANTES:
  WhatsApp Business API: crítico para el mercado LATAM
    Plataformas de integración: Treble.ai, Kommo, Cliengo
    El CRM que no integra WhatsApp está ignorando el canal principal de LATAM

  MercadoLibre CRM: Si el negocio vende en marketplace
    Integración con datos de compra de ML
```
