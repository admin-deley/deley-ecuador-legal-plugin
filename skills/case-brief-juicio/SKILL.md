---
name: case-brief-juicio
description: Generar un brief estructurado de un juicio ecuatoriano a partir de su número (eSATJE). Devuelve partes, materia, último estado procesal, citas a precedentes, y siguientes pasos sugeridos. Útil cuando un abogado recibe un caso nuevo y necesita contexto rápido sin navegar eSATJE (10+ clicks). Tiempo objetivo < 30 segundos. Requiere que el juicio esté en el casillero judicial del usuario en deley.io.
argument-hint: <numero_juicio>
user-invocable: true
---

# Case brief desde número de juicio

Este skill es el flagship de Deley Ecuador Legal: convierte un número de juicio en un brief estructurado en ~30 segundos. Elimina la fricción de navegar eSATJE (Sistema Único de Trámite Judicial) para entender un caso nuevo.

## Cómo invocarlo

```
/deley-ecuador-legal:case-brief-juicio 17000-2024-12345
```

## Qué hace

1. Llama al tool MCP `deley_obtener_case_brief` con el número del juicio.
2. El servidor de Deley:
   - Lee las actuaciones del casillero judicial del usuario.
   - Procesa con Claude Sonnet 4.6 para sintetizar:
     - Partes (actor, demandado, abogados)
     - Materia y juzgado
     - Último estado procesal (qué pasó la última vez)
     - Precedentes relevantes citados
     - Siguientes pasos sugeridos
3. Devuelve markdown estructurado.

## Pre-requisitos

- API key con scope `mcp:case_brief` activo (genera en https://deley.io/cuenta/api-keys).
- El juicio debe estar en tu casillero judicial. Si no, agrégalo desde https://app.deley.io/casilleros/judicial y vuelve a intentar.
- Plan Pro (esto es Tier 2, usa Sonnet 4.6).

## Output esperado

```markdown
# Brief — Juicio 17000-2024-12345

**Partes:** Juan Pérez vs. Empresa XYZ S.A.
**Materia:** Laboral — Despido intempestivo
**Estado actual:** Causa abierta, audiencia preliminar pendiente.
**Última actuación:** Auto de calificación de la demanda, 12-may-2026.

## Resumen
El actor demanda por despido intempestivo y reclama indemnización por...

## Precedentes citados
- Resolución 015-2014-CNJ — Doctrina de la Corte Nacional sobre cálculo de indemnizaciones.
- Sentencia 09353-2023-00256 — Caso similar resuelto a favor del trabajador.

## Siguientes pasos sugeridos
- Preparar contestación con prueba documental antes del 25-may-2026.
- Considerar mediación previa a la audiencia.
```

## Casos de uso típicos

- Abogado de planta que recibe 5 juicios nuevos por semana y necesita 30 segundos por uno para decidir prioridad.
- Socio que revisa la carga de casos del equipo y necesita resumen ejecutivo.
- Cliente corporativo que pregunta "¿en qué quedó el caso XYZ?" y necesitas responder con un brief.

## Limitaciones V1

- Solo juicios en eSATJE Ecuador (CN + Cortes Provinciales).
- Casos del usuario únicamente (no acceso a juicios de terceros sin consentimiento).
- No genera escritos — para eso usa `/deley-ecuador-legal:demanda-laboral` o solicita help al asistente.

## Limites de uso

- Plan Free: 10 case briefs/mes
- Plan Pro: 100 case briefs/mes ($50/mes)
- Si excedes el límite, recibirás un error `budget_exceeded`.
