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

Every tool carries the standard MCP hints (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`) so your AI asks before anything that cannot be undone.

## Example prompts

- "Cobra Bs 1.500 por el pedido 1024" (charge Bs 1,500 for order 1024)
- "¿Qué cobros tengo pendientes?" (which payments are pending?)
- "¿Ya pagaron el pedido 1024?" (was order 1024 paid?)

## Español

Servidor MCP remoto de QuickPay: tu IA crea y consulta tus enlaces de cobro, transacciones, liquidaciones y estadísticas. **No mueve dinero.** Se conecta con la dirección `https://mcp.pagaconquickpay.com/mcp` entrando con el correo de tu comercio. Guía completa: https://docs.pagaconquickpay.com/developers/mcp

## Support

- Docs: https://docs.pagaconquickpay.com
- Website: https://pagaconquickpay.com

The contents of this repository (docs and manifest) are under the MIT license. The hosted QuickPay service is governed by QuickPay's terms: https://pagaconquickpay.com/terminos/
