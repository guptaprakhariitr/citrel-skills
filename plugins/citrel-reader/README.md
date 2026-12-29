# Citrel Reader plugin

Lets Copilot read a public web page, PDF, Word or Excel file from its URL as markdown.

## What is in it

| Component | What it does |
|---|---|
| Skill `read-web-page` | Tells the agent when to read a URL, how to take only the passages it needs, and what to do when a page is blocked |
| MCP server `citrel-reader` | Remote server at `https://reader.citrel.ai/mcp` with the tool `read_page` |

## Example

Ask: "Read the Retry-After section of https://www.rfc-editor.org/rfc/rfc9110.html and add a retry to our HTTP client that follows it."

The agent asks for the passages about `Retry-After` only, not for the whole 520,000-character page.

## Requirements and limits

- The URLs you read are sent to `reader.citrel.ai`, a hosted service made by the publisher of this plugin. Do not use it for private URLs. [Privacy](https://reader.citrel.ai/privacy)
- No key is needed for 20 reads a day per network. When demand is high, that limit can be lower for a while. More reads need a key, and are paid after a free trial.
- robots.txt is obeyed. Bot checks, logins and paywalls are reported, not bypassed.

License: MIT
