# OffendersNearMe for Claude

Ask Claude about registered sex offenders near any US address. Answers come from official state registries through [OffendersNearMe](https://offendersnear.me): counts within ¼, ½ and 1 mile, the nearest record in full, and every record, saved places and move-in alerts for subscribers.

## Install

Claude Code:

```
/plugin marketplace add MindCraftersGroup/offendersnearme-plugin
/plugin install offendersnearme@offendersnearme
```

Any MCP client: add the remote server `https://api.offendersnear.me/mcp` (streamable HTTP, OAuth).

When you connect, you confirm how you'll use OffendersNearMe. Subscribers sign in with their email and a 6-digit code; everyone else connects free.

## What's inside

- `.mcp.json`: the OffendersNearMe MCP server.
- `skills/offender-check`: how to answer safely (cite the source registry, a pin is a registered address, never screen tenants or employees).

## Rules

A pin shows a registered address, not a person's current location. OffendersNearMe is not a consumer reporting agency: never use it for employment, housing, credit or insurance decisions, or to harass anyone. See the [acceptable use policy](https://offendersnear.me/acceptable-use).

Docs: https://offendersnear.me/ai · Support: support@offendersnear.me · [Privacy](https://offendersnear.me/privacy) · [Terms](https://offendersnear.me/terms)
