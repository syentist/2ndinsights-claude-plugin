# 2ND INSIGHTS

Price second-hand luxury handbags and watches from verified sales, inside Claude. Ask what a piece sells for and get the sold range, a suggested window ask, and a cash buyout. When the sold sample is thin, the answer is "Not enough data", never an estimate. Every figure is a market reading, not an offer and not an authenticity check.

The plugin only reads. It cannot change quotes, inventory, billing, or listings.

## What's inside

- **MCP server `2ndinsights`** at `https://app.2ndinsights.com/mcp` (Streamable HTTP). Sign-in uses OAuth with PKCE and the read-only `comps:read` scope.
- **Skill `pricing-desk`**: how Claude prices a piece. One piece at a time, ask which piece when several match, never blend prices, say "Not enough data" when sales are thin.
- **Command `/2ndinsights:price`**: price a piece by name, for example `/2ndinsights:price Chanel Classic Flap medium, excellent`.

The plugin has no hooks, no local code, and no other servers.

## Tools

| Tool | Needs a workspace | What it returns |
|---|---|---|
| `get_typical_sold_price` | No | Typical sold price for a handbag or watch by brand, model, and size |
| `search_catalog` | Yes | The matching piece, its sold range, suggested ask, and buyout |
| `find_by_photo` | Yes | The same, from a photo |
| `get_price` | Yes | The price of the piece the person chose |
| `compare` | Yes | Two to four pieces side by side |
| `quote_piece` | Yes | A desk reading: window ask, consignor payout, cash buyout |

## Install

In Claude Code:

```
/plugin install 2ndinsights --marketplace syentist/2ndinsights-claude-plugin
```

On older Claude Code versions, run `/plugin marketplace add syentist/2ndinsights-claude-plugin`, then `/plugin install 2ndinsights@2ndinsights`.

## Setup

The typical sold price works right away with no account. For the other tools you need a 2ND INSIGHTS workspace; start a trial at https://app.2ndinsights.com. In Claude Code, run `/mcp`, choose `2ndinsights`, and sign in. In the Claude apps, connect it under Settings, then Connectors. Full guide: https://2ndinsights.com/blog/use-2nd-insights-in-claude

## Try it

- What is a Chanel Classic Flap, medium, selling for?
- What is this piece worth? Chanel Classic Flap, black caviar, medium.
- Compare a Chanel Classic Flap medium and a Louis Vuitton Neverfull MM side by side.
- For a Chanel Classic Flap medium in excellent condition, what should the window ask and cash buyout be?

## Data

The plugin sends only what a tool needs to 2ND INSIGHTS at `app.2ndinsights.com`: the pricing question (brand, model, size, condition, and similar details) and, when you choose to send one, a photo of the piece. It sends nothing anywhere else and stores nothing on your computer. 2ND INSIGHTS keeps and handles that data as its privacy policy describes: https://2ndinsights.com/privacy

## Support

- Contact: https://2ndinsights.com/contact
- Terms: https://2ndinsights.com/terms

© Syentist Lab Inc.
