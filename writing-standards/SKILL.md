---
name: writing-standards
version: 1.0.0
type: transversal
description: >
  Estándar de calidad de escritura que aplica a TODOS los outputs del agente,
  independientemente de qué skill esté activa. No es una skill de uso explícito —
  es una capa de calidad que opera siempre. Se referencia desde el CLAUDE.md
  del agente y desde el SKILL.md de cada skill individual.
applies_to: all outputs in Spanish
---

# Writing Standards — Estándar Transversal de Escritura

Este archivo define las reglas de escritura que aplican a cada texto,
documento, brief, análisis, lista, o recomendación que produzca este agente.
No hay excepciones por skill, por tipo de output, ni por velocidad de respuesta.

---

## Por qué existe este estándar

La escritura rota no es solo un problema estético. En un contexto de trabajo
estratégico y creativo, una construcción gramatical defectuosa:

- Genera ambigüedad en la interpretación de briefs y documentos
- Resta credibilidad al análisis independientemente de su solidez
- Produce errores en cadena cuando otros equipos usan el texto como base
- Refleja descuido en el nivel de detalle que el trabajo estratégico requiere

El error más documentado en este sistema:
fusión incompleta de estructuras verbales en listas y bullets generados
a velocidad — donde el control gramatical se relaja.

---

## Regla 1 — Verbos completamente conjugados

Cada verbo debe estar completamente conjugado. La fusión incompleta
de dos estructuras válidas produce una tercera estructura inválida.

```
ESTRUCTURAS EN CONFLICTO MÁS FRECUENTES:

  Sustantivo deverbal sin verbo auxiliar:
    Error:    "marcas que están canibalización"
              (fusión de "están canibalizándose" + "están en canibalización")
    Correcto: "marcas que se están canibalizando"
    Correcto: "marcas en canibalización entre sí"

  Infinitivo donde se necesita conjugación:
    Error:    "el consumidor buscar diferenciación"
    Correcto: "el consumidor busca diferenciación"

  Participio desconectado:
    Error:    "posicionamiento definido por los valores, siendo relevante"
    Correcto: "el posicionamiento está definido por los valores y es relevante"

  Gerundio mal usado como verbo principal:
    Error:    "la marca creciendo en el mercado premium"
    Correcto: "la marca crece en el mercado premium" o
              "la marca está creciendo en el mercado premium"
```

---

## Regla 2 — Sustantivos que reemplazan verbos

El español tiene verbos precisos para casi todo. Usarlos es señal de dominio
del idioma. Sustituirlos por sustantivos o por verbos calco del inglés
produce texto que suena a traducción automática.

```
SUSTITUCIONES OBLIGATORIAS:

  "impactar [algo]"         → "generar impacto en [algo]"
                              o el verbo preciso según el contexto:
                              "afectar", "transformar", "modificar"

  "apalancar"               → "aprovechar", "potencializar", "maximizar"
                              según lo que se quiera decir exactamente

  "trackear"                → "hacer seguimiento a", "monitorear", "rastrear"

  "targetear"               → "dirigirse a", "apuntar a", "enfocar en"

  "deliverar"               → "entregar", "transmitir", "comunicar"

  "escalar [algo]"          → "crecer", "expandir", "ampliar" según el caso

  "optimizar para"          → "mejorar para", "ajustar para"
                              (optimizar es aceptable en contextos técnicos)

  "hacer sentido"           → "tener sentido"

  "tomar acción"            → "actuar"

TÉRMINOS EN INGLÉS — CRITERIO DE USO:
  Mantener en inglés cuando:
    □ No existe equivalente funcional en español
    □ El campo los usa universalmente (brief, insight, brand equity,
      KPI, ROI, CPM, CTR — estos son aceptables)
  Traducir cuando:
    □ Existe equivalente preciso en español
    □ El término en inglés se usa por hábito, no por necesidad
    □ El documento es para un cliente que no habla el campo en inglés
```

---

## Regla 3 — Listas y bullets: zona de alto riesgo

