# Market Perú — plugins para agentes

Tu agente de IA (Claude Code, Codex o Gemini CLI) busca en supermercados de Perú, te muestra la foto y la ficha exactas de cada producto, compara precios entre cadenas, arma el carrito y encarga la compra. **El operador compra, paga y coordina la entrega por ti**: el agente nunca compra ni paga solo, y tú no necesitas cuenta en ningún supermercado.

- Suscripción: **S/ 10 por 30 días** en https://market.ori-song.com (pagas con Yape; la clave aparece al confirmar el pago).
- Por cada pedido que el operador gestiona: tarifa de servicio de **S/ 5 o el 5 % de la compra, lo que sea mayor**, desglosada en la cotización.
- Conector remoto con inicio de sesión de Market (OAuth); no requiere instalar nada más.

## Instalar

| Agente | Comandos |
|---|---|
| Claude Code | `claude plugin marketplace add juanw2023/compras-peru` y `claude plugin install compras-peru@compras-peru-market` (luego `/mcp` para iniciar sesión en Market) |
| Codex | `codex plugin marketplace add juanw2023/compras-peru` y `codex plugin add compras-peru@compras-peru-market`; luego `codex mcp login compras-peru` |
| Gemini CLI | `gemini extensions install https://github.com/juanw2023/compras-peru` (inicia sesión en Market al primer uso) |

## Cómo funciona

1. Pídele a tu agente lo que necesitas («2 leches Gloria azul y 1 kg de arroz Costeño, lo más barato»).
2. El agente compara, te enseña la foto y la ficha y arma el carrito; tú confirmas.
3. Con tu sí, el agente encarga el pedido: el operador lo recibe al instante, lo cotiza (compra + tarifa de servicio) y tú aceptas el total exacto.
4. El operador compra y coordina la entrega; el pedido pasa a «completado».

Instalar no crea cuentas, no cobra y no compra nada. El conector remoto envía las búsquedas, los carritos y los pedidos a https://market.ori-song.com/mcp con tu sesión de Market. El servidor MCP y la web no viven en este repositorio: aquí solo está el empaquetado para cada agente.

## Alternativa local (stdio) para quien no pueda usar el conector remoto

El cliente local `compras-cliente` (con clave de suscripción en `COMPRAS_PERU_TOKEN`, y lectura de Tottus desde tu propia conexión) sigue publicado. Añade esta entrada a tu propio `.mcp.json` (el paquete ya no la trae):

```json
{"mcpServers":{"compras-peru":{"command":"uvx","args":["--quiet","--from","https://market.ori-song.com/static/descargas/compras_multicomercio-0.4.6-py3-none-any.whl","compras-cliente"],"env":{"COMPRAS_PERU_URL":"https://market.ori-song.com/mcp","COMPRAS_PERU_TOKEN":"<tu clave>"}}}}
```

Requiere [uv](https://docs.astral.sh/uv/).

---

Para quien mantiene el repo: `python scripts/validar.py` comprueba el paquete y `python -m unittest discover -s tests` ejecuta las pruebas. Cómo enviarlo a los directorios oficiales: [docs/PUBLICAR.md](docs/PUBLICAR.md). Política de privacidad (borrador): [docs/privacidad.md](docs/privacidad.md). Historial: [CHANGELOG.md](CHANGELOG.md).
