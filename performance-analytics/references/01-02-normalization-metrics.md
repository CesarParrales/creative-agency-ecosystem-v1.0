# Módulo 01 · Diccionario de Normalización Cross-Canal

## Propósito
Cada plataforma nombra las mismas cosas de forma distinta. Sin normalización,
comparar canales es comparar idiomas. Este diccionario establece el lenguaje común.

---

## 01.1 Equivalencias de métricas de alcance

| Concepto universal | Meta | Google Ads | TikTok | LinkedIn | GA4 |
|-------------------|------|-----------|--------|----------|-----|
| Personas alcanzadas | Alcance | Usuarios únicos | Cuentas alcanzadas | Impresiones únicas (est.) | Users |
| Exposiciones totales | Impresiones | Impresiones | Impresiones | Impresiones | Pageviews / Impressions |
| Veces promedio visto | Frecuencia | — | Frecuencia | — | Sessions per user |
| Costo por mil exposiciones | CPM | CPM | CPM | CPM | — |

---

## 01.2 Equivalencias de métricas de acción

| Concepto universal | Meta | Google Ads | TikTok | LinkedIn | Email |
|-------------------|------|-----------|--------|----------|-------|
| Click al destino | Clics en el enlace | Clics | Clics | Clics | Clics |
| Tasa de click | CTR (clics/impresiones) | CTR | CTR | CTR | Click rate |
| Costo por click | CPC | CPC | CPC | CPC | — |
| Interacciones totales | Interacciones | — | Interacciones | Interacciones | — |
| Tasa de interacción | Tasa de interacción | — | Tasa de engagement | Tasa de engagement | — |

---

## 01.3 Equivalencias de métricas de video

| Concepto universal | Meta | Google/YouTube | TikTok | LinkedIn |
|-------------------|------|---------------|--------|----------|
| Reproducción a 25% | Video plays at 25% | — | 25% watched | — |
| Reproducción a 50% | Video plays at 50% | — | 50% watched | — |
| Reproducción completa | ThruPlays / 100% | View-through rate | 100% watched | — |
| Costo por vista | CPV | CPV | CPV | — |
| Tasa de vista completa | VTR | VTR | VTR | — |

---

## 01.4 Equivalencias de métricas de conversión

| Concepto universal | Meta | Google Ads | GA4 | CRM |
|-------------------|------|-----------|-----|-----|
| Acción de objetivo completada | Resultado | Conversión | Evento de conversión | Oportunidad / Venta |
| Costo por conversión | Costo por resultado | CPA (costo por adquisición) | — | CAC real |
| Retorno sobre inversión | ROAS | ROAS / Conv. value | — | Revenue / Inversión |
| Lead generado | Lead (si es el objetivo) | Conversión tipo lead | Formulario enviado | Lead en CRM |
| Costo por lead | CPL | CPL | — | CPL real (CRM) |

---

## 01.5 El problema de "Resultados" en Meta

```
Meta llama "Resultados" a lo que sea que hayas definido como objetivo de la campaña:
  Si el objetivo es alcance: Resultado = Personas alcanzadas
  Si el objetivo es tráfico: Resultado = Clics al enlace
  Si el objetivo es leads:   Resultado = Leads generados
  Si el objetivo es ventas:  Resultado = Compras

Un reporte de Meta con "X Resultados" es inútil sin saber
cuál era el objetivo de la campaña.
→ SIEMPRE preguntar o verificar el objetivo antes de interpretar.
```

---

## 01.6 Declaración de equivalencias usadas

Al normalizar datos en un análisis, declarar siempre:

```
"Para este análisis, usamos las siguientes equivalencias:
  [Métrica de plataforma A] = [Concepto universal]
  [Métrica de plataforma B] = [Concepto universal]
  Las comparaciones entre canales son aproximadas debido a
  diferencias metodológicas en la medición de cada plataforma."
```

---

---

# Módulo 02 · Jerarquía de Métricas

