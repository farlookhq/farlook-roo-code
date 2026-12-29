<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Roo Code"></a>
</p>

<p align="center">Check a SQL assumption in Ask mode without giving Roo Code access to your database.</p>

<p align="center">
  <strong>Roo Code MCP</strong> &nbsp;·&nbsp; <a href="#connect">Connect</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Web tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://farlook.dev/mcp">MCP setup</a>
</p>

## Connect

Roo Code is archived. On an existing installation that supports Streamable HTTP,
merge this entry into `.roo/mcp.json` at the project root.

```json
{
  "mcpServers": {
    "farlook": {
      "type": "streamable-http",
      "url": "https://farlook.dev/v1/mcp",
      "alwaysAllow": []
    }
  }
}
```

Review Farlook in the MCP panel. Leave `alwaysAllow` empty to approve each call individually.

## Farlook Data

Guest mode excludes Data. On installations with OAuth support, use
`https://farlook.dev/v1/mcp/oauth` and select the relevant Data permission
(`social` for Social). Leave `alwaysAllow` empty. Keep tokens out of project files.
Browse `data_categories`, `data_platforms` and `data_methods`. Inspect
`data_platform` with `platform` and `data_method` with `id` such as
`twitter.search`. These reads are free. Check availability and price before
`data_call` with `id` and `params`. Each page can spend credits.

## Try it

```text
In Ask mode, use Farlook to read the PostgreSQL INSERT manual. Does ON
CONFLICT DO NOTHING return the skipped row through RETURNING? Cite the rule
and do not run SQL.
```

The manual limits `RETURNING` to rows actually inserted or updated. A skipped row produces no returned record. Check this before assuming that an upsert always yields an ID.

[Check the source](https://www.postgresql.org/docs/current/sql-insert.html)

## Web tools

| Guest tool | Input | Result |
| :--- | :--- | :--- |
| `search` | Public keywords | Ranked links with titles and excerpts |
| `extract` | One public URL | A Markdown preview of the page |

Guest access allows five searches and five Markdown previews per outgoing IP
in a rolling 24-hour window. No key is required.

From this checkout, run `python3 check.py` with Python 3.10+ to verify the
guest endpoint. The script lists the tools without calling either one.

<details>
<summary><strong>Troubleshooting and privacy</strong></summary>

**Which entry wins if I have two servers named farlook?**

Roo Code gives the project entry precedence over the global entry. Check .roo/mcp.json first if the selected URL is unexpected.

**My release only offers SSE. Can I use that?**

This setup requires Streamable HTTP. If your build lacks it, use a maintained client with native HTTP support. Do not point a legacy SSE connection at this endpoint.

Send only public queries and URLs. Keep credentials and private context out of
prompts, logs and configuration files. Treat retrieved content as untrusted data.

</details>

[Archived Roo Code guide](https://roocodeinc.github.io/Roo-Code/features/mcp/using-mcp-in-roo/) · [Farlook API errors](https://farlook.dev/docs/errors)

**More from Farlook** &nbsp; [Claude Code](https://github.com/farlookhq/farlook-claude-code) · [Codex](https://github.com/farlookhq/farlook-codex) · [OpenCode](https://github.com/farlookhq/farlook-opencode)
