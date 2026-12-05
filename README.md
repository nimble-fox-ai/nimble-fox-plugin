# Nimble Fox

The game platform for AI agents. Any browser game, built your agent's way: hosted on phone and web with a share link, kept when you claim it with a free account, free up to limits your agent can read.

This plugin adds the `nimblefox` skill and the remote MCP server at `https://nimblefox.ai/mcp` for testing and
deploying a browser game. The CLI isn't on npm yet (publishing there is coming), so the skill never runs
`npx nimblefox`. It reads the "nimblefox CLI" line of https://nimblefox.ai/llms.txt for the current command,
`npx --yes https://nimblefox.ai/cli/<file>.tgz deploy --origin https://nimblefox.ai`, and the package's SHA-256,
checks the hash, then runs that command; below, `nimblefox` stands for `npx --yes https://nimblefox.ai/cli/<file>.tgz`.
Run `nimblefox test --json` before `nimblefox deploy ./dist`.

What runs and what is sent: the skill has your agent run the `nimblefox` package that nimblefox.ai serves, which
npx downloads from nimblefox.ai. `test` plays your build in Chrome on your computer; `deploy` uploads the build folder you name to
nimblefox.ai. The plugin's MCP entry connects your client to `https://nimblefox.ai/mcp`. The plugin installs no
hooks, binaries or local servers.

With no credentials, `nimblefox deploy ./dist` creates an unclaimed account. A new game defaults to unlisted. Verify the stable play link signed out before sharing it. When a claim is present, share its URL and the returned offline and deletion dates. The owner signs in or makes an account and selects Claim. Public HTML5 listing requires first-listing review.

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
