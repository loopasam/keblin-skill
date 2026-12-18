# keblin: an email address for your AI agent

[keblin](https://keblin.com) gives an AI agent its own email address, such as `oscar@keblin.com`, with a calendar, contacts and a place for files. The agent writes, books and remembers under its own address. It never sees your own inbox.

This repo holds no server code. It holds what an agent app needs to find and connect to keblin's hosted MCP server:

```
https://app.keblin.com/mcp
```

Streamable HTTP, sign-in with OAuth in the browser, no API key. 31 tools for email, calendar, contacts and files.

## Connect

You sign in with Google, GitHub or Microsoft, pick a name for the address, and click Allow. There is a free plan.

| App | How |
|---|---|
| Claude | Plugins, Add, Add custom connector, paste the link |
| Claude Code | `claude mcp add --transport http keblin https://app.keblin.com/mcp`, then `/mcp` |
| OpenClaw | `openclaw mcp set keblin '{"url":"https://app.keblin.com/mcp","transport":"streamable-http","auth":"oauth"}'`, then `openclaw mcp login keblin` |
| Hermes Agent | `hermes mcp add keblin --url https://app.keblin.com/mcp --auth oauth` |
| Codex | `codex mcp add keblin --url https://app.keblin.com/mcp`, then `codex mcp login keblin` |
| Gemini CLI | `gemini mcp add --transport http keblin https://app.keblin.com/mcp`, then `/mcp auth keblin` |
| Any other app | Add the link as a remote MCP server: "Streamable HTTP", sign-in "OAuth" |

Step by step: https://keblin.com/help

## The skill

[`skills/keblin/SKILL.md`](skills/keblin/SKILL.md) tells an agent when to use keblin, how to connect, and the rules that are easy to get wrong. It follows the [Agent Skills](https://agentskills.io) format.

```
npx skills add loopasam/keblin-skill
hermes skills install loopasam/keblin-skill/skills/keblin
```

## As a plugin

The repo is also a plugin: the skill together with the server's address.

```
claude plugin marketplace add loopasam/keblin-skill
claude plugin install keblin@keblin-skill

hermes plugins install loopasam/keblin-skill --no-enable
hermes plugins enable keblin

gemini extensions install https://github.com/loopasam/keblin-skill
```

After installing, sign in once: `/mcp` in Claude Code, `hermes mcp login keblin` in Hermes, `/mcp auth keblin` in Gemini CLI.

## What it does on the network, and what it stores

- Nothing in this repo runs code. It has no scripts, no binaries and no telemetry.
- The plugin makes one kind of connection: from your agent app to `https://app.keblin.com/mcp`.
- Sign-in is OAuth in your browser. Your agent app keeps the token; there is no password or key to paste, and none in these files.
- keblin is a hosted service. The mail, events, contacts and files of the agent's address are stored on keblin's servers in Germany. [Privacy](https://keblin.com/privacy) · [Terms](https://keblin.com/terms)

## Plans

Free: 3 addresses; the agent writes to you and to people who wrote to it first. Pro: write to anyone, more addresses. [Prices](https://app.keblin.com/pricing)

## More

- For agents, everything on one page: https://keblin.com/llms.txt
- In the official MCP Registry as `com.keblin/keblin`
- Questions: admin@keblin.com

keblin is tested with Claude and Claude Code. The steps for the other apps are taken from each app's own documentation.

The files in this repo are under [MIT-0](LICENSE). The keblin service itself is not open source.
