# Deley Ecuador Legal — Plugin para Claude Code

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![MCP Protocol](https://img.shields.io/badge/MCP-2024--11--05-purple.svg)](https://modelcontextprotocol.io)

Asistente legal AI para **Ecuador** directamente en Claude Code. Búsqueda de normativa, jurisprudencia (Corte Nacional + Corte Constitucional + CNJ), case briefs desde número de juicio, y análisis legal con citaciones verificadas.

**El primer plugin LatAm en el ecosistema Claude for Legal.** Powered by [Deley](https://deley.io).

---

## Para abogados

### Instalación en 60 segundos

1. **Genera tu API key** en https://app.deley.io/cuenta/api-keys
   - Selecciona scopes: `mcp:search`, `mcp:case_brief`, `mcp:articulo`
   - Copia el token (formato `dly_live_*`).

2. **Instala el plugin** desde Claude Code:
   ```
   /plugin marketplace add github:admin-deley/deley-ecuador-legal-plugin
   /plugin install deley-ecuador-legal@deley-ecuador-legal-marketplace
   ```

3. **Configura tu API key** — edita `~/.claude/.mcp.json` y reemplaza `${DELEY_MCP_API_KEY}`:
   ```json
   {
     "mcpServers": {
       "deley-ecuador-legal": {
         "url": "https://mcp.deley.io/mcp",
         "headers": {
           "X-API-Key": "dly_live_TU_TOKEN_AQUI"
         }
       }
     }
   }
   ```

4. **Listo.** Reinicia Claude Code y prueba:
   ```
   /deley-ecuador-legal:case-brief-juicio 17000-2024-12345
   ```

### Skills disponibles

| Comando | Qué hace | Tier |
|---|---|---|
| `/deley-ecuador-legal:case-brief-juicio` | Brief de un juicio del eSATJE en 30s | Pro |
| `/deley-ecuador-legal:demanda-laboral` | Genera demanda laboral con citas a Código del Trabajo | Pro |
| `/deley-ecuador-legal:investigacion-jurisprudencia` | Top 10 sentencias relevantes CN+CC+CNJ | Free |

### Planes y límites

- **Free**: 10 consultas/mes. Suficiente para probar.
- **Pro**: 100 consultas/mes por $50 USD/mes. [Suscribite acá](https://deley.io/billing).

Si excedes el límite, el plugin devuelve un error claro indicando upgrade path.

---

## Para developers (legaltechs / firmas con IT)

### REST API

Los mismos tools están expuestos como REST API M2M:

- `POST https://app.deley.io/api/v1/legal/search` — Búsqueda semantica (artículos + jurisprudencia)
- `POST https://app.deley.io/api/v1/legal/case-brief` — Generar case brief
- `GET https://app.deley.io/api/v1/legal/articulo/{codigo}/{numero}` — Texto completo + URL canónica

Auth: header `X-API-Key: dly_live_*` (HMAC-SHA256 + pepper). Rate limit: 60/min por defecto, configurable.

OpenAPI spec completa: [docs/openapi.yaml](docs/openapi.yaml) (V2).

### Casos de uso B2B

- **Firma con software propio**: integrar normativa ecuatoriana en interfaz interna.
- **Legaltech LatAm**: agregar Ecuador al producto sin licenciar corpus.
- **Universidad**: investigación con corpus oficial actualizado diariamente.

Para acuerdos enterprise (volumen, SLA, `raw_chunks: true` o `system_prompt_override`): admin@deley.io.

---

## Cobertura del corpus

| Fuente | Documentos | Actualización |
|---|---|---|
| Normativa Ecuador (códigos, leyes, reglamentos) | ~50k artículos | Diaria via Registro Oficial |
| Corte Nacional (sentencias) | ~25k | Diaria |
| Corte Constitucional (sentencias + dictámenes) | ~8k | Diaria |
| Precedentes CNJ (resoluciones obligatorias) | ~500 | Cuando se publican |
| Provincial Courts (6 cortes provinciales) | ~6.3M juicios | Diaria |
| Competencia Económica (SCE) | ~340 fichas + 22k chunks | Mensual |
| Banco Central (BCE), SRI, Tratados | ~20k documentos | Mensual |

---

## Privacidad y seguridad

- Tu API key da acceso solo a tu cuenta Deley.
- Las consultas se loguean para auditoría y enforcement de rate limits, pero el texto del query NO se persiste (solo un hash truncado de 16 hex).
- Outputs llevan un watermark forensico invisible (zero-width chars con fingerprint de tu key) — si publicas el corpus extraído, podemos atribuirlo. **Política contra corpus scraping.**
- Daily cap de 500 artículos únicos por usuario — protección contra exfiltración.
- Datos sensibles del juicio (partes, hechos) NO se envían a Anthropic en clear — sólo el contexto pre-procesado y sintetizado.

---

## Contacto

- **Soporte**: admin@deley.io
- **Sales/B2B**: ricardo@deley.io
- **Issues**: https://github.com/admin-deley/deley-ecuador-legal-plugin/issues

---

## License

Apache License 2.0 — ver [LICENSE](LICENSE). Plugin abierto. El backend MCP server (mcp.deley.io) y el corpus son propiedad de FIVES LEGAL S.A.S. (RUC 1793236906001).

---

## Roadmap

- ✅ V0.1 (mayo 2026): 3 skills + MCP server con 4 tools
- 🚧 V0.2: Agents scheduled (monitor jurisprudencia, brief matinal)
- 🚧 V0.3: OAuth 2.1 server (one-click setup, sin manual JSON edit)
- 🚧 V0.4: Tools Tier 3 (revisión contratos, análisis riesgo regulatorio)
- 🚧 V1.0: Submission al directorio oficial `anthropics/claude-for-legal`
