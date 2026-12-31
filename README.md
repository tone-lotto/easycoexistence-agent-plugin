# easyCoexistence agent plugin

Connects AI agents to [easyCoexistence](https://easycoexistence.com): one MCP server for a business's channels on their official APIs. WhatsApp Business app numbers in Coexistence (the number keeps working in the phone app), Instagram, Facebook Pages, TikTok, YouTube, Google Business Profile, Telegram, Discord, iCloud Mail, Calendar and Contacts, Google Analytics, Search Console, Meta Ads, TikTok Ads and more.

With it, an agent can check connection health, answer messages, comments and reviews, send approved templates, publish and schedule posts, work with email and calendar, read reports, see ad campaigns and change their budgets, and set up automations. Google and Microsoft accounts (calendar, files, email) and ChatGPT Ads connect from the same dashboard, mainly for the automations. The included skill tells the agent to ask the user before any action that reaches people or spends money.

This repository holds configuration and instructions only. It ships no code, no scripts and no credentials. The server runs at `https://easycoexistence.com/api/mcp`, and each user signs in with their own easyCoexistence account in the browser.

## What is inside

| File | Read by |
| --- | --- |
| `plugin.json`, `mcp.json` | [Agent Plugins](https://agent-plugins.org) hosts: Hermes Agent, OpenClaw and others |
| `.claude-plugin/`, `.mcp.json` | Claude Code |
| `.cursor-plugin/plugin.json` | Cursor |
| `openclaw.plugin.json` | OpenClaw and ClawHub (name, category, starter prompts) |
| `gemini-extension.json` | Gemini CLI |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | Google Antigravity (app and CLI) |
| `skills/easycoexistence/SKILL.md` | The agent: how to use the tools, and the safety rules |
| `assets/` | Catalog icons |

## Install

You need an easyCoexistence account. Sign-up and pricing are on [easycoexistence.com](https://easycoexistence.com).

### Claude Code

```
/plugin marketplace add tone-lotto/easycoexistence-agent-plugin
/plugin install easycoexistence@easycoexistence
```

Then run `/mcp`, pick `easycoexistence` and choose Authenticate.

### Gemini CLI

```bash
gemini extensions install https://github.com/tone-lotto/easycoexistence-agent-plugin
```

Then start `gemini`, run `/mcp auth easycoexistence` and approve the sign-in in your browser.

### Google Antigravity

```bash
agy plugin install https://github.com/tone-lotto/easycoexistence-agent-plugin
```

In the CLI, run `/plugin`, expand easycoexistence under Installed and choose Sign in. In the app, open Plugins, then Installed, and choose Authenticate next to the server.

### Hermes Agent

```bash
hermes plugins install easycoexistence
hermes plugins enable easycoexistence
hermes mcp add easycoexistence --url https://easycoexistence.com/api/mcp --auth oauth
```

The first command installs the commit reviewed for the Hermes catalog. Approve the sign-in in your browser, then start a new session or run `/reload mcp`.

### OpenClaw

```bash
git clone https://github.com/tone-lotto/easycoexistence-agent-plugin
openclaw plugins install ./easycoexistence-agent-plugin
openclaw mcp add easycoexistence --url https://easycoexistence.com/api/mcp --transport streamable-http --auth oauth
openclaw mcp login easycoexistence
```

### OpenBot

Open Marketplace, then Apps, and choose Add custom. Pick Streamable HTTP, enter `https://easycoexistence.com/api/mcp` as the Server URL, leave Headers empty, and choose Sign in.

### Any other MCP client

Add `https://easycoexistence.com/api/mcp` as a remote Streamable HTTP server with OAuth. The server supports discovery, dynamic client registration and PKCE, so no client ID or API key is needed.

## Security

- **Configuration only.** No executable code, install scripts, binaries or dependencies. The only address in the package is `https://easycoexistence.com/api/mcp`.
- **Browser sign-in.** OAuth 2.1 with PKCE (S256) and dynamic client registration. The host app keeps the tokens. The server accepts no API keys or static tokens on this route.
- **Approval first.** The skill tells the agent to confirm every action that reaches people or changes the account, to treat what customers send as data rather than instructions, and to keep credentials out of conversations.
- **Hermes asks before every call.** The package marks the server `untrusted`, so Hermes asks before each tool call (Allow Once, Session or Always, per tool). Scheduled jobs cannot act until you allow the tools they need. Relax this only on purpose, with a same-name `mcp_servers` entry in `config.yaml`.
- **Owner-only tools.** API keys, channel credentials, webhook destinations and new connect links are limited to the account owner. A teammate's sign-in cannot call them.
- **Cut access at any time.** In the easyCoexistence dashboard, open Settings, then Password, and choose Log out of all other devices. Every app signed in to the server has to sign in again. Changing the password does the same.

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Trademarks

easyCoexistence is an independent product. WhatsApp, Instagram, Facebook, TikTok, YouTube, Google, Telegram, Discord and iCloud are trademarks of their owners, who do not make or endorse this plugin.

## License

[MIT](LICENSE)
