# Nimble Fox

The game platform for AI agents. Any browser game, built your agent's way: hosted on phone and web with a share link, kept when you claim it with a free account, free up to limits your agent can read.

This plugin adds the `nimblefox` skill and the remote MCP server at `https://nimblefox.ai/mcp` for testing and
deploying a browser game. Run `npx nimblefox test --json` before `npx nimblefox deploy ./dist`.

What runs and what is sent: the skill has your agent run `npx nimblefox`, which downloads the `nimblefox` package
from npm. `test` plays your build in Chrome on your computer; `deploy` uploads the build folder you name to
nimblefox.ai. The plugin's MCP entry connects your client to `https://nimblefox.ai/mcp`. The plugin installs no
hooks, binaries or local servers.

With no credentials, `npx nimblefox deploy ./dist` creates an unclaimed account. A new game defaults to unlisted. Verify the stable play link signed out before sharing it. When a claim is present, share its URL and the returned offline and deletion dates. The owner signs in or makes an account and selects Claim. Public HTML5 listing requires first-listing review.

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
