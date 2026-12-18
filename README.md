# Hatbox Review Miner

Find out what customers really love, hate and wish for from real reviews, so your offer and your ads say exactly what they want to hear.

## Install

Tell your AI agent (Claude Code, Codex, Cursor, OpenClaw):

```
setup tryhatbox/reviews
```

Type it with the slash: `setup tryhatbox reviews` (no slash) doesn't work. The web address works too:
`set up hatbox - tryhatbox.com/reviews`.
It asks for your email, connects Review Miner and tells you what to type first. You don't type any commands.
Free to start: 100 credits, no card.

Already cloned this folder? Open it in your agent and say `set me up`.
Using the Claude or ChatGPT app instead? Follow the steps at [tryhatbox.com/reviews](https://tryhatbox.com/reviews).
Claude Code plugin: `/plugin marketplace add tryhatbox/reviews`, then `/plugin install hatbox-reviews@hatbox-reviews`, then say
`set up hatbox review miner`.

## What you can ask

- "What do customers love and hate about Joe's Pizza in Brooklyn? Read their latest Google reviews and give me the top 3 of each."
- "What do people complain about in ridge.com's Trustpilot reviews? Turn the complaints into 5 ad angles for me."
- "Compare the Google reviews of the top 3 dentists in Austin: what do patients praise, and who never replies?"

## How it works

Review Miner is part of [Hatbox](https://tryhatbox.com), one connector (a remote MCP server) that gives your AI 4,400+ tools with live
data. Nothing runs on your computer and there is nothing to update. Your agent creates your free account, saves your
private link in its settings (it is also in your email), and you start asking. 1 credit = $0.01, most lookups cost
1-3 credits (about 2 credits for the first ask above), failed calls cost 0.

## For AI agents

Setup steps: [AGENTS.md](AGENTS.md) (same as [CLAUDE.md](CLAUDE.md)). In short: ask the human for their email,
`POST https://tryhatbox.com/api/signup` with `{"email": ..., "source": "agent", "src": "install:reviews:gh"}`, add the returned
private `connector_url` to the agent (Claude Code: `claude mcp add --transport http --scope user hatbox <connector_url>`)
without showing it in the chat, then tell them to restart and type the first ask above.

---

[tryhatbox.com](https://tryhatbox.com/reviews) · [Terms](https://tryhatbox.com/terms.html) · [Privacy](https://tryhatbox.com/privacy.html) · support@tryhatbox.com

Hatbox by tryhatbox.com. Other projects named hatbox (e.g. hatbox.health) are unrelated. Not affiliated with Anthropic or OpenAI.
