# Creative Agency Ecosystem — Skills para Claude

Sistema completo de skills estratégicas y operativas para agencias de marketing
y gerencia de marca. 22 skills que cubren el ciclo completo desde estrategia
de marca hasta gestión operativa de clientes y campañas.

---

## Instalación por entorno

### Claude.ai Projects
1. Crear un nuevo Project en claude.ai
2. En **Project Instructions**: pegar el contenido de `CLAUDE.md`
3. En **Project Knowledge**: subir los archivos `.md` de las skills que necesites
   (o conectar este repositorio si tienes acceso a esa función)

### Claude Code
El archivo `CLAUDE.md` en la raíz se carga automáticamente.
```bash
git clone https://github.com/CesarParrales/creative-agency-ecosystem-v1.0.git
cd creative-agency-ecosystem-v1.0
# Claude Code lee CLAUDE.md automáticamente al iniciar sesión en este directorio
```

### Cursor
```bash
git clone https://github.com/CesarParrales/creative-agency-ecosystem-v1.0.git
cd creative-agency-ecosystem-v1.0
cp CLAUDE.md .cursorrules
# Cursor lee .cursorrules en la raíz del proyecto
```

### Windsurf
```bash
git clone https://github.com/CesarParrales/creative-agency-ecosystem-v1.0.git
cd creative-agency-ecosystem-v1.0
cp CLAUDE.md AGENTS.md
# Windsurf lee AGENTS.md en la raíz del proyecto
```

### Otros agentes compatibles con CLAUDE.md / system prompt
Copiar el contenido de `CLAUDE.md` como system prompt o instrucción del agente.
Las skills se referencian por su ruta relativa al directorio raíz.

---

## Estructura del repositorio

```
creative-agency-ecosystem-v1.0/
│
├── CLAUDE.md                    ← Configuración del agente (leer primero)
├── AGENTS.md                    ← Alias para Windsurf (= CLAUDE.md)
├── .cursorrules                 ← Alias para Cursor (= CLAUDE.md)
├── README.md                    ← Este archivo
├── CHANGELOG.md                 ← Historial de versiones
│
├── CADENA ESTRATÉGICA CREATIVA
│   ├── brand-strategy/          → Posicionamiento, plataforma de marca, brief
│   ├── advertising-insight/     → Insight del consumidor, tensión humana
│   ├── neurocreativity/         → Concepto creativo validado neurológicamente
│   ├── full-stack-marketing/    → Estrategia de marketing para cualquier categoría
│   ├── media-planning/          → Plan de medios digital y 360° (v3)
│   ├── creative-production-inventory/ → Inventario de piezas de producción
│   └── frontend-taste/          → Frontend anti-slop (adaptador Taste Skill)
│
├── INTELIGENCIA Y ANÁLISIS
│   ├── market-intelligence/     → Competencia, ICP, SEO, ads, email, UTMs
│   ├── performance-analytics/   → Análisis cross-canal y diagnóstico
│   └── primary-research/        → Investigación primaria de mercado
│
├── GESTIÓN DE AGENCIA Y CLIENTE
│   ├── client-management/       → Relación con el cliente
│   ├── project-ops/             → Coordinación interna del equipo
│   ├── agency-deck/             → Presentaciones ejecutivas
│   └── brand-management/        → Consistencia operativa de marca
│
├── CANALES Y ESPECIALIDADES
│   ├── content-strategy/        → Contenido orgánico de largo plazo
│   ├── pr-management/           → Relaciones públicas y medios
│   ├── influencer-strategy/     → Estrategia completa de influencers
│   └── crm-lifecycle/           → CRM y automatización de marketing
│
├── OPTIMIZACIÓN Y CALIDAD
│   ├── prompt-engineer/         → Optimización de prompts para el ecosistema
│   ├── writing-standards/       → Estándar gramatical transversal
│   ├── deep-verification/       → Verificación de datos y fuentes
│   └── humanizer/               → Calibración de registro y tono
│
└── DESARROLLO (si aplica)
    └── software-engineering-sdlc/ → Ciclo de vida de desarrollo de software
```

---

## Cómo actualizar una skill

Cada skill tiene arquitectura de dos capas:
- `references/` — lógica estable (no cambia con el tiempo)
- `data/` — datos actualizables (benchmarks, specs de plataformas, tendencias)

Para actualizar datos sin tocar la lógica:
```bash
# Solo editar archivos en data/
# Los metadatos de cada archivo de datos incluyen next_update_expected
git add nombre-skill/data/archivo-actualizado.md
git commit -m "feat(media-planning): actualizar datos Ecuador con Mentinno Q2 2026"
git push
```

---

## Cadena de trabajo recomendada

```
brand-strategy → advertising-insight → neurocreativity
→ full-stack-marketing → media-planning → creative-production-inventory
→ frontend-taste (piezas web/UI)
```

Las skills de inteligencia (market-intelligence, performance-analytics,
primary-research) alimentan la cadena en cualquier punto.

Las skills de gestión (client-management, project-ops, agency-deck,
brand-management) operan en paralelo a la cadena creativa.

---

## Versión

v1.1.0 — Agosto 2026
23 skills · Arquitectura de dos capas

Versión anterior: v1.0.0 — Mayo 2026 · 22 skills
