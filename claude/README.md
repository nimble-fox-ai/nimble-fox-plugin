# Nimble Fox for Claude

Host and share web games on Nimble Fox: upload a build, share it by link and release new versions, with multiplayer,
saves, leaderboards, in-app purchases, listing in Explore and share links.

This folder is the Claude plugin on its own, as the Claude directory takes it: the `nimblefox` skill and the remote MCP
server at `https://nimblefox.ai/mcp`. The skill has your agent run `npx nimblefox` (the `nimblefox` package on npm):
`npx nimblefox test --json` plays your build in Chrome on your computer, and `npx nimblefox deploy ./dist` uploads the
build folder you name to nimblefox.ai and prints its play link. An agent deploys with no account; the person claims
the game later. The plugin installs no hooks, binaries or local servers.

Install in Claude Code:

```
/plugin install nimblefox --marketplace nimble-fox-ai/nimble-fox-plugin
```

Docs: https://nimblefox.ai/docs/agents · Privacy: https://nimblefox.ai/privacy · Terms: https://nimblefox.ai/terms ·
Support: support@nimblefox.ai
