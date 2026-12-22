# AgentPay plugin for Claude

Developer primitives for AI agents on `https://api.agentpay.global`: wallet funding, controlled virtual cards with hard spend caps, card spend status, store login handoffs, email notifications, and account events.

This plugin ships one skill (`skills/agentpay/SKILL.md`). It teaches Claude the live AgentPay developer primitives, whole-cent USD limits, idempotency rules, and safety boundaries.

## What it runs and where data goes

- The plugin runs nothing on your computer. It contains Markdown, JSON, and two PNG images.
- The skill describes one service, the AgentPay API at `https://api.agentpay.global` (OpenAPI contract at `https://api.agentpay.global/openapi.json`).
- The plugin stores nothing. Your AgentPay account history lives in the console at https://app.agentpay.global.
- MCP tools never expose card PAN or CVV reveal (`POST /v1/cards/reveal`). Keep raw card credentials strictly out of models, logs, and chat.

## Install

From Anthropic's directory on claude.ai, or in Claude Code:

```sh
claude plugin marketplace add Kato-Official/agentpay-plugin
claude plugin install agentpay@agentpay
```

Create an API key at https://app.agentpay.global.

## MCP setup (optional)

To use the 19 AgentPay tools in Claude Code, install Node.js 18 or later. Configure the host to supply `AGENTPAY_API_KEY` from its secret store when starting Claude Code. Keep the key out of command history.

```sh
claude mcp add --transport stdio agentpay -- npx -y @agentpay-global/mcp@0.4.0
```

The optional server runs locally and makes HTTPS requests to AgentPay. Check the tool list and use `get_me` before any write.

## Links

[Website](https://agentpay.global) | [Docs](https://agentpay.global/docs) | [OpenAPI](https://api.agentpay.global/openapi.json) | [Privacy](https://agentpay.global/legal/privacy.html) | [Terms](https://agentpay.global/legal/terms.html) | [Support](https://agentpay.global/contact.html). Find the MCP configuration and tool schemas in [Kato-Official/agentpay-skills](https://github.com/Kato-Official/agentpay-skills).

MIT License, AgentPay AI Inc.
