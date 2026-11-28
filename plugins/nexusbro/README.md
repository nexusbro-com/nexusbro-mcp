# NexusBro: free website and SEO audit for your coding agent

NexusBro audits any public website from inside your agent chat. Give it a URL and it crawls up to 5 pages, then answers with a health score from 0 to 100, the top issues by severity, a fix prompt you can copy into your coding agent and a link to the full report on nexusbro.com.

It is a remote MCP server. Nothing to install, no account and no API key needed to run an audit. Free audits are limited per day.

## Server

- Address: `https://nexusbro.com/api/agents/mcp`
- Transport: Streamable HTTP
- Documentation: https://nexusbro.com/api-docs#mcp

## Tools

Both tools are read only. NexusBro never signs in to a site and never changes a page.

| Tool | What it does |
| --- | --- |
| `audit_website` | Audits a public website: crawls up to 5 pages and returns a health score from 0 to 100, the top issues (SEO, page speed, broken links, accessibility, security headers), a fix prompt and a link to the full report. Takes 20 to 90 seconds. Input: `url`, the public site or page, for example `example.com` or `https://example.com/pricing`. |
| `audit_checks` | Lists the checks the audit runs, how many pages it scans and how long it takes. No input. |

## What the audit checks

Mobile responsiveness and tap targets; button names, form labels and skip links; page load speed, page weight and Core Web Vitals risks; exposed payment keys; SEO (meta tags, sitemap, JSON-LD, canonicals); broken links; content quality (placeholder text, thin and duplicate pages); accessibility (alt text, ARIA labels, heading order); security (keys in client code, environment leaks, security headers).

## Add it to your MCP client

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

## Install as a plugin

In a client that reads plugin marketplaces with `/plugin`, one line installs it:

```text
/plugin install nexusbro --marketplace nexusbro-com/nexusbro-mcp
```

## Try it

- "Audit example.com and tell me the three most important fixes."
- "Check the SEO of https://example.com/pricing and explain each issue in plain words."
- "What does the NexusBro audit check?"

## Limits

- Public websites only. A local or private address (for example `http://localhost:3000`) is refused.
- Up to 5 pages per audit, 20 to 90 seconds per audit.
- Free audits are limited per day.

## Links

- Website: https://nexusbro.com
- Documentation and support: https://nexusbro.com/api-docs
- Privacy policy: https://nexusbro.com/privacy
- Terms of service: https://nexusbro.com/terms
