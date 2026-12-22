# MCP client setup

Endpoint: `https://turkiyexplore.com/api/mcp` (Streamable HTTP, no authentication).

## Qwen Code and Gemini CLI
Merge into `.qwen/settings.json` or `.gemini/settings.json` respectively.

```json
{"mcpServers":{"turkiyexplore":{"httpUrl":"https://turkiyexplore.com/api/mcp"}}}
```

## Cursor, LM Studio, Continue and Kiro
Use the client's MCP settings. For Cursor use `.cursor/mcp.json`. For Continue use `.continue/mcpServers/turkiyexplore.json`. For Kiro use `.kiro/settings/mcp.json`.

```json
{"mcpServers":{"turkiyexplore":{"url":"https://turkiyexplore.com/api/mcp"}}}
```

## VS Code
Merge into `.vscode/mcp.json`.

```json
{"servers":{"turkiyexplore":{"type":"http","url":"https://turkiyexplore.com/api/mcp"}}}
```

## Cline
```json
{"mcpServers":{"turkiyexplore":{"type":"streamableHttp","url":"https://turkiyexplore.com/api/mcp","autoApprove":[]}}}
```

## Zed
```json
{"context_servers":{"turkiyexplore":{"url":"https://turkiyexplore.com/api/mcp"}}}
```

## Codex
```toml
[mcp_servers.turkiyexplore]
url = "https://turkiyexplore.com/api/mcp"
```

For other MCP-capable hosts, add a remote Streamable HTTP server using the endpoint above. Merge entries into existing settings. Tools are search_turkiye, get_province and draft_trip. Results are illustrative and do not confirm bookings or prices.