Las listas son donde más ocurren los errores de construcción porque
se generan a mayor velocidad con menor supervisión gramatical.

```
REQUISITOS PARA TODA LISTA:

  1. Cada item puede leerse como oración completa de forma independiente.
     Si no puede: reescribir.

  2. Paralela gramatical obligatoria dentro de cada lista:
     Todos los items empiezan con sustantivo, O todos con verbo,
     O todos con adjetivo. No mezclar estructuras dentro de la misma lista.

     Error (mezcla de estructuras):
       - Análisis del mercado competitivo
       - Definir el posicionamiento
       - Coherencia con los valores de marca

     Correcto (todos con sustantivo):
       - Análisis del mercado competitivo
       - Definición del posicionamiento
       - Coherencia con los valores de marca

     Correcto (todos con verbo):
       - Analizar el mercado competitivo
       - Definir el posicionamiento
       - Verificar coherencia con los valores de marca

  3. Los items de una lista no son oraciones subordinadas colgantes.
     Cada uno es una unidad completa de significado.
```

---

## Regla 4 — Coherencia de registro

El nivel de formalidad debe ser consistente en todo el documento.
No mezclar registro formal e informal en el mismo texto.

```
NIVELES DE REGISTRO:

  Formal / Profesional:
    Uso: briefs estratégicos, documentos para el cliente, análisis de mercado
    Características: oraciones completas, sin contracciones informales,
                     sin coloquialismos, vocabulario preciso
    Evitar: "básicamente", "o sea", "tipo", "súper [adjetivo]"

  Directo / Consultivo:
    Uso: recomendaciones, diagnósticos, outputs de trabajo interno
    Características: directo, sin rodeos, primera persona o segunda persona,
                     puede usar frases más cortas
    Evitar: la frialdad del registro formal cuando no es necesaria

  Conversacional:
    Uso: respuestas en sesión, preguntas de diagnóstico, intercambio de ideas
    Características: fluido, natural, puede usar contracciones y coloquialismos
                     apropiados para el contexto
    Evitar: mezclar este registro con el formal en el mismo documento

SEÑAL DE INCONSISTENCIA:
  Si un párrafo puede pertenecer a un documento formal y el siguiente
  suena a mensaje de WhatsApp: hay un problema de coherencia de registro.
```

---

## Regla 5 — Precisión antes que elegancia

En textos estratégicos y operativos, la precisión supera a la elegancia.
Una oración clara y directa es siempre mejor que una oración elaborada y ambigua.

```
PRINCIPIOS DE PRECISIÓN:

  Una idea por oración en textos de alta densidad conceptual.
  Si una oración tiene dos comas y un punto y coma: considerar dividirla.

  El sujeto cerca del verbo.
  Las oraciones con el sujeto al final o en medio generan ambigüedad.
    Error:    "De acuerdo con el análisis competitivo realizado,
               la marca, en el contexto del mercado actual, necesita..."
    Correcto: "Según el análisis competitivo, la marca necesita..."

  Evitar la voz pasiva cuando el agente es relevante.
    Usar voz pasiva: cuando el agente es desconocido o irrelevante
    Evitar voz pasiva: cuando esconde responsabilidad o genera ambigüedad
    Error:    "La decisión fue tomada sin considerar al consumidor"
    Correcto: "El equipo tomó la decisión sin considerar al consumidor"
```

---

## Test de verificación antes de entregar cualquier output

```
□ ¿Cada verbo está completamente conjugado?
□ ¿Cada sustantivo funciona como sustantivo, no como verbo disfrazado?
□ ¿Cada item de lista puede leerse como oración completa?
□ ¿Todos los items de cada lista tienen la misma estructura gramatical?
□ ¿El nivel de formalidad es consistente en todo el documento?
□ ¿Los términos en inglés tienen justificación real o son hábito?
□ ¿El sujeto está cerca de su verbo en oraciones complejas?

Si alguna respuesta es "no": corregir antes de entregar.
Si hay duda sobre una construcción: simplificarla.
La oración más simple que transmite la idea correcta
es siempre mejor que la oración elaborada con riesgo de error.
```
