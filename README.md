# QuickPay MCP server

Remote [Model Context Protocol](https://modelcontextprotocol.io) server for **QuickPay**, a payment platform in Venezuela. It lets your AI assistant (Claude, ChatGPT, Claude Code, Cursor or any MCP client) create and check payment links, transactions, settlements and stats for your QuickPay merchant account, in your own words.

**It never moves money.** Your AI cannot send, pay, transfer or refund money, and cannot see your bank balance. Creating a payment link does not charge anyone: money moves only when your customer pays the link.

This repository holds no server code. The server is hosted by QuickPay:

```text
https://mcp.pagaconquickpay.com/mcp
```

- Transport: Streamable HTTP
- Auth: OAuth (you sign in with your merchant email and authorize). No API key to copy.
- Test mode by default: test links never charge real money. Production requires an approved merchant account.

Full documentation (Spanish): https://docs.pagaconquickpay.com/developers/mcp

## Connect

**Claude**: open [QuickPay in the Claude connectors directory](https://claude.ai/directory/quickpay), or add a custom connector with the URL above.

**ChatGPT**: Settings › Connectors › create a connector with the URL above and OAuth authentication (custom connectors depend on your ChatGPT plan).

**Claude Code**

```bash
claude mcp add --transport http quickpay https://mcp.pagaconquickpay.com/mcp
```

Then run `/mcp`, choose `quickpay` and authenticate.

**Cursor** (`~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "quickpay": { "url": "https://mcp.pagaconquickpay.com/mcp" }
  }
}
```

## What your AI can do

- Payment links: create, list, view, cancel; batches of up to 500 links; simulate results in test mode.
- Check whether a payment is confirmed, verify a receipt code, list transactions and settlements.
- Collection stats, banks your customers can pay from, your connection and mode.
- Webhooks and API keys: view only (test keys can be created in test mode).
- Restaurants: kitchen orders and board.
- Production only, read-only: subscriptions, customers, delinquency, plans and products.
- Search and read the official QuickPay documentation (`buscar_documentacion`, `leer_guia`).

### Integration tools (new)

| Tool | What it does | Test | Production |
|---|---|---|---|
| `guia_integracion` | The step-by-step script to integrate QuickPay into your system in test mode, with the guide for each step. Same content as the `integrar_quickpay` prompt. | Yes | Yes |
| `verificar_integracion` | Reviews your **test** traffic of the last days (14 by default, up to 30) and returns a checklist with `ok`, `falta` or `no_medible` and how to fix each item. Read-only. | Yes | No |
| `enviar_webhook_prueba` | Sends one signed test notification, marked `"mode": "test"`, to a webhook you registered: `link.pagado` or `transaccion.rechazada`. Up to 10 per hour. | Yes | No |
| `pedir_ayuda_humana` | Registers a case with its number (`IA-XXXXXXXX`) and returns a link to QuickPay's WhatsApp support with the case already written, so the person writes to us. Up to 3 per day. | Yes | Yes |

Webhooks: your AI only views them. Registering, changing or deleting them is done in the merchant portal › Integraciones; the only thing it does with them, and only in test mode, is send a test notification. A test notification carries `data.mode: "test"`: your server must **not** deliver goods for it.

Every tool carries the standard MCP hints (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so your AI asks before anything that cannot be undone.

## Integrate QuickPay with your AI

With a **test mode** connection, your AI can integrate QuickPay into your system: it reads the documentation, creates a test key, a payment link and a simulated payment, helps you write the webhook receiver and checks what can be measured from QuickPay with a checklist. **None of this moves money.**

Once QuickPay is connected, paste this text to your AI (it is in Spanish, the same text you can copy from the portal in Integraciones › Conecta tu IA › **Integra con tu IA**):

```text
Ya conecté QuickPay (https://mcp.pagaconquickpay.com/mcp). Llama a la herramienta guia_integracion y sigue su guion para integrar QuickPay en mi sistema, en modo prueba: pregúntame en qué lenguaje o plataforma está hecho y escribe el código en ese lenguaje. Apóyate en la documentación de QuickPay y, si algo no está ahí, dímelo en vez de inventarlo.
```

In Claude Code you can also launch the `integrar_quickpay` prompt yourself by typing `/` and choosing it.

Going to production is done by you in the portal: you activate real payments and create your production key. Your AI does not create production keys and does not charge real money. Details: https://docs.pagaconquickpay.com/developers/mcp#integrar-quickpay-con-tu-ia

## Example prompts

- "Cobra Bs 1.500 por el pedido 1024" (charge Bs 1,500 for order 1024)
- "¿Qué cobros tengo pendientes?" (which payments are pending?)
- "¿Ya pagaron el pedido 1024?" (was order 1024 paid?)
- "Integra QuickPay en mi tienda en PHP" (integrate QuickPay into my PHP store) → `guia_integracion` and the test tools
- "¿Cómo va mi integración?" (how is my integration going?) → `verificar_integracion`
- "Mándale un aviso de rechazo de prueba a mi webhook" (send a test rejection notification to my webhook) → `enviar_webhook_prueba`
- "No me sale, pídele ayuda a alguien de QuickPay" (it doesn't work, ask someone at QuickPay for help) → `pedir_ayuda_humana`

## Español

Servidor MCP remoto de QuickPay: tu IA crea y consulta tus enlaces de cobro, transacciones, liquidaciones y estadísticas. **No mueve dinero.** Se conecta con la dirección `https://mcp.pagaconquickpay.com/mcp` entrando con el correo de tu comercio. Guía completa: https://docs.pagaconquickpay.com/developers/mcp

### Integrar QuickPay con tu IA

Con una conexión en **modo prueba**, tu IA puede integrar QuickPay en tu sistema: lee la documentación, crea una llave de prueba, un enlace y un cobro simulado, te ayuda a escribir el receptor del webhook y revisa con una lista de chequeo lo que se puede medir desde QuickPay. **Nada de esto mueve dinero.**

| Herramienta | Qué hace | Prueba | Producción |
|---|---|---|---|
| `guia_integracion` | El guion para integrar QuickPay en tu sistema en modo prueba, paso a paso, con la guía que corresponde a cada paso. Es el mismo contenido del prompt `integrar_quickpay`. | Sí | Sí |
| `verificar_integracion` | Revisa tu tráfico de **prueba** de los últimos días (14 por omisión, hasta 30) y devuelve una lista de chequeo con `ok`, `falta` o `no_medible` y cómo arreglar cada punto. Sólo lee. | Sí | No |
| `enviar_webhook_prueba` | Manda un aviso de prueba firmado, marcado con `"mode": "test"`, al webhook que registraste: `link.pagado` o `transaccion.rechazada`. Hasta 10 por hora. | Sí | No |
| `pedir_ayuda_humana` | Registra un caso con su número (`IA-XXXXXXXX`) y da un enlace al WhatsApp de soporte con el caso escrito, para que la persona escriba. Hasta 3 por día. | Sí | Sí |

Si ya tiene QuickPay conectado, pégale este texto (también lo copias del portal, en Integraciones › Conecta tu IA › **Integra con tu IA**):

```text
Ya conecté QuickPay (https://mcp.pagaconquickpay.com/mcp). Llama a la herramienta guia_integracion y sigue su guion para integrar QuickPay en mi sistema, en modo prueba: pregúntame en qué lenguaje o plataforma está hecho y escribe el código en ese lenguaje. Apóyate en la documentación de QuickPay y, si algo no está ahí, dímelo en vez de inventarlo.
```

**Pasar a producción lo haces tú** en el portal: activas los cobros reales y creas tu llave de producción en Integraciones. Tu IA no crea llaves de producción ni cobra de verdad.

## Support

- Docs: https://docs.pagaconquickpay.com
- Website: https://pagaconquickpay.com

The contents of this repository (docs and manifest) are under the MIT license. The hosted QuickPay service is governed by QuickPay's terms: https://pagaconquickpay.com/terminos/
