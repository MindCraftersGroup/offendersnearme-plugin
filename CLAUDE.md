# OffendersNearMe Claude plugin

This repo is public: nothing private goes in it.

## Project card

- **Purpose:** the official OffendersNearMe plugin for Claude: connects the client to OffendersNearMe's hosted MCP server and adds one skill on answering safely about registered sex offenders near a US address.
- **Business:** distribution channel for OffendersNearMe; the plugin itself is free.
- **Accounts:** none of its own; Claude plugin marketplace `offendersnearme`.
- **Stack:** JSON manifests and one Markdown skill, no executable code.
- **Repo:** `MindCraftersGroup/offendersnearme-plugin`, production branch `main`.
- **Commands:** none; install check in Claude Code: `/plugin marketplace add MindCraftersGroup/offendersnearme-plugin`, `/plugin install offendersnearme@offendersnearme`, then `/mcp`.
- **Deploy:** pushing `main` publishes it (clients install from GitHub); no CI. The MCP server, `https://api.offendersnear.me/mcp`, ships from the OffendersNearMe repo.
- **Data:** none.
- **Observability:** server-side only.
- **Preview:** none.
- **Traps:** `README.md` is the public listing: its tool, price and privacy claims must match what the server does.

## Must not change

- The safety rules of `skills/offender-check/SKILL.md` and the README: cite the source registry, a pin is a registered address, no screening for employment, housing, credit or insurance, no harassment. The server states the same rules: change both together.

## Checking a change

Reinstall it in Claude Code and ask one question about an address; every tool the skill names exists on the server.
