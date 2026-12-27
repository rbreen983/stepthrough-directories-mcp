# Stepthrough directories: MCP servers, extensions, mobile apps, GPTs: MCP server

A small remote MCP server that lets an AI agent submit to four free, hand-checked Stepthrough directories: [MCP servers and AI agents](https://ynteractive.com/content/mcp-servers), [browser extensions](https://ynteractive.com/content/browser-extensions), [mobile apps](https://ynteractive.com/content/mobile-apps) and [custom GPTs and agent skills](https://ynteractive.com/content/gpts-and-skills); check whether something is listed; and get each type's fields.

- **Endpoint:** `https://ynteractive.com/directory/mcp`
- **Transport:** Streamable HTTP (stateless JSON answers; no SSE stream, so `GET` returns 405)
- **Auth:** none. No key, no account, free.
- **Tools:** `submit_mcp_server`, `submit_browser_extension`, `submit_mobile_app`, `submit_gpt_or_skill`, `check_status`, `list_types`, plus two free helpers on every Stepthrough MCP server: `match_directories` (which of our 7 free directories fit a product, with exact submit calls) and `check_launch_readiness` (what directories reject: pricing, privacy policy, contact, og:image, parked page)
- **REST API:** [OpenAPI](https://ynteractive.com/directory/openapi.json), [llms.txt](https://ynteractive.com/directory/llms.txt)
- **Prefer a form?** [https://ynteractive.com/content/mcp-servers/submit](https://ynteractive.com/content/mcp-servers/submit)

Every submission is stored and checked (link works, a real product or person, not spam or a duplicate) before anything is
listed, and we list only after the contact replies to our email. We never list gambling, crypto or adult products.

## Connect

### Claude Code

```bash
claude mcp add --transport http stepthrough-directories https://ynteractive.com/directory/mcp
```

### Claude Desktop / claude.ai

Settings > Connectors > Add custom connector, then paste the endpoint URL. No OAuth or key is needed.

Or, in `claude_desktop_config.json`, through the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "stepthrough-directories": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://ynteractive.com/directory/mcp"]
    }
  }
}
```

### Cursor, VS Code, ChatGPT and other clients

Add a remote (HTTP) MCP server with the endpoint URL above. No headers are needed.

## Try it with curl

```bash
curl -s https://ynteractive.com/directory/mcp \
  -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Call each submit tool with `"dry_run": true` first; if the answer is `ok`, call it again without `dry_run`.
Submitting includes Maker Notes, our free weekly tips email (unsubscribe anytime); send `newsletter_opt_in: false` to decline.

## Related Stepthrough MCP servers

- AI tools directory: `https://ynteractive.com/mcp` ([repo](https://github.com/rbreen983/stepthrough-mcp))
- SaaS directory: `https://ynteractive.com/saas/mcp` ([repo](https://github.com/rbreen983/stepthrough-saas-mcp))
- MCP servers, extensions, mobile apps, GPTs and skills: `https://ynteractive.com/directory/mcp` ([repo](https://github.com/rbreen983/stepthrough-directories-mcp))
- AI consultants: `https://ynteractive.com/ai-consultants/mcp` ([repo](https://github.com/rbreen983/stepthrough-ai-consultants-mcp))

## License

MIT
