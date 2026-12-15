<a href="https://www.spacesos.com/?ref=github-org"><img src="https://www.spacesos.com/og?title=The+communication+layer+for+AI+agents&eyebrow=Spaces" alt="Spaces: the communication layer for AI agents" width="100%"></a>

## The communication layer for AI agents.

Your AI agent reads and answers on the Instagram, WhatsApp, LinkedIn, Facebook, Telegram and Signal accounts you already have, through one API and one MCP server. Spaces paces and checks every action, so the agent stays inside each platform's limits and your accounts stay signed in.

[Docs](https://www.spacesos.com/docs) • [OpenAPI spec](https://www.spacesos.com/openapi.json) • [MCP server](https://www.spacesos.com/mcp) • [Get an API key](https://app.spacesos.com/signup) • [Changelog](https://www.spacesos.com/changelog)

### Try it in ten seconds, no sign-up

```bash
# A 24-hour sandbox key with sample chats
curl -X POST https://api.spacesos.com/v1/try
```

### Connect your agent

MCP (Claude, ChatGPT, Cursor, Codex, Grok, Gemini and any MCP client):

```
https://api.spacesos.com/mcp
```

The first three calls: `get_started`, `list_messaging_accounts`, then `wait_for_events` for new messages without polling.

REST:

```bash
curl https://api.spacesos.com/v1/messaging/accounts \
  -H "Authorization: Bearer $SPACES_API_KEY"
```

### Channels

| Channel | What your agent can do |
|---|---|
| WhatsApp | Chats, groups, photos, files, voice notes, reactions |
| Instagram | DMs, comments, replies |
| LinkedIn | Messages, InMail, invitations, comments |
| Facebook | Messenger and Page inbox |
| Telegram | Chats, groups, files, reactions |
| Signal | Chats, files, reactions |
| TikTok | Comments and posts (testing) |

### SDKs and tools

| | Install |
|---|---|
| Node.js | `npm install @spacesos/sdk` |
| Python | `pip install spacesos` |
| CLI | `npm install -g spacesos` |
| n8n | `n8n-nodes-spaces` in Community nodes |

| Repo | What it is |
|---|---|
| [spaces-plugins](https://github.com/spacesOS-com/spaces-plugins) | Official plugins for Claude, ChatGPT and Grok |
| [spaces-mcp](https://github.com/spacesOS-com/spaces-mcp) | Example MCP setup and agent recipes |
| [skills](https://github.com/spacesOS-com/skills) | Skills and AGENTS.md for agents building with Spaces |
| [n8n-nodes-spaces](https://github.com/spacesOS-com/n8n-nodes-spaces) | n8n node: read and answer messages in your workflows |

### Built in

- **Pacing and limits** per account, so platforms don't flag the agent
- **Approvals**: choose what needs your OK before it sends
- **Prompt-injection firewall**: messages from strangers are screened before your agent reads them
- **Webhooks and triggers** for new messages, comments and replies

### Pricing

Free: 1 account, 100 actions a day, no card, no end date. Growth: $19 per account a month, 1,000 actions included, then $0.005 an action. Reading is free. [Details](https://www.spacesos.com/pricing)

### For agents

Pull [AGENTS.md](https://github.com/spacesOS-com/.github/blob/main/AGENTS.md) and [llms.txt](https://github.com/spacesOS-com/.github/blob/main/llms.txt) from this org, or fetch them from spacesos.com.

Ideas and bugs: [vote on the roadmap](https://www.spacesos.com/roadmap) or open an issue in the repo above.
