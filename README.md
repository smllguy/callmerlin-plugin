# CallMerlin Grok Plugin

Remote MCP plugin for CallMerlin: recent calls, cases, cash-in, SEPA, approvals, workflows and phone missions under PIN rights.

## Requirements

- CallMerlin account with a PIN-bound API key (`cmk_live_...`)
- Env: `CALLMERLIN_API_KEY`
- MCP endpoint: `https://mcp.callmerlin.app`

## Install (local / review)

Point Grok / Cursor at this folder as a plugin root. The `.mcp.json` injects the Bearer header from `CALLMERLIN_API_KEY`.

Do **not** paste the API key into chat.

## Docs

- Product: https://callmerlin.app
- API / MCP: https://docs.callmerlin.app/en/docs/api

## Network endpoints

| Endpoint | Purpose | Auth |
|---|---|---|
| `https://mcp.callmerlin.app` | Remote MCP (Streamable HTTP) | Bearer `cmk_live_*` |

No other outbound network from this plugin. Credentials stay in env `CALLMERLIN_API_KEY` (never in chat).

## Marketplace listing (draft)

See `marketplace.json` for the proposed entry in `xai-org/plugin-marketplace`.
Pinned commit: `252befa273b6dee4ff27f96ed7efbc44e28d77eb`.
