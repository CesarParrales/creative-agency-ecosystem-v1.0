# Módulo 08 · SEO Assistant

## Propósito
Auditoría SEO técnica, on-page, y estrategia de keywords — propia o del competidor.
Incluye optimización para búsqueda en IA (AEO/GEO/LLMO) que los tools de Ryze
originales no cubrían.

---

## 08.1 Intake

```
□ Dominio a analizar:
□ ¿Es sitio propio o del competidor?
□ ¿Hay acceso a Google Search Console? [sí/no]
□ Objetivo del análisis:
  [ ] Auditoría técnica completa
  [ ] Auditoría de keywords y contenido
  [ ] Análisis vs. competidor (gap de keywords)
  [ ] Estrategia de programmatic SEO
  [ ] Optimización para búsqueda en IA
```

---

## 08.2 Auditoría técnica

```
CORE WEB VITALS (objetivo para Google 2025):
  LCP (Largest Contentful Paint):   < 2.5s    [bueno]
  INP (Interaction to Next Paint):  < 200ms   [bueno]
  CLS (Cumulative Layout Shift):    < 0.1     [bueno]
  Verificar: PageSpeed Insights / web.dev/measure

INDEXACIÓN:
  □ ¿Está indexado correctamente? (site:dominio.com en Google)
  □ ¿El robots.txt no bloquea páginas importantes?
  □ ¿El sitemap está actualizado y enviado a Search Console?
  □ ¿Hay páginas con canonical tags erróneos?
  □ ¿Hay contenido duplicado sin resolver?

ESTRUCTURA:
  □ ¿URLs limpias y descriptivas?
  □ ¿Jerarquía de H1/H2/H3 coherente?
  □ ¿Internal linking hacia páginas prioritarias?
  □ ¿HTTPS en todo el sitio?
  □ ¿Imágenes con alt text?
```

---

## 08.3 Auditoría on-page

```
PARA CADA PÁGINA PRIORITARIA:
  □ ¿Title tag tiene la keyword principal (< 60 caracteres)?
  □ ¿Meta description genera click (< 155 caracteres)?
  □ ¿H1 único por página con keyword principal?
  □ ¿Keyword en los primeros 100 palabras del cuerpo?
  □ ¿El contenido responde completamente la intención de búsqueda?
  □ ¿Hay datos estructurados (schema markup) relevantes?
    Para artículos: Article schema
    Para productos: Product schema
    Para FAQ: FAQ schema (visible en resultados de búsqueda)
    Para negocios locales: LocalBusiness schema
```

---

## 08.4 Estrategia de keywords

```
INVESTIGACIÓN:
  Herramientas: Semrush / Ahrefs / Google Keyword Planner / Search Console
  Para datos públicos del competidor: SE Ranking / Ubersuggest (tier básico)

CLASIFICACIÓN POR INTENCIÓN:
  Informacional: "cómo elegir llantas para BMW" → blog, guías
  Comercial:     "mejores llantas Continental Ecuador" → landing, comparativos
  Transaccional: "comprar llantas Continental Quito" → producto, CTA directo
  Navegacional:  "Continental Ecuador tienda" → brand, homepage

OPORTUNIDADES:
  Keywords que el competidor rankea y nosotros no → gap de contenido
  Keywords con búsqueda moderada y baja competencia → quick wins
  Long tail de alta conversión → menor volumen, mayor intención
```

---

## 08.5 Programmatic SEO

```
CUÁNDO APLICA:
  Muchas variantes de un mismo patrón de búsqueda
  Ejemplo: "llantas para [marca de auto] en [ciudad]"
  Ejemplo: "[producto] vs [producto] precio"

ESTRUCTURA:
  Template base: igual para todas las páginas
  Variable 1: [marca de auto / ciudad / categoría]
  Variable 2: [otra variable si aplica]
  Contenido único obligatorio por página: mínimo 1 bloque original
  → Si todas las páginas son 100% template = thin content = penalización

FUENTES DE DATA:
  CSV con todas las variaciones posibles
  API de datos del producto si existe
  Datos geográficos si el patrón es local
```

---

## 08.6 SEO para búsqueda en IA (AEO / GEO / LLMO)

```
QUÉ ES:
  AI Overviews de Google, Perplexity, ChatGPT, Claude responden
  directamente a búsquedas. Para ser citado en esas respuestas:

OPTIMIZACIONES:
  □ Respuesta directa en el primer párrafo (resumen antes del desarrollo)
  □ FAQ schema en páginas de contenido largo
  □ E-E-A-T: autor con bio, fecha de actualización, fuentes citadas
  □ Structured data actualizado
  □ Featured snippets ganados → mayor probabilidad de citación por IA
  □ Contenido con datos originales (estudios, surveys propios) →
    las IAs prefieren citar fuentes con data propia

DIFERENCIA CON SEO TRADICIONAL:
  SEO tradicional: optimizar para posición en SERP
  AEO: optimizar para ser la fuente citada en la respuesta de la IA
  No son excluyentes — el buen SEO facilita el AEO
```

---

---

# Módulo 09 · UTM & Tracking Generator

## Propósito
Generar UTMs consistentes y estructurar el sistema de tracking
para que la atribución sea confiable.

---

## 09.1 Estructura de UTM

```
URL base: [la URL de destino sin parámetros]

utm_source:    De dónde viene el tráfico (google / meta / linkedin / email / tiktok)
utm_medium:    El tipo de canal (cpc / social / email / display / organic)
utm_campaign:  El nombre de la campaña (usar guiones, sin espacios, minúsculas)
utm_content:   El creativo específico (para A/B testing de ads o emails)
utm_term:      La keyword (solo para SEM)

CONVENCIÓN OBLIGATORIA:
  Todo en minúsculas
  Guiones en lugar de espacios: "black-week-2025" no "Black Week 2025"
  Nombres descriptivos no genéricos: "lanzamiento-continental-oct25"
  no "campaña1" o "test"
```

---

## 09.2 Taxonomía de campaigns por tipo

```
PAID SOCIAL:
  utm_source:   [plataforma: meta / tiktok / linkedin]
  utm_medium:   paid-social
  utm_campaign: [nombre-campaña]-[año-mes]
  utm_content:  [formato]-[versión]: video-v1 / imagen-v2 / carrusel-v1

PAID SEARCH:
  utm_source:   google
  utm_medium:   cpc
  utm_campaign: [nombre-campaña]-[tipo: brand/generic/competitor]
  utm_term:     [keyword-principal]

EMAIL:
  utm_source:   email
  utm_medium:   email
  utm_campaign: [nombre-secuencia]-email[número]
  utm_content:  [cta-específico o sección]

INFLUENCER:
  utm_source:   [handle-del-influencer]
  utm_medium:   influencer
  utm_campaign: [nombre-campaña]

OOH / QR CODE:
  utm_source:   ooh
  utm_medium:   offline
  utm_campaign: [ubicación-campaña]
```

---

## 09.3 Checklist de verificación de tracking

```
ANTES DE LANZAR CUALQUIER CAMPAÑA:
  □ Pixel/tag verificado en todas las páginas de destino
  □ Evento de conversión disparándose correctamente
  □ UTMs en todos los links pagados
  □ GA4 recibiendo los eventos correctamente
  □ UTM builder guardado en hoja compartida del equipo
    (para que todos usen la misma taxonomía)

ERRORES FRECUENTES A EVITAR:
  UTMs en URLs internas (contamina la sesión)
  UTMs en links de email transaccional (distorsiona la atribución)
  Mayúsculas en UTMs (Google Analytics es case-sensitive:
    "Meta" ≠ "meta" — aparecen como fuentes distintas)
  Espacios en UTMs (se convierten en %20 y rompen los reports)
```

---

## 09.4 Modelo de atribución — qué usar y cuándo

```
LAST CLICK:
  Todo al último toque. Sobrevalora performance, subvalora awareness.
  Usar solo si el ciclo de compra es muy corto (< 1 día).

FIRST CLICK:
  Todo al primer toque. Sobrevalora branding.
  Útil para entender qué canal genera descubrimiento.

LINEAR:
  Distribuye equitativamente entre todos los toques.
  Direccionalmente correcto, impreciso en magnitud.

DATA-DRIVEN (Google Analytics 4 con suficiente volumen):
  ML distribuye crédito según patrones reales.
  Mejor opción si hay > 300 conversiones/mes en la cuenta.

RECOMENDACIÓN:
  Usar al menos 2 modelos y comparar la brecha.
  Complementar con encuestas de "¿cómo nos conociste?"
  para capturar canales offline o de primera exposición.
```
