# Módulo 03 · Ecuador y Mercados Andinos — CAPA DE LÓGICA

## ⚠️ Este archivo es un stub de enrutamiento (v2)

Los datos de Ecuador y mercados andinos se encuentran en:
  → data/ecuador-andean.md

Fuente primaria: Mentinno — Estado Digital Ecuador (trimestral)
Referencia: mentinno.com/informesdigitalesecuador
Actualización esperada: cada 3 meses (marzo, junio, septiembre, diciembre)

---

## Lógica de aplicación para Ecuador

### Cuándo usar datos de Mentinno vs. datos propios del cliente
Si el cliente tiene datos de campañas anteriores en Ecuador (Tier 1):
  → Usar los CPMs reales del cliente para ese canal y categoría específica.
  → Los benchmarks de Mentinno/DataReportal son el piso, no el techo.

Si hay un estudio sectorial disponible (Tier 2):
  → Reemplaza los datos de Mentinno para ese sector y audiencia.

Si no hay Tier 1 ni Tier 2:
  → Usar data/ecuador-andean.md con la segmentación por NSE.

### Regla crítica de segmentación NSE en Ecuador
Los datos de Ecuador NO son homogéneos. Aplicar siempre la tabla de NSE:
  NSE A/B: Instagram + YouTube + LinkedIn + Spotify + OOH premium
  NSE C:   TikTok + YouTube + Facebook + Instagram
  NSE D/E: Facebook + TikTok + YouTube + TV abierta

Una recomendación de medios para "Ecuador en general" sin segmentar por NSE
es equivalente a no conocer el mercado.

### Señal de datos desactualizados en Ecuador
Mentinno publica trimestralmente. Verificar en data/ecuador-andean.md el
campo `next_update_expected`. Si ya pasó esa fecha:
  → Alertar al usuario que los datos pueden no reflejar la situación actual.
  → Recomendar consultar mentinno.com/informesdigitalesecuador para datos frescos.
  → Usar los datos existentes solo como referencia tendencial (Tier 4).

### Diferencias andinas que siempre importan
Ver data/ecuador-andean.md sección "Colombia, Perú, Bolivia".
Nunca usar datos de Ecuador para estimar comportamiento en Colombia o viceversa.
La radio en Colombia tiene peso estratégico que no existe en Ecuador.
La fragmentación de mercado en Colombia (Bogotá ≠ Medellín) no tiene equivalente.

