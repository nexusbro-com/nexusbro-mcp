# NexusBro: website and SEO audit for your AI assistant and coding agent

NexusBro checks a public website and tells you what to fix first. Name a site or a page: it opens up to 5 pages and answers with a health score from 0 to 100, the most serious issues, how to fix them, and a link to the full report on [nexusbro.com](https://nexusbro.com/?source=github_mcp&utm_source=github_mcp&utm_medium=repo_page&utm_campaign=website_audit).

Want the whole site checked and not only 5 pages? Open [NexusBro.com](https://nexusbro.com/?source=github_mcp&utm_source=github_mcp&utm_medium=repo_page&utm_campaign=website_audit): an audit there starts at 10 pages and goes up to 250.

It is a remote MCP server. There is nothing to install and no account or API key is needed. This repository holds the skill and the ways to add the server. The number of audits a day is limited.

## Server

- Address: `https://nexusbro.com/api/agents/mcp`
- Transport: Streamable HTTP
- Sign in: none
- How to add it, step by step: https://nexusbro.com/connect
- Documentation: https://nexusbro.com/api-docs#mcp

## Tools

| Tool | What it does |
| --- | --- |
| `audit_website` | Audits a public website: opens up to 5 pages and returns a health score from 0 to 100, the top issues (SEO, page speed, broken links, accessibility, security headers) with how to fix them, and a link to the full report. It saves that report on nexusbro.com as an unlisted page that anyone with the link can open. It usually takes under a minute. Input: `url`, the public site or page, for example `example.com` or `https://example.com/about`. |
| `audit_checks` | Lists the checks the audit runs, how many pages it opens and how long it takes. It audits nothing and saves nothing. No input. |

NexusBro never signs in to a site and never changes a page.

## The skill

The skill teaches an agent when to run an audit, how to explain the result in plain words, and how to fix the issues when the code of the site is open in your workspace. Add it on its own:

```bash
npx skills add nexusbro-com/nexusbro-mcp
```

Or read it: [skills/nexusbro-website-audit/SKILL.md](skills/nexusbro-website-audit/SKILL.md)

## Install the plugin (skill and server together)

In Claude Code:

```text
/plugin install nexusbro --marketplace nexusbro-com/nexusbro-mcp
```

In Codex:

```bash
codex plugin marketplace add nexusbro-com/nexusbro-mcp
```

Then open the plugin list and add NexusBro.

## Add only the server

Most clients take the same entry. Pick the shape your client reads.

Clients that infer the transport from `url` (an `mcp.json` file):

```json
{
  "mcpServers": {
    "nexusbro": {
      "url": "https://nexusbro.com/api/agents/mcp"
    }
  }
}
```

Clients that need the transport named (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "nexusbro": {
      "type": "streamableHttp",
      "url": "https://nexusbro.com/api/agents/mcp"
    }
  }
}
```

Clients that read `httpUrl` for Streamable HTTP:

```json
{
  "mcpServers": {
    "nexusbro": {
      "httpUrl": "https://nexusbro.com/api/agents/mcp"
    }
  }
}
```

Clients that read a project `.mcp.json` with `"type": "http"`:

```json
{
  "mcpServers": {
    "nexusbro": {
      "type": "http",
      "url": "https://nexusbro.com/api/agents/mcp"
    }
  }
}
```

No headers and no secrets are needed.

## What the audit checks

Mobile responsiveness and tap targets; button names, form labels and skip links; page load speed, page weight and Core Web Vitals risks; exposed payment keys; SEO (meta tags, sitemap, JSON-LD, canonicals); broken links; content quality (placeholder text, thin and duplicate pages); accessibility (alt text, ARIA labels, heading order); security (keys in client code, environment leaks, security headers).

## Try it

- "Audit example.com and tell me the three most important fixes."
- "Check the SEO of my landing page and explain each issue in plain words."
- "What does the NexusBro audit check?"

## Limits

- Public websites only. A local or private address (for example `http://localhost:3000`) is refused.
- Up to 5 pages per audit. Most audits take under a minute.
- A limited number of audits a day.

## Links

- Website: https://nexusbro.com
- Support: info@nexusbro.com
- Privacy policy: https://nexusbro.com/privacy
- Terms of service: https://nexusbro.com/terms
