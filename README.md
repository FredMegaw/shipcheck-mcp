# ShipCheck MCP

Deterministic **production launch** and **AI-visibility (GEO)** audit server for **Claude Code**, **Cursor**, **Windsurf**, and autonomous coding agents.

Zero local install required — connects directly over Streamable HTTP.

- **Live Web Playground:** https://shipcheck-mcp.shipcheck-hq.workers.dev
- **Remote MCP Endpoint:** `https://shipcheck-mcp.shipcheck-hq.workers.dev/mcp`
- **Transport:** Streamable HTTP (`streamable-http`)

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http shipcheck [https://shipcheck-mcp.shipcheck-hq.workers.dev/mcp](https://shipcheck-mcp.shipcheck-hq.workers.dev/mcp)
