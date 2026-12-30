# Install NexusBro (remote MCP server)

NexusBro is a hosted MCP server. There is nothing to clone, build or run locally, and no API key or environment variable is needed.

## Steps

1. Open the MCP settings file (`cline_mcp_settings.json`, from the MCP Servers icon in the Cline panel).
2. Add this entry inside `mcpServers`. Keep `"type": "streamableHttp"` exactly as written: without it the client falls back to the older SSE transport and the server answers with an error.

```json
{
  "mcpServers": {
    "nexusbro": {
      "type": "streamableHttp",
      "url": "https://nexusbro.com/api/agents/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

3. Save the file. The server shows two tools: `audit_website` and `audit_checks`.
4. Check it works: ask "What does the NexusBro audit check?". The `audit_checks` tool answers at once with the list of checks.

## Using the UI instead

In the Remote Servers tab, enter Server Name `nexusbro`, Server URL `https://nexusbro.com/api/agents/mcp` and pick Streamable HTTP.

## Notes

- `audit_website` takes one input, `url`, a public website or page. A local or private address is refused. It saves the report on nexusbro.com as an unlisted page and changes nothing on the audited site.
- `audit_checks` takes no input and saves nothing.
- An audit usually takes under a minute. The number of audits a day is limited.
- Other apps, step by step: https://nexusbro.com/connect
- Documentation: https://nexusbro.com/api-docs#mcp
