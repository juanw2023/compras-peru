# Política de privacidad de Compras Perú (borrador)

> Borrador para publicar en `https://market.ori-song.com/privacidad`. Revísalo antes de publicarlo: debe describir lo que el servicio hace de verdad. Fecha de la versión: _por completar al publicar_.

Market Perú (antes Compras Perú) es un servicio que permite a tu asistente de IA (Claude Code, Codex o Gemini CLI) buscar productos en supermercados de Perú, comparar precios, armar un carrito y encargar la compra a un operador humano. El asistente nunca compra ni paga solo.

## Qué datos se envían al servicio

- **Tu sesión de Market**: al conectar, inicias sesión en Market (OAuth) y tu asistente recibe un permiso de acceso; no se pega ninguna clave en el chat.
- **Las búsquedas de productos** que hace tu asistente (por ejemplo, «leche Gloria azul 400 g»).
- **El carrito**: productos, cantidades y precios que eliges.
- **Solo si pides que el operador gestione la compra**: tu autorización expresa y una **referencia** a la dirección de entrega que guardaste en tu cuenta de Market. La dirección no se escribe en el chat. El contacto y la dirección los guardas tú en `https://market.ori-song.com/mi-cuenta`.
- Si usas el cliente local alternativo (stdio), tu clave de suscripción viaja cifrada (HTTPS) solo a `market.ori-song.com`.

## Qué datos NO se envían

- Tus conversaciones con el asistente, tus archivos o tu código.
- Tarjetas, contraseñas de supermercados o datos bancarios: el plugin nunca los pide.

## Para qué se usan

Solo para prestar el servicio: responder búsquedas, guardar el carrito, que el operador cotice, compre y coordine la entrega, y verificar la suscripción. No se venden ni se ceden a terceros, ni se usan para publicidad. Los supermercados reciben únicamente lo necesario para hacer la compra.

## Cuánto tiempo se guardan

- Carritos sin pedido: _por definir_ (propuesta: 30 días).
- Pedidos y sus datos de entrega: _por definir_ (propuesta: el tiempo necesario para la entrega y las obligaciones legales y contables).
- Registros técnicos: _por definir_ (propuesta: 30 días).

## Tus derechos

Puedes pedir acceso, corrección o eliminación de tus datos (Ley N.º 29733 de Protección de Datos Personales del Perú) escribiendo al canal de soporte indicado en `https://market.ori-song.com`. _Por completar: dirección de contacto del responsable del servicio (no personal)._

## Cambios

Si esta política cambia, se publicará la nueva versión en esta misma página con su fecha.
