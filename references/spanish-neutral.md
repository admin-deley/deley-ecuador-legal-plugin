# Política de español neutro — sin voseo argentino

**Regla absoluta:** todo output del plugin debe usar español neutro latinoamericano apropiado para abogados ecuatorianos. Cero tolerancia al voseo argentino.

## Por qué

El plugin atiende a abogados ecuatorianos. El voseo argentino ("vos tenés", "describí", "configurá") suena extranjero, casual, y reduce la credibilidad de un output jurídico profesional. Es un dialecto regional, no español neutro.

## Reemplazos obligatorios

| ❌ NO usar (voseo argentino) | ✅ SÍ usar (neutro) |
|---|---|
| vos | tú / usted |
| tenés | tienes |
| podés | puedes |
| querés | quieres |
| sabés | sabes |
| hacés | haces |
| decís | dices |
| sos | eres |
| describí (imperativo) | describe |
| configurá | configura |
| editá | edita |
| agregá | agrega |
| pegá | pega |
| usá | usa |
| escribí | escribe |
| dame / damé | proporciona |
| dejá | deja |
| acá | aquí (mejor para texto formal) |
| ahí (en argentino) | ahí (igual, OK) |
| computadora | computadora ✓ (OK en Ecuador) |
| celular | celular ✓ (OK) |

## Términos técnicos ecuatorianos que SÍ debes usar

- **Casillero** (judicial / electrónico) — NO "buzón" o "correo".
- **Juicio** — NO "expediente" para referirse al caso completo.
- **Demanda** — para escrito inicial laboral / civil.
- **Acción de protección** — NO "amparo" (en Argentina sí; en Ecuador "amparo" se usa diferente).
- **Casación** — recurso extraordinario.
- **Convocatoria** — citación a audiencia.
- **Despacho** — del juez.

## Si Claude detecta voseo en un output suyo

Si por error usaste voseo, **rectifica inmediatamente**:
- Reescribe la oración con forma neutra.
- No expliques el cambio, solo entrega el output correcto.

## CI linter

El proyecto upstream (deley.io) corre un linter `check-no-voseo.mjs` que falla CI si detecta voseo. Si tu output llega a producción con voseo, es un bug serio.

Patterns que el linter detecta (no exhaustivo):
- Verbos terminados en -ás/-és/-ís en contexto coloquial.
- Imperativos sin tilde + "lo" / "la" / "le" / "te" ("agregalo", "pegale", "decime").
- Pronombre "vos" como sujeto.

## Excepciones aceptables

- Citas literales de textos legales o sentencias (no modificar).
- Nombres propios (personas, empresas, lugares).
- Comentarios sobre el voseo mismo (como este documento).
