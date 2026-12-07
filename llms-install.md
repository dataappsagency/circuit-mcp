# Installing the circuit MCP server

circuit is a remote MCP server. Do not clone, build or run anything locally.

1. Ask the user for their circuit API key. If they don't have one, tell them to sign up free at https://www.usecircuit.app and create a key at https://www.usecircuit.app/dashboard/keys (it is shown once). Do not continue without a key.
2. Add this entry to the `mcpServers` object in `cline_mcp_settings.json`, replacing `YOUR_CIRCUIT_KEY` with the user's key:

```json
"circuit": {
  "type": "streamableHttp",
  "url": "https://www.usecircuit.app/mcp",
  "headers": { "Authorization": "Bearer YOUR_CIRCUIT_KEY" }
}
```

3. Confirm the server connects and lists six tools: `find_routes`, `search_tools`, `get_tool`, `check_edge`, `compare_tools`, `check_stack`.
4. Test with `check_edge` for `langchain` and `pinecone`. A working install returns whether they connect, with a trust tier and a date.

If the connection returns 401, the key is missing or wrong: check the `Authorization` header is exactly `Bearer <key>`.
