---
name: demanda-laboral
description: Genera el borrador de una demanda laboral ecuatoriana siguiendo el Código del Trabajo. Cita artículos relevantes (despido intempestivo, indemnizaciones, jornadas, etc.) y produce texto ready-to-file. Para casos típicos: despido intempestivo, falta de pago, pensiones jubilares, decimotercera/decimocuarta, vacaciones no gozadas.
argument-hint: [breve descripción del caso]
user-invocable: true
---

# Generar demanda laboral

Skill para abogados laboralistas en Ecuador. Pide describir el caso en lenguaje natural y produce un borrador de demanda con citas a artículos del Código del Trabajo + jurisprudencia relevante.

## Cómo invocarlo

```
/deley-ecuador-legal:demanda-laboral Despido intempestivo de un trabajador con 5 años de antigüedad, último salario USD 800
```

## Qué hace

1. Llama al tool MCP `deley_buscar_normativa` para identificar artículos relevantes (Código del Trabajo + Constitución).
2. Llama al tool `deley_buscar_jurisprudencia` para encontrar precedentes alineados.
3. Compone el borrador en formato escrito legal ecuatoriano:
   - Encabezado (juzgado, partes, materia)
   - Hechos
   - Fundamentos de derecho (con citas inline)
   - Pretensiones
   - Anexos sugeridos

## Pre-requisitos

- API key con scopes `mcp:search` (Tier 1) + opcionalmente Tier 2 si querés que Claude redacte directamente.
- Especificar:
  - Tipo de causa (despido intempestivo, falta de pago, etc.)
  - Datos del trabajador (años de antigüedad, salario)
  - Datos del empleador (RUC, nombre)
  - Reclamos específicos

## Output esperado

Bloques markdown que el usuario puede copiar a Word o usar con `/deley-ecuador-legal:docx-export` (V2).

## Importante

**Borrador, NO documento final.** Un abogado debe revisar:
- Cálculos exactos de indemnizaciones (usar simulador en deley.io)
- Datos personales y fechas
- Adaptación al juzgado específico
- Pruebas documentales que respalden los hechos

Cada output viene con un pill **BORRADOR** explícito.

## Lenguaje

- **Español neutro Ecuador** — NO voseo argentino ("tenés", "describí"). Sí: "tienes", "describe", "indemnización".
- Tono formal-jurídico apropiado para juzgado ecuatoriano.
