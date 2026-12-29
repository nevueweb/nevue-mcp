# Nevue MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-nevueweb-nevue-mcp-55c5cb98/badge.svg)](https://www.tensorblock.co/mcp/servers/github-nevueweb-nevue-mcp-55c5cb98)

Ask Claude, ChatGPT, Codex or Cursor about the visitors of your website, in plain words.

[Nevue](https://nevue.io) is web analytics that shows where your customers come from: which search, post, ad or AI assistant brings people, which of them bring sign-ups and sales, and what people read. It sets no cookies and stores no IP addresses.

- **Address:** `https://api.nevue.io/api/v1/public/mcp` (streamable HTTP, nothing to install)
- **Sign-in:** an API key in the header `Authorization: Bearer <your key>`
- **It can only read.** No tool changes, sends or deletes anything.
- **Plan:** part of Business, and of the 30-day free trial, which needs no card. [Prices](https://nevue.io/pricing)
- **In the official MCP registry:** `io.nevue/analytics`

## Get a key

1. [Create an account](https://nevue.io/signup) and [add the script to your site](https://nevue.io/docs/install).
2. Open **Account → API keys** and give the new key a name.
3. Tick **Read statistics, also for an AI assistant**, and take the tick from **Send events from a server**.
4. Choose one site or all of them, create the key and copy it. It is shown once.

## Connect

### Claude Code

```sh
claude mcp add --transport http nevue https://api.nevue.io/api/v1/public/mcp --header "Authorization: Bearer $NEVUE_KEY"
```

### Claude, in the browser and on the desktop

Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), add a custom connector, paste the address, and choose **API key** as the sign-in method, sent as **Authorization: Bearer**.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "nevue": {
      "url": "https://api.nevue.io/api/v1/public/mcp",
      "headers": { "Authorization": "Bearer <your key>" }
    }
  }
}
```

### ChatGPT for the desktop, and Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.nevue]
url = "https://api.nevue.io/api/v1/public/mcp"
http_headers = { Authorization = "Bearer <your key>" }
```

We connected Claude Code ourselves. The other steps follow the help of each product. Every step, and what to do when it does not connect: [nevue.io/docs/mcp](https://nevue.io/docs/mcp)

## Ask

- How did my site do in the last 7 days compared with the 7 days before, and what changed?
- Which sources brought visitors this month, and what share of each reached a goal?
- How many people came from ChatGPT and other AI assistants in the last 30 days, and which pages did they read?
- Of the people who saw /pricing in the last 30 days, how many went on to /signup on the same day?
- Which source brings the most revenue per visitor this month?

## Tools

| Tool | What it returns |
| --- | --- |
| `list_sites` | The sites the key can read |
| `query_stats` | Any statistics query: metrics, dimensions, filters and a period |
| `what_changed` | Why traffic went up or down: the sources, pages, places, campaigns and goals that moved by more than chance |
| `get_current_visitors` | Visitors in the last five minutes |
| `run_funnel`, `list_funnels` | Where people give up |
| `visitor_paths` | What people saw before a goal, or around one page |
| `list_goals`, `list_segments` | The names of your goals and shared segments |
| `describe_query_language` | The metrics, dimensions and rules |

There is also a [skill](skills/nevue-analytics/SKILL.md) that tells an assistant how to use these tools well, and a [JSON API](https://nevue.io/docs/api) with an [OpenAPI description](https://api.nevue.io/api/v1/public/openapi.json).

## Keep it safe

- Give the key no permission except reading, and one site if one is enough.
- Keep it out of files that you share. In a project, write a variable such as `${NEVUE_KEY}`.
- Page addresses, referrers and event names are written by whoever visits your site. The server labels them as untrusted data. Use an assistant that respects this.
- What the assistant reads goes to the company behind it, like every question of yours.

## This repository

It holds the setup files and the skill, under the [MIT license](LICENSE). The Nevue service itself is not open source. Questions: [nevue.io/contact](https://nevue.io/contact)
