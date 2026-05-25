---
name: investigacion-jurisprudencia
description: Busca jurisprudencia ecuatoriana relevante (Corte Nacional, Corte Constitucional, precedentes CNJ obligatorios) sobre un tema legal. Devuelve top 5-10 sentencias con número, fecha, partes, sumilla y relevance score. Reemplaza la búsqueda manual en lex-wisdom o tomos físicos.
argument-hint: <tema o pregunta legal>
user-invocable: true
---

# Búsqueda de jurisprudencia ecuatoriana

Skill para encontrar precedentes relevantes en las cortes ecuatorianas sin pasar horas en bibliotecas o portales con buscadores anticuados.

## Cómo invocarlo

```
/deley-ecuador-legal:investigacion-jurisprudencia despido intempestivo trabajador con contrato a plazo fijo
```

O:

```
/deley-ecuador-legal:investigacion-jurisprudencia ¿La Corte Constitucional ha dicho algo sobre derecho a la huelga en sector salud?
```

## Qué hace

1. Llama al tool MCP `deley_buscar_jurisprudencia` con la consulta.
2. El servidor busca en paralelo:
   - **Corte Nacional de Justicia** (sentencias)
   - **Corte Constitucional** (sentencias + dictámenes)
   - **Precedentes CNJ obligatorios** (resoluciones)
   - **Cortes Provinciales** (vía Discovery Engine)
3. Reranking semantic con Vertex AI ranking API.
4. Devuelve top 10 con relevance score.

## Pre-requisitos

- API key con scope `mcp:search` (Tier 1, incluido en Plan Free).

## Output esperado

```markdown
10 sentencias relevantes:

1. **Corte Nacional 09353-2023-00256** (15-mar-2024)
   Despido intempestivo en contrato a plazo fijo — interpretación de Art. 188 CT.
   Score: 0.87

2. **Corte Constitucional 0123-22-IN/24** (10-jun-2024)
   Inconstitucionalidad parcial del Art. 169 CT respecto a terminación anticipada...
   Score: 0.82

...
```

## Casos de uso

- Antes de redactar una demanda: validar que hay base jurisprudencial.
- Antes de contestar: encontrar precedentes a favor.
- Para un escrito de casación: identificar la doctrina vigente del Pleno.
- Para una consulta a cliente: dar respuesta basada en precedente, no opinión.

## Tip

Si la consulta es muy genérica ("derecho laboral"), el sistema devolverá resultados dispersos. Para resultados afilados, sé específico:
- ✅ "Despido intempestivo de trabajadora en estado de embarazo"
- ❌ "Despido"

## Limites

- Plan Free: 10 búsquedas/mes
- Plan Pro: 100/mes
- Cada call cuenta 1 unidad sin importar cuántos resultados devuelve.
