# Citrel skills

A skill that lets an AI agent read a public web page, PDF or JavaScript app as clean markdown.

It uses [Citrel Reader](https://reader.citrel.ai), a hosted service made by the owner of this repo. The URL you read is sent to `reader.citrel.ai`. Reads without a key are free, up to 20 a day per network.

## Get started with Claude Code

Paste this into Claude Code or Cursor:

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

## Good to know

- It reads one URL at a time. It does not search the web or crawl sites.
- It does not get around logins, paywalls or bot checks. It tells you the reason instead.
- For more reads, get a free trial key and set it as `CITREL_READER_KEY`. After the trial, $10 buys 10,000 units.
- API docs: https://reader.citrel.ai/docs
