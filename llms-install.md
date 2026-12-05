# Installing the QuickPay MCP server (for AI agents)

QuickPay is a **remote** MCP server. There is nothing to clone, build or run locally.

1. Add a remote MCP server named `quickpay`:
   - URL: `https://mcp.pagaconquickpay.com/mcp`
   - Transport: Streamable HTTP
   - No API key and no environment variables.
2. On first use the client opens a browser page from QuickPay. The user enters their QuickPay merchant email, opens the sign-in link sent to that email in the same browser, chooses test or production mode and authorizes.
3. Call the `mi_conexion` tool to confirm which merchant and mode are connected.

Example configuration for clients that use a JSON file:

```json
{
  "mcpServers": {
    "quickpay": { "type": "streamableHttp", "url": "https://mcp.pagaconquickpay.com/mcp" }
  }
}
```

Notes for the agent:
- Test mode is the default; test payment links never charge real money.
- The server cannot send, pay, transfer or refund money.
- Documentation: https://docs.pagaconquickpay.com/developers/mcp
