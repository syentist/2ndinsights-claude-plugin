# 2ND INSIGHTS for Claude

Price second-hand luxury handbags and watches from verified sales, inside Claude. Ask what a piece sells for and get the sold range, a suggested window ask, and a cash buyout. The plugin only reads: it cannot change quotes, inventory, or billing.

The plugin lives in [`plugins/2ndinsights`](plugins/2ndinsights); its README has the details.

## Install in Claude Code

```
/plugin marketplace add syentist/2ndinsights-claude-plugin
/plugin install 2ndinsights@2ndinsights
```

Restart Claude Code. The typical sold price works right away with no account. For the other tools, run `/mcp`, choose `2ndinsights`, and sign in to your 2ND INSIGHTS workspace.

## Use in the Claude apps

In claude.ai, Claude Desktop, or mobile, open **Settings → Connectors** and add 2ND INSIGHTS, or add a custom connector with the URL `https://app.2ndinsights.com/mcp`. Setup guide: https://2ndinsights.com/blog/use-2nd-insights-in-claude

## What's inside

| Part | What it does |
|---|---|
| MCP server `2ndinsights` | `https://app.2ndinsights.com/mcp` (Streamable HTTP, OAuth with PKCE, scope `comps:read`) |
| Skill `pricing-desk` | How to price: one piece at a time, ask when several match, "Not enough data" when sales are thin, never an estimate |
| Command `/2ndinsights:price` | Price a piece by name, e.g. `/2ndinsights:price Chanel Classic Flap medium, excellent` |

### Tools

| Tool | Needs a workspace | What it returns |
|---|---|---|
| `get_typical_sold_price` | No | Typical sold price for a handbag or watch by brand, model, size |
| `search_catalog` | Yes | The matching piece, its sold range, suggested ask, and buyout |
| `find_by_photo` | Yes | The same, from a photo |
| `get_price` | Yes | The price of the piece the person chose |
| `compare` | Yes | Two to four pieces side by side |
| `quote_piece` | Yes | A desk reading: window ask, consignor payout, cash buyout |

## Try it

- What is a Chanel Classic Flap, medium, selling for?
- What is this piece worth? Chanel Classic Flap, black caviar, medium.
- Compare a Chanel Classic Flap medium and a Louis Vuitton Neverfull MM side by side.
- For a Chanel Classic Flap medium in excellent condition, what should the window ask and cash buyout be?

## Privacy and support

- Privacy policy: https://2ndinsights.com/privacy
- Terms: https://2ndinsights.com/terms
- Support: https://2ndinsights.com/contact

© Syentist Lab Inc.