## Propósito
Establecer qué métricas importan, en qué orden, y cuáles son ruido disfrazado de señal.
El problema más común en reporting de marketing: optimizar las métricas equivocadas.

---

## 02.1 La pirámide de métricas

```
                    MÉTRICAS DE NEGOCIO
                   (las que realmente importan)
              Revenue / Ventas atribuidas
              CPA real (Costo por Adquisición)
              CLV / LTV (si hay datos de retención)
              ROAS verificado contra CRM
                    ─────────────────────
                 MÉTRICAS DE CANAL
              (indicadores del camino)
           CPL, CPC, CTR, VTR, Conversion Rate
           Landing page conversion rate
           Email open rate, click rate
              ─────────────────────────────
         MÉTRICAS DE ACTIVIDAD
         (indicadores de presencia, no de resultado)
      Impresiones, Alcance, Frecuencia
      Likes, Comentarios, Shares
      Seguidores ganados
         ─────────────────────────────────────────
   VANITY METRICS
   (números que se ven bien pero no dicen nada solos)
Impresiones totales sin contexto de audiencia
Fans / seguidores sin tasa de engagement
"Resultados" de Meta sin definir el objetivo
```

---

## 02.2 Métricas por objetivo de campaña

### Awareness / Alcance
```
KPI primario:    Alcance único (personas distintas alcanzadas)
KPI secundario:  Frecuencia (promedio de exposiciones por persona)
KPI terciario:   CPM (eficiencia del alcance)
Señal de éxito:  Alcance creciente con frecuencia controlada (2-4)
Señal de alerta: Frecuencia > 7 = saturación. Costo por persona nueva aumenta.
```

### Consideración / Tráfico / Engagement
```
KPI primario:    CTR (clics / impresiones)
KPI secundario:  CPC (eficiencia del click)
                 Engagement rate (interacciones / alcance)
                 VTR para video (completions / impresiones)
Señal de éxito:  CTR por encima del benchmark de la categoría
Señal de alerta: Alto CTR + bajo tiempo en página = mensaje engañoso
                 (la promesa del ad no corresponde a la landing)
```

### Conversión / Ventas / Leads
```
KPI primario:    CPA o CPL (costo por resultado de negocio)
                 ROAS (revenue / inversión en ads)
                 Conversion rate (conversiones / clicks)
KPI secundario:  Quality of leads (si hay datos del CRM)
Señal de éxito:  CPA por debajo del objetivo. ROAS por encima del break-even.
Señal de alerta: ROAS alto en la plataforma + revenue bajo en CRM
                 = problema de atribución o calidad de conversión
```

### Retención / Fidelización
```
KPI primario:    Tasa de recompra / frecuencia de compra
                 Churn rate (si aplica)
                 LTV proyectado
KPI secundario:  Open rate de email, click rate de email
                 Engagement de clientes actuales en redes
Señal de éxito:  Clientes que regresan con mayor LTV
Señal de alerta: Alto costo de adquisición + baja retención
                 = el negocio pierde dinero aunque los ads "funcionen"
```

---

## 02.3 Las métricas que nunca deben usarse solas

```
IMPRESIONES SOLAS:
  Sin alcance: no se sabe si llegó a muchas personas pocas veces
               o a pocas personas muchas veces.

ALCANCE SOLO:
  Sin saber si el alcance es del target correcto, es ruido.

ENGAGEMENT (likes, comentarios) SIN CTR O CONVERSIÓN:
  Un post viral con muchos likes puede no generar ninguna venta.
  La correlación entre engagement y conversión es débil.

FOLLOWERS/FANS GANADOS:
  Los seguidores que no compran no construyen el negocio.

ROAS DE PLATAFORMA SIN CONTRASTAR CON CRM:
  Meta se atribuirá todas las conversiones que pueda.
  El ROAS real se mide contra revenue verificado, no contra
  el número que Meta reporta en el dashboard.
```
