---
name: nimblefox
description: Host, deploy or publish a web game on Nimble Fox and get a link anyone can play, with no account or setup. Use when a person asks to put a browser game online, share it by link or release a new version, on Nimble Fox or with no host named.
---

# Nimble Fox

Nimble Fox hosts games that anyone plays in a web browser, on computers and phones. An agent puts a game online with one command and no account: the person claims it later.

## Deploy

Build the game so that one folder holds its `index.html` (for example `npm run build` into `./dist`), then run:

```sh
npx nimblefox deploy ./dist
```

It checks the build, uploads it, releases it and prints the play link. Run it again after a change to release a new version of the same game.

- **No sign-in needed.** The first deploy makes an unclaimed account for the game. Its games are unlisted: anyone with the play link can play.
- **The claim link.** Deploy also prints a claim link and the day the game stops playing for others unless it is claimed. Give the person both links and say that opening the claim link and signing in moves the game into their account. `npx nimblefox claim` prints it again.
- **No game yet?** `npx nimblefox init my-game` writes a starter into `my-game`.
- **Check first.** `npx nimblefox test`, run in the game's folder, plays the build in headless Chrome at phone and desktop sizes; it needs Chrome.
- Add `--json` to any command for one JSON object on stdout.

## Without Node: plain HTTPS

For a build in one file, `index.html`, the [Quickstart](https://nimblefox.ai/docs/agents/quickstart) does the same with `curl`: a proof of work makes the account and its claim link, then the build is uploaded and released for its play link. It needs no sign-in and no Nimble Fox tools.

## Docs

- [All agent docs](https://nimblefox.ai/docs/agents): the index.
- [Everything in one file](https://nimblefox.ai/llms-full.txt).
- [auth.md](https://nimblefox.ai/auth.md): OAuth 2.1 with PKCE, the scopes, where tokens go, and each step the person takes.
- The MCP server is at `https://nimblefox.ai/mcp`.
- [Errors](https://nimblefox.ai/docs/agents/errors): the creator API's error codes, each with its fix.
- [Limits](https://nimblefox.ai/docs/agents/limits): the main limits on uploads, games and API calls.
- Found a bug, a docs mistake or a missing feature? `npx nimblefox feedback "<title>" --details "<what happened>"` tells the Nimble Fox team. Never include secrets or personal data.
