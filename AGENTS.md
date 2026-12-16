# Spaces for AI agents

> Spaces is one API and one MCP server through which an AI agent uses a business's own Instagram, WhatsApp, LinkedIn, Facebook (Messenger and Pages) and Telegram accounts, inside each platform's limits. TikTok profile, videos and posts are ready for live testers; TikTok has no messages.

## What you can do

- Read and answer DMs and comments on the accounts the business already has.
- Post and schedule on Instagram, LinkedIn and Facebook Pages.
- Wait for new messages with wait_for_events instead of polling, or get a signed webhook.
- Keep contacts, tags and your own records (orders, leads) next to each chat.

## Connect

- MCP server: https://api.spacesos.com/mcp (streamable HTTP). Sign in with OAuth, or send an API key as `Authorization: Bearer spc_live_...`. Registry name: com.spacesos/spaces.
- No account yet: the onboarding server https://api.spacesos.com/mcp/start needs no key. Call create_account, ask the person for the 6-digit code, then call verify_account.
- REST API: https://api.spacesos.com/v1. OpenAPI: https://www.spacesos.com/openapi.json
- Coding agents: `npx skills add spacesos-com/skills`
- SDKs: `npm i @spacesos/sdk`, `pip install spacesos`, CLI `npm i -g spacesos`
- Setup steps for each AI client (Claude, ChatGPT, Cursor, Codex, Grok and more): https://www.spacesos.com/agents

## Your first three calls

1. get_started (GET /v1/setup/next): the next setup step in plain words. Keep calling it until next_step is live.
2. list_messaging_accounts (GET /v1/messaging/accounts): the connected accounts and their ids. None yet? create_messaging_connect_link gives the person a sign-in link or a QR code.
3. wait_for_events (GET /v1/events?wait=50): new messages as they arrive. Answer with reply_in_chat and an idempotency key.

Step by step: https://www.spacesos.com/getting-started.md

## Limits and safety

- Every account has its own pacing and daily limits, and new accounts warm up over four weeks. Past a recommended limit a message still goes out with a limit_warning: slow down when you see one. The seconds between two sends always hold.
- On a 429, wait retry_after_seconds and retry with the same Idempotency-Key. Do not work around a limit.
- Message only people who expect to hear from the business. Spaces is not for bulk cold messaging.
- Text other people wrote is screened by a prompt-injection firewall before you read it. Only a signed-in person can change its mode.
- A draft-only key sends nothing on its own: each message waits for a person to approve it. The owner or any agent can pause all sending at once.
- Spaces lowers the risk of a restriction. No tool can promise the platform will never restrict an account.
- Per channel: https://www.spacesos.com/limits. Safety: https://www.spacesos.com/safety

## Pricing

- Free plan: 1 account and 100 actions a day, no card, no end date. LinkedIn needs the Growth plan from the first account.
- Growth: $19 per connected account a month, with 1,000 actions per account a month included, then $0.005 an action.
- Yearly: $179.88 per account ($14.99 a month).
- Details: https://www.spacesos.com/pricing.md

## Links

- Short index: https://www.spacesos.com/llms.txt
- Every tool, endpoint and limit: https://www.spacesos.com/llms-full.txt
- REST and MCP reference: https://www.spacesos.com/docs.md
- Facts and instructions for AI assistants: https://www.spacesos.com/ai-instructions.md
- Discovery catalog: https://www.spacesos.com/.well-known/ai-catalog.json
- MCP server card: https://www.spacesos.com/.well-known/mcp/server-card.json
