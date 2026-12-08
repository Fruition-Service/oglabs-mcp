# OG Labs MCP: install for Cline and other agents

OG Labs is a remote MCP server. There is nothing to clone, build or install, and no API key.

Add this to the Cline MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "og-labs": {
      "url": "https://oglabs.io/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

Tools (all read-only): `get_company`, `get_services`, `get_industries`, `get_regions`, `get_pricing`, `get_partnerships`, `get_case_studies`, `get_blog_posts`, `get_faqs`, `get_contact`.

Check it works: ask "What HubSpot and ClickUp services does OG Labs offer, and how are the plans laid out?"
