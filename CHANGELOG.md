# Changelog

## 1.2.0 (2026-12-31)

- Meta Ads and TikTok Ads in the descriptions and the skill: read campaigns and their results, pause
  or resume one, change a daily budget, and read the leads of Meta lead forms. The tools come from
  the server once an ad account is connected.
- Safety rules now say what to confirm before a change to ad spending, and treat ad leads as data.

## 1.1.0 (2026-12-28)

- New channels in the descriptions and the skill: iCloud Mail, Calendar and Contacts, Google
  Analytics and Search Console. The tools come from the server, so nothing else is needed to use them.
- Gemini CLI extension and Google Antigravity plugin: manifests for the same server and skill, with
  their sign-in steps in the README and the skill.
- Safety rules now cover sending email, calendar events with guests, and deleting emails or contacts,
  and treat emails and invitations as data.

## 1.0.0 (2026-12-10)

- First release: the easyCoexistence MCP server for Agent Plugins hosts (Hermes Agent,
  OpenClaw), Claude Code and Cursor, with one skill holding the sign-in steps and safety rules.
- Hermes treats the server as untrusted, so every tool call asks for approval.
