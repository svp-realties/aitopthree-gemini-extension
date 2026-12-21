# AiTopThree for Gemini CLI

Ask Gemini whether AI assistants recommend your local business, and what to fix.
Covers US plumbing, HVAC and dental businesses. Free, no sign-in.

## Install

```
gemini extensions install https://github.com/svp-realties/aitopthree-gemini-extension
```

Then ask, for example: "Does AI recommend Acme Plumbing in Denver, CO (acmeplumbing.com)? What should they fix?"

## What it does

This extension connects Gemini CLI to the AiTopThree MCP server at
`https://mcp.aitopthree.com/mcp`. It has two read-only tools:

- **check_ai_visibility**: asks AI assistants the questions customers ask in your city,
  reports whether your business is named and who is named instead, checks your website,
  and lists fixes with the evidence behind each.
- **customer_questions**: the questions customers ask AI for your trade and city.

## Install in Claude Code

```
/plugin marketplace add svp-realties/aitopthree-gemini-extension
/plugin install aitopthree@aitopthree
```

Or add the server directly: `claude mcp add --transport http aitopthree https://mcp.aitopthree.com/mcp`

The server receives only the business name, website, trade, city and state you ask about.
Privacy policy: https://aitopthree.com/privacy.html

The same connector works in Claude and ChatGPT: https://aitopthree.com/connect.html

## Support

hello@aitopthree.com
