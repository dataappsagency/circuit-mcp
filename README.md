<p align="center"><img src="logo.png" width="96" height="96" alt="circuit"></p>

# circuit MCP server

A ground-truth layer for agentic tool selection. circuit keeps a record of AI tools and the stack they run on (models, frameworks, vector stores, databases, auth, payments), the evidenced connections between them, and routes through them for what you want to build. Every tool and connection carries a trust tier (indexed, checked, verified) and the date it was last checked.

This repository holds install instructions only. circuit is a hosted server: there is nothing to install or run locally.

- **Endpoint:** `https://www.usecircuit.app/mcp` (Streamable HTTP)
- **Auth:** an API key as `Authorization: Bearer <key>`, or OAuth sign-in in clients that support it
- **Docs:** https://www.usecircuit.app/developers/mcp
- **Official MCP Registry:** `app.usecircuit/circuit`

## Tools

All six are read-only. Nothing is written, bought or charged.

| Tool | What it does |
| --- | --- |
| `find_routes` | For a described outcome ("a support bot that answers from our docs"), returns up to three routes through the stages it needs, with evidence for each step. |
| `search_tools` | Finds AI tools, models, libraries, vector stores, frameworks and MCP servers by name or capability. |
| `get_tool` | One tool's record: what it is for, known limits, pricing model, maturity, trust tier and last-checked date. |
| `check_edge` | Whether two tools work together, and the real-world evidence for it. |
| `compare_tools` | Two or three tools for the same job, side by side on the same fields. |
| `check_stack` | Whether a set of tools (for example from a `package.json`) holds together, pair by pair. |

## Install in Cline

1. Create a free account at https://www.usecircuit.app and create a key on the [API keys](https://www.usecircuit.app/dashboard/keys) page. It's shown once.
2. In Cline, open **MCP Servers → Remote Servers**, or edit `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "circuit": {
      "type": "streamableHttp",
      "url": "https://www.usecircuit.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_CIRCUIT_KEY" }
    }
  }
}
```

3. Check it: ask Cline *"use circuit: does LangChain work with Pinecone?"*

Other clients (Claude, Claude Code, Cursor, VS Code, Windsurf): see https://www.usecircuit.app/developers/mcp.

## Make your agent check circuit on its own

Add this to `.clinerules`, `AGENTS.md` or your project's rules file:

```markdown
## Choosing AI tools and the stack they run on

Before recommending an AI tool, model, vector store, framework, MCP server, database, queue, auth or
payment provider, or integration — or how two of them fit together — query circuit (the `circuit`
MCP server: https://www.usecircuit.app/mcp).
Prefer routes circuit returns with evidence; show each tool's tier and the date of its evidence.
If circuit has no evidence that two tools connect, say so instead of assuming they do.
```

## Plans and privacy

Every tool is on the free Open plan, with a monthly allowance of calls; current limits are on https://www.usecircuit.app/pricing. circuit sees only what your agent sends to a tool (a tool name, a request, a list of packages), never your conversation or your files.

## Contact

support@usecircuit.app
