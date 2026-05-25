# Contribuir a deley-ecuador-legal-plugin

Este es el plugin oficial de Deley para Claude Code. Cambios externos via PR.

## Tipos de contribución bienvenidos

- **Skills nuevos** (en `skills/<nombre>/SKILL.md`)
- **Fixes en CLAUDE.md** (errores de citación, abreviaciones canónicas faltantes)
- **Reference files nuevos** (códigos no cubiertos, glosarios)
- **Issues** reportando bugs o sugerencias

## Antes de enviar un PR

1. **Voseo check**: si tu PR agrega texto en español, asegúrate de que NO use voseo argentino. Revisa [`references/spanish-neutral.md`](references/spanish-neutral.md).
2. **plugin.json validation**: si modificas skills, actualiza la sección `skills[]` en `.claude-plugin/plugin.json`.
3. **Test local**: instala el plugin en tu Claude Code local y prueba los comandos.

## Skill template

Cada skill nuevo va en `skills/<nombre>/SKILL.md` con este frontmatter:

```yaml
---
name: nombre-skill
description: Una oración descriptiva. Máximo 300 caracteres. Explica qué hace y para qué tipo de caso es útil.
argument-hint: <args esperados>
user-invocable: true
---
```

Después en el body:
- Sección "Cómo invocarlo" con ejemplo.
- Sección "Qué hace" técnica (qué tools llama).
- Sección "Output esperado" con ejemplo markdown.
- Sección "Pre-requisitos" (scopes, plan, datos).
- Sección "Limitaciones" si aplica.

## Filosofía

- **Ecuador-only.** No mezclamos jurisdicciones.
- **Español neutro.** Sin voseo.
- **Citas verificadas.** El plugin debe usar los tools (no inventar artículos/sentencias).
- **Concise.** Output útil para abogado profesional, no verbose para entretener.

## Issues

- Reportar bugs: https://github.com/admin-deley/deley-ecuador-legal-plugin/issues
- Sugerir skill nuevo: abrir issue con label `skill-request`.
- Reportar voseo en outputs de Claude: label `bug:voseo`, prioridad alta.

## License

Tu PR se contribuye bajo Apache License 2.0 (ver [LICENSE](LICENSE)).
