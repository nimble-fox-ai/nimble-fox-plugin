# Nimble Fox for Claude

Host and share web games on Nimble Fox: publish a game's files, share it by link and release new versions, with
multiplayer, saves, leaderboards, listing in Explore and share links. Selling a game or in-app items is set up by
Nimble Fox when you contact support@nimblefox.ai.

This folder is the Claude plugin on its own, as the Claude directory takes it: the `nimblefox` skill and one remote
MCP server, `https://nimblefox.ai/mcp`. The skill works only through that server's `platform_` tools: it publishes a
game by sending its files' contents in a `platform_publish_files` call and gives back the play link. The plugin runs
no commands, scripts or packages, fetches no instructions from elsewhere, and installs no hooks, binaries or local
servers.

What goes where: the connector signs you in to your Nimble Fox account with OAuth (a code emailed to you, or
Google). The game's files, titles and any issue report the agent sends go only to `https://nimblefox.ai/mcp`.
Nothing is sent to any other service.

## Install

In Claude Code:

```
/plugin install nimblefox --marketplace nimble-fox-ai/nimble-fox-plugin
```

Then connect Nimble Fox from `/mcp` (choose nimblefox, then Authenticate) and sign in.

## Example prompts

- "Make a small snake game and publish it on Nimble Fox." Claude writes the game and publishes it with
  `platform_publish_files`, then gives you the play link.
- "Publish this HTML game on Nimble Fox and give me a link." Claude publishes the file as `index.html`.
- "Add a high-score leaderboard to my Nimble Fox game and release the new version." Claude adds `nimblefox.json` and
  the score calls, then publishes a new version of the same game.
- "Make my game playable online with a friend on Nimble Fox." Claude reads the multiplayer reference from the
  connector, adds `multiplayer.json` and publishes; Nimble Fox runs the rooms.
- "Which of my Nimble Fox games are shared, and what are their links?" Claude lists them with `platform_list_games`.

## Testing (for reviewers)

No invite, payment or test credentials are needed. At the connector's sign-in, make a free account with any email
address (Nimble Fox emails a one-time code) or with Google, and approve access. Then try "Make a small snake game
and publish it on Nimble Fox": the answer has the game's play link, and the game plays at that link for the
signed-in account. On the free plan a new game may stay private, playable only by its owner while signed in;
sharing it by link with others needs Pro, and the publish answer's `sharing` says so. The account's limits, such as
uploads an hour, are shown by asking Claude for your Nimble Fox limits (`platform_limits`).

Docs: https://nimblefox.ai/docs/agents · Privacy: https://nimblefox.ai/privacy · Terms: https://nimblefox.ai/terms ·
Support: support@nimblefox.ai
