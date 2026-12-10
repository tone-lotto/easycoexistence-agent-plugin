# Security policy

## Reporting a vulnerability

Please report privately. Do not open a public issue.

- On GitHub: the Security tab of this repository, then Report a vulnerability.
- By email: support@easycoexistence.com, with "Security" in the subject.

Include what you found, how to reproduce it and what it affects. We confirm receipt and keep
you informed until it is fixed.

## Scope

- This repository: the manifests and the skill.
- The easyCoexistence MCP server and its OAuth sign-in at `https://easycoexistence.com`.

The host apps (Claude Code, Hermes Agent, OpenClaw, OpenBot and others) and the networks'
own APIs are out of scope: report those to their makers.

## What this package does

- It declares one remote MCP server, `https://easycoexistence.com/api/mcp`, and ships one
  skill with instructions for the agent.
- It contains no executable code, install scripts, binaries, dependencies or credentials.
- Tool calls send data to easyCoexistence and, through it, to each network's official API.
  See the [privacy policy](https://easycoexistence.com/privacy).

## Releases

Every release is a tagged commit on `main`. Catalogs that list this plugin install a reviewed
version: the Hermes catalog pins an exact commit, and ClawHub scans each release before it is
public.
