# Market Perú para Codex

Tu agente busca en supermercados de Perú, ve la foto y la ficha exactas de cada producto, compara precios, arma el carrito y pide la gestión al operador de Market. **El operador cotiza; tú apruebas el importe exacto.** El agente nunca compra ni paga solo. Acceso: S/ 10 al mes en https://market.ori-song.com, más una tarifa por pedido gestionado de S/ 5 o el 5 % de la compra, lo que sea mayor.

```sh
codex plugin marketplace add juanw2023/compras-peru
codex plugin add compras-peru@compras-peru-market
codex mcp login compras-peru   # inicia sesión en Market
```

Es un conector remoto: se conecta a `https://market.ori-song.com/mcp` con inicio de sesión de Market (OAuth); no se pega ninguna clave en el chat y no instala nada en tu equipo. Más información: https://market.ori-song.com/conectar y https://github.com/juanw2023/compras-peru

## Alternativa local (stdio) para quien no pueda usar el conector remoto

El cliente local `compras-cliente` (con clave de suscripción en `COMPRAS_PERU_TOKEN`, y lectura de Tottus desde tu propia conexión) sigue publicado. Añade esta entrada a tu propio `.mcp.json` (el paquete ya no la trae):

```json
{"mcpServers":{"compras-peru":{"command":"uvx","args":["--quiet","--from","https://market.ori-song.com/static/descargas/compras_multicomercio-0.4.6-py3-none-any.whl","compras-cliente"],"env":{"COMPRAS_PERU_URL":"https://market.ori-song.com/mcp","COMPRAS_PERU_TOKEN":"<tu clave>"}}}}
```

Requiere [uv](https://docs.astral.sh/uv/).
