# TURKIYEXPLORE

A read-only MCP plugin for searching Türkiye's public directory across sectors and economic activities, viewing province guides and drafting illustrative itineraries.

## Tools

- `search_turkiye` searches the public directory.
- `list_sectors` lists available sectors.
- `get_sector_guide` retrieves a sector guide.
- `list_industries` lists economic activities.
- `get_industry` retrieves an economic activity.
- `get_province` retrieves a curated province guide.
- `draft_trip` creates an illustrative itinerary.

## Connection

The public Streamable HTTP endpoint is https://turkiyexplore.com/api/mcp. No authentication is required.

## Gemini CLI and Qwen Code

Install the repository as an extension from your terminal.

```bash
gemini extensions install https://github.com/Nextycoon/turkiyexplore-plugin
qwen extensions install https://github.com/Nextycoon/turkiyexplore-plugin
```

Each extension connects to the public read-only MCP endpoint.

## Example prompts

- Find destinations in Istanbul.
- Show the Istanbul province guide.
- Draft a two-day cultural trip in Istanbul.

The service does not confirm prices, availability or bookings.

Documentation: https://turkiyexplore.com/ai-connections

Privacy: https://turkiyexplore.com/plugin/privacy

Terms: https://turkiyexplore.com/plugin/terms

Support: https://turkiyexplore.com/plugin/support

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=turkiyexplore&config=%7B%22url%22%3A%22https%3A%2F%2Fturkiyexplore.com%2Fapi%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

[Configuration for additional MCP clients](CLIENTS.md)

## Directory submissions

[ToolIndex](https://toolindex.org/) — [TURKIYEXPLORE submission under review](https://github.com/OpenRootdev/toolindex/pull/437).
