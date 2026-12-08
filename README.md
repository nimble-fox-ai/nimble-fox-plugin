# Nimble Fox

Host and share web games on Nimble Fox: your coding agent puts a browser game online with no sign-up and gives you a link to share, with real-time multiplayer without running a server, leaderboards and saves, on computers and phones.

This plugin adds the `nimblefox` skill and the remote MCP server at `https://nimblefox.ai/mcp` for testing and
deploying a browser game. Its skill runs `test` before `deploy`.

What runs and what is sent: the skill has your agent run the Nimble Fox CLI that nimblefox.ai serves, which npx
downloads from nimblefox.ai once the skill has checked its SHA-256 against https://nimblefox.ai/llms.txt. `test` plays your build in Chrome on your computer; `deploy` uploads the build folder you name to
nimblefox.ai. The plugin's MCP entry connects your client to `https://nimblefox.ai/mcp`. The plugin installs no
hooks, binaries or local servers.

With no credentials, `deploy` creates an unclaimed account. A new game defaults to unlisted. Verify the stable play link signed out before sharing it. When a claim is present, share its URL and the returned offline and deletion dates. The owner signs in or makes an account and selects Claim. Public HTML5 listing requires first-listing review.

## Install

Claude Code:

```text
/plugin marketplace add nimble-fox-ai/nimble-fox-plugin
/plugin install nimblefox@nimblefox
```

Codex:

```sh
codex plugin marketplace add nimble-fox-ai/nimble-fox-plugin
```

Gemini CLI:

```sh
gemini extensions install https://github.com/nimble-fox-ai/nimble-fox-plugin
```

Cursor reads the same repository as an Agent Plugin (`plugin.json` and `mcp.json` at its root).

Docs https://nimblefox.ai/docs/agents · Privacy https://nimblefox.ai/privacy · Support support@nimblefox.ai
