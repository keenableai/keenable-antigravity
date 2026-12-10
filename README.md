# Keenable plugin for Antigravity and Gemini CLI

Search the web, read pages as clean markdown and watch topics from Google
Antigravity or Gemini CLI with [Keenable](https://keenable.ai), a web search
engine built for AI agents. **Search and fetch are keyless:** no signup and no
API key. Monitors need a Keenable API key.

The plugin connects your agent to Keenable's hosted MCP server and adds skills
for searching, reading pages and watching topics.

## Install

**Plugin marketplace in Antigravity**

Keenable is in the [Plugin marketplace in Antigravity](https://antigravity.google/docs/marketplace).
In the Antigravity app, open **Customizations** in the left sidebar, then
**Marketplace**, find **Keenable** and click **+** on its card. Installed plugins
are listed under **Customizations → Installed** and sync to the Antigravity CLI.

**Antigravity CLI**

```bash
agy plugin install https://github.com/keenableai/keenable-antigravity
```

**Antigravity app and IDE**

Clone the repository into your global plugins folder, or into `.agents/plugins/`
of a workspace to enable it for that project only:

```bash
git clone https://github.com/keenableai/keenable-antigravity ~/.gemini/config/plugins/keenable
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/keenableai/keenable-antigravity
```

**MCP server only**

To connect the tools without the skills, add this to
`~/.gemini/config/mcp_config.json` (Antigravity):

```json
{
  "mcpServers": {
    "keenable": {
      "serverUrl": "https://api.keenable.ai/mcp-public"
    }
  }
}
```

Then ask something that needs the live web.

## Tools

| Tool | What it does |
|---|---|
| `search_web_pages` | Ranked web results with an excerpt of each page, narrowed by site or publication date when needed. Optional `objective` (up to 1,000 characters) says what the search is for; Keenable ranks results by `query` and `objective` together. |
| `fetch_page_content` | Up to 20 URLs per call (10 without a key) as clean markdown, or only the part an extraction prompt asks for. |
| `create_monitor`, `list_monitors`, `get_monitor`, `update_monitor`, `trigger_monitor`, `delete_monitor`, `restore_monitor`, `get_deliveries` | Live Monitors: standing searches whose new matching pages arrive as deliveries. Listed only on a server added with an API key (below). |

## Skills

| Skill | What it does |
|---|---|
| `keenable-search` | Web searches: writing the query and objective, date and site filters, citing. |
| `keenable-fetch` | Reading pages: batching URLs, extraction prompts, live reads. |
| `keenable-monitors` | Watching a topic: reusing or creating a monitor, schedules, reading deliveries. Needs the keyed server. |

## Example prompts

```text
Find the release notes for the libraries in this project since our pinned
versions and list the breaking changes.
```

```text
Search github.com for reports of this error from the last 30 days and tell me
whether there is a known fix.
```

```text
Research the leading agent observability tools and compare them in a table,
with a source for every claim.
```

## Monitors and higher rate limits

The plugin sends no credentials, so it runs on Keenable's shared public tier
([rate limits](https://docs.keenable.ai/rate-limits)) and has no monitor tools.
To use your own Keenable account, with its limits and Live Monitors, get an API key from the [console](https://app.keenable.ai/console) and
add the server with it in `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "keenable-account": {
      "serverUrl": "https://api.keenable.ai/mcp-public",
      "headers": {
        "X-API-Key": "keen_<your_key>"
      }
    }
  }
}
```

The search and fetch skills work with either server; the monitors skill needs the
keyed one.

## Data and security

The plugin talks only to `https://api.keenable.ai/mcp-public` over HTTPS. Search
queries, the optional search `objective`, requested URLs and, on the keyed server,
monitor settings are sent to Keenable, along with an
`X-Keenable-Title` header (`antigravity` or `gemini-cli`) that identifies the
plugin's traffic. It sends no credentials unless you add the keyed server, runs no local code or shell commands,
and reads no local files. See the [privacy policy](https://keenable.ai/privacy).

## Resources

- [Keenable](https://keenable.ai)
- [Documentation](https://docs.keenable.ai/integrations/antigravity)
- [Support](https://keenable.ai/contact)

## License

MIT
