# ai-ready

How ready is your website for AI agents and answer engines (ChatGPT, Claude, Perplexity,
Gemini)? Hand this to your AI coding agent: it scores your site out of 100 across 26
checks, shows you the evidence, and then fixes what fails, only with your OK.

No tool to install, no account, no server. It is one prompt.

## Use it

**Claude Code (as a skill):**

```sh
git clone https://github.com/Revaluar/ai-ready.git
mkdir -p ~/.claude/skills && cp -r ai-ready/skills/ai-ready ~/.claude/skills/
```

Then ask: *"Check https://example.com for AI readiness."*

**Any other agent** (Codex, Cursor, Gemini CLI, Copilot...): give it
[`skills/ai-ready/SKILL.md`](skills/ai-ready/SKILL.md) and the URL. The file follows the
open Agent Skills format, so agents that support skills can load it as one.

Run it from inside your site's repo so the agent can propose fixes to the real code.

## What it checks

| Category | Points | Examples |
|----------|-------:|----------|
| Access for AI crawlers | 20 | robots.txt, answer agents allowed, bot detection lets agents through, content-use preferences |
| Discovery | 16 | sitemap, recent `lastmod`, real 404s, clean HTTPS |
| Readable content | 18 | content without JavaScript, token budget, title/description/canonical, headings |
| Structured data | 14 | JSON-LD, Organization/LocalBusiness, `sameAs` |
| Business trust signals | 12 | about/contact/legal pages, machine-readable contact, visible prices |
| Content for agents | 10 | llms.txt, Markdown on request, `Link` headers |
| Agent actions | 10 | WebMCP tools, MCP server discovery |

Checks that do not apply (no shop, no prices) are left out of the total. Checks tagged
**emerging** test proposals few sites support yet; they are scored but fixed last.

Blocking AI **training** crawlers is your choice and costs no points; blocking the agents
that answer questions about you does.

---

Made by [Revaluar](https://revaluar.ly). MIT licensed.
