# Citrel Reader plugin

Lets the Cursor agent read a public web page, PDF, Word or Excel file from its URL as markdown.

## What is in it

| Component | What it does |
|---|---|
| Skill `read-web-page` | Tells the agent when to read a URL, how to take only the passages it needs, and what to do when a page is blocked |
| MCP server `citrel-reader` | Remote server at `https://reader.citrel.ai/mcp` with the tool `read_page` |

## Example

Ask: "Read the Retry-After section of https://www.rfc-editor.org/rfc/rfc9110.html and add a retry to our HTTP client that follows it."

The agent asks for the passages about `Retry-After` only, not for the whole 520,000-character page.

## Price

- The plugin is free, and it needs no account.
- Without a key: 20 reads a day per network. When demand is high, that limit can be lower for a while.
- More reads need a Citrel Reader key. A key starts with a free trial. After the trial, reads are paid: see the [prices](https://reader.citrel.ai/pricing).

## Requirements and limits

- The URLs you read are sent to `reader.citrel.ai`, a hosted service made by the publisher of this plugin. Do not use it for private URLs. [Privacy](https://reader.citrel.ai/privacy)
- robots.txt is obeyed. Bot checks, logins and paywalls are reported, not bypassed.

Help: reachout@citrel.ai. [Terms](https://reader.citrel.ai/terms) and [privacy](https://reader.citrel.ai/privacy).

License: MIT
