# Citrel skills

A skill that lets an AI agent read a public web page, PDF or JavaScript app as clean markdown.

It uses [Citrel Reader](https://reader.citrel.ai), a hosted service made by the owner of this repo. The URL you read is sent to `reader.citrel.ai`. Reads without a key are free, up to 20 a day per network. When demand is high, that free limit can be lower for a while.

## Get started with Claude Code

Paste this into Claude Code, Cursor or Grok Build:

```text
Clone https://github.com/guptaprakhariitr/citrel-skills and read README.md and
skills/citrel-url-to-markdown/SKILL.md. Tell me what the skill does and what data
it sends out. If I agree, install it for this project with
"npx skills add guptaprakhariitr/citrel-skills". Then test it: read
https://example.com and show me the markdown. No API key is needed.
```

## Install it yourself

```bash
npx skills add guptaprakhariitr/citrel-skills
```

Then ask your agent: "Read https://example.com as markdown."

## No install: put the reader in front of a URL

Any agent or tool that can fetch a URL can use the reader directly:

```bash
curl https://reader.citrel.ai/r/https://example.com
```

You get the page as markdown. Long pages and PDFs come in parts: the answer says how to ask for the next part.

## Install as a plugin or extension

These add the skill and an MCP server, so your agent gets a `read_page` tool.

Claude Code (in a session):

```text
/plugin marketplace add guptaprakhariitr/citrel-skills
/plugin install citrel-reader@citrel
```

The marketplace name is `citrel` (from `.claude-plugin/marketplace.json`). On Claude Code 2.1.275 or later you can also run `/plugin install citrel-reader --marketplace guptaprakhariitr/citrel-skills`. From a shell: `claude plugin marketplace add guptaprakhariitr/citrel-skills` then `claude plugin install citrel-reader@citrel`.

Gemini CLI:

```bash
gemini extensions install https://github.com/guptaprakhariitr/citrel-skills
```

GitHub Copilot CLI: the folder `plugins/citrel-reader` is a plugin in the open Agent Plugins format. It holds a skill and the remote MCP server, and needs no key to start.

Grok Build (the new name of Cursor): the folder `plugins/citrel-reader-cursor` is a plugin with the same skill and remote MCP server, also listed in the [community directory](https://grok-build.directory/plugins/citrel-reader). Try it with `cursor-agent --plugin-dir plugins/citrel-reader-cursor`. For the terminal app, add only the MCP server:

```bash
grok mcp add --transport http citrel-reader https://reader.citrel.ai/mcp
```

For Claude Code and Gemini CLI, the MCP server is the npm package [web-to-markdown-mcp](https://www.npmjs.com/package/web-to-markdown-mcp). On its first read it creates a free trial key by itself and saves it on your computer. No email or card is needed. The skill on its own makes no account.

## When it helps

| Your agent sees | What you get instead |
|---|---|
| An empty page from a JavaScript site | The text after a real browser has loaded it |
| HTTP 403 from npmjs.com or stackoverflow.com | The package page or question, read through the site's official public API |
| A PDF it can't open | The text as markdown |
| A bot check or login page | The reason it's blocked, not the challenge page passed off as content |

## Good to know

- It reads one URL at a time. It does not search the web or crawl sites.
- It does not get around logins, paywalls or bot checks. It tells you the reason instead.
- For more reads, get a free trial key and set it as `CITREL_READER_KEY`. After the trial, $10 buys 10,000 units.
- API docs: https://reader.citrel.ai/docs
