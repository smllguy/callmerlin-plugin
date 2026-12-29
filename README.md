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

## Marketplace listing (draft)

See `marketplace.json` for the proposed entry in `xai-org/plugin-marketplace`.
