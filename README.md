# Twiggy Genie

Order food from any AI assistant, over MCP.

Twiggy Genie is built for the AccioJobs / India AI Open challenge (Round 2).
It has three pieces:

1. **Commerce backend** - restaurants, menus, carts, orders, and an
   order-status simulator, seeded from the provided dataset
   (120 restaurants, 3,000 dishes).
2. **MCP server** - a remote Streamable HTTP MCP server with per-user
   bearer-token auth, exposing tools like `search_restaurants`, `get_menu`,
   `add_to_cart`, `preview_order`, `place_order`, `track_order`, and
   `cancel_order`.
3. **Genie** - Twiggy's own web agent that orders through the same MCP
   tools, with visible tool calls and a live cart.

Guardrails (allergens, diet, budget confirmation, ignoring instructions
hidden in restaurant data) are enforced in code, not just in the prompt.
`place_order` requires a valid confirmation ID from `preview_order`.

## Status

- [ ] Commerce API
- [ ] MCP server
- [ ] Genie web agent
- [ ] Guardrails
- [ ] Evals (25+ intents)

## Setup

Coming soon.

## Environment variables

See `.env.example` (coming soon).

## Test logins

Coming soon.

## AI usage log

- 