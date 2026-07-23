# Argus Browser — AI Skill & Integrations

[Argus Browser](https://argusbrowser.com) is a multi-account browser automation platform:
kernel-level fingerprint isolation, visual RPA, Local API, MCP, and a synchronizer for
driving many browser windows at once.

This repository distributes the **AI skill** that lets coding agents — Claude Code, Codex,
Cursor, OpenClaw and any agent that supports [skills](https://skills.sh) — operate Argus
Browser through its Local API: launch and manage browser profiles, groups and proxies, read
cookies, take over browsers via CDP, and orchestrate the synchronizer.

## Install the skill

```bash
npx skills add https://github.com/argus-browser/argus-browser --skill argus-browser
```

Requirements: the Argus Browser desktop app must be installed and running (its Local API
listens on `http://127.0.0.1:50325`). Download it at
[argusbrowser.com](https://argusbrowser.com).

After installing, just talk to your agent: *"open profile hello 001"*, *"create 5 profiles
in the TikTok group with socks5 proxies"*, *"start the synchronizer and tile the windows"*.

## Prefer MCP?

The same capabilities are available as an MCP server, published on npm:

```json
{
  "mcpServers": {
    "argus-browser": {
      "command": "npx",
      "args": ["-y", "@argus-browser/mcp-server"]
    }
  }
}
```

Use MCP when your client supports it; use the skill when you want zero-config setup or a
plain-HTTP reference the agent can follow with `curl`.

## What's in the skill

- [skills/argus-browser/SKILL.md](skills/argus-browser/SKILL.md) — core workflows: launch →
  CDP takeover (Playwright `connectOverCDP`), profile CRUD, pagination rules, synchronizer
  orchestration, and engine-specific pitfalls.
- [references/](skills/argus-browser/references/) — full parameter reference for every
  Local API endpoint (browser profiles, groups & proxies, synchronizer, extensions & more).

The Local API is AdsPower-compatible, so most existing AdsPower SDKs and scripts can point
at Argus unchanged.

## License

The skill documentation in this repository is MIT-licensed. Argus Browser itself is a
commercial product — see [argusbrowser.com](https://argusbrowser.com).
