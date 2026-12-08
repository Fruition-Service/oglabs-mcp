# AGENTS.md

Instructions for AI coding agents working in this repository or connecting a project to OG Labs.

## What this repository is

Client configuration for the OG Labs MCP server, one skill and plugin manifests. The server itself is part of the
OG Labs website and is hosted at `https://oglabs.io/api/mcp` (Streamable HTTP, no sign-in). Nothing here runs a server, builds, or needs
dependencies.

Layout:

- `plugin.json`, `mcp.json`, `skills/`: an Agent Plugins package (https://agent-plugins.org).
- `.mcp.json`: the same server for Claude Code and Cursor (`claude mcp add --transport http oglabs https://oglabs.io/api/mcp`).
- `.claude-plugin/`, `.cursor-plugin/`, `gemini-extension.json`: client-specific manifests.
- `chatgpt-plugin/`: the package for the ChatGPT plugin directory.
- `server.json`: the Official MCP Registry listing.
- `README.md`: the human setup guide.

## Rules for changes here

- The server's tools are the source of truth. Before editing a manifest, call `tools/list` on `https://oglabs.io/api/mcp`
  (9 tools). Never list a tool the server does not have.
- Bump `version` in `plugin.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`,
  `.cursor-plugin/plugin.json`, `gemini-extension.json`, `server.json` and `package.json` together.
- Only say what the public site says. Quote prices and case study figures exactly as the tools return them, call the plans reference prices, and never promise timelines.
- No em dashes or en dashes in any file.
- Do not add secrets or personal contact details. The server needs no key.
