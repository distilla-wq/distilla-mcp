# Distilla MCP: stock research data for AI agents

[Distilla](https://www.distilla.ai) is a remote MCP server that gives AI agents dated, sourced research data on listed companies in the US, Japan, Hong Kong, Korea and China A-shares.

It works with Claude, ChatGPT, Claude Code and Cursor. This repo has setup steps and example prompts.

- **Server URL:** `https://api.distilla.ai/mcp`
- **Auth:** sign in with any email when your client asks.
- **Plans:** free plan with 100 tool calls a month. Paid plans start at $9.90 a month. See [distilla.ai](https://www.distilla.ai) for current pricing.

## Setup

### Claude (web and desktop)

1. Open [agents.distilla.ai](https://agents.distilla.ai), click **Add to Claude**, then **Install**.
2. On the plugin page, open the **Connectors** tab and click **Connect** on distilla.
3. Sign in with your email.

Manual option: **Customize → Connectors → + Add → Add custom connector**. Name it `Distilla` and enter the server URL.

### ChatGPT

Click **Add to ChatGPT** on [agents.distilla.ai](https://agents.distilla.ai), install the plugin and sign in.

### Claude Code

```bash
claude mcp add --transport http --scope user distilla https://api.distilla.ai/mcp
```

Start Claude Code, run `/mcp` and finish sign-in. Leave out `--scope user` to add it to the current project only.

### Cursor

Add this to Cursor's MCP settings, then sign in when the agent asks:

```json
{
  "mcpServers": {
    "distilla": {
      "url": "https://api.distilla.ai/mcp"
    }
  }
}
```

## Tools

After sign-in, your client should list these tools:

| Tool | What it does |
|---|---|
| `ping` | Checks the connection |
| `list_queryable_entities` | Lists the data sets you can query |
| `describe_queryable_entities` | Describes the fields in each data set |
| `query_entity` | Queries a data set |
| `aggregate_entity` | Runs aggregations over a data set |
| `screen_drivers` | Screens price moves and their causes |
| `screen_earnings` | Screens earnings results |
| `get_screen_job` | Fetches the result of a screen |
| `search_public_library` | Searches the research library |
| `get_library_document` | Fetches one library document |

## Example prompts

- "Use Distilla to look up NVIDIA by ticker NVDA." (a quick connection check)
- "What did Adobe's stock do after each of its last 12 earnings reports, and why?"
- "Which US software companies talked about pricing power on their latest earnings calls? Include dates."
- "List stocks in the US and Japan that moved 5% or more in a day last week, grouped by theme."

## What it does not cover

No intraday data and no options data.

## Further reading

- [Claude with web search vs Distilla MCP: a 200-question benchmark](https://www.distilla.ai/articles/claude-web-search-vs-distilla-mcp-benchmark)
- [How to connect Claude to financial data with MCP](https://dev.to/distilla/how-to-connect-claude-to-financial-data-with-mcp-claude-claude-code-and-cursor-3c7g)

---

Distilla provides data and research tools, not investment advice.
