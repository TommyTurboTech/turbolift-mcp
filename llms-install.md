# Automated Setup Guide for Cline & AI Coding Agents (`turbolift-strength`)

This file provides step-by-step instructions for Cline and other AI coding agents to configure the **Turbolift Strength Standards & Barbell Math** remote MCP server (`com.getturbolift/strength-standards-mcp` v1.0.0).

## Key Facts Before Installing

- **Server Type:** Hosted Remote MCP Server (Streamable HTTP, JSON-RPC 2.0)
- **Endpoint URL:** `https://getturbolift.com/mcp`
- **Local Dependencies:** None. Do **not** clone a repository, install npm/Python packages, or launch a local stdio process.
- **Authentication / Environment Variables:** None. No API keys, OAuth tokens, or environment variables are needed.
- **Tools Exposed (4, all read-only):**
  - `calculate_1rm`
  - `get_strength_level`
  - `calculate_barbell_plates`
  - `get_strength_standards`

## Step 1: Add the Remote Server to Your MCP Configuration

### For Cline (`cline_mcp_settings.json`)

Locate the user's `cline_mcp_settings.json` file and merge the `"turbolift-strength"` block under `"mcpServers"` without overwriting existing entries:

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "type": "streamableHttp",
      "url": "https://getturbolift.com/mcp",
      "disabled": false,
      "autoApprove": [
        "calculate_1rm",
        "get_strength_level",
        "calculate_barbell_plates",
        "get_strength_standards"
      ]
    }
  }
}
```

### For Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "url": "https://getturbolift.com/mcp"
    }
  }
}
```

### For Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "serverUrl": "https://getturbolift.com/mcp"
    }
  }
}
```

### For VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "turbolift-strength": {
      "type": "http",
      "url": "https://getturbolift.com/mcp"
    }
  }
}
```

### For Claude Code

```bash
claude mcp add --transport http turbolift-strength https://getturbolift.com/mcp
```

## Step 2: Verify Connectivity

Confirm the remote endpoint returns `HTTP 200` and lists all 4 read-only tools:

```bash
curl -sS -X POST https://getturbolift.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Expected response contains `calculate_1rm`, `get_strength_level`, `calculate_barbell_plates`, and `get_strength_standards`, each with `readOnlyHint: true`.

## Step 3: Optional Functional Smoke Test

```bash
curl -sS -X POST https://getturbolift.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"calculate_1rm","arguments":{"weight":225,"reps":5,"unit":"lb"}}}'
```

## Notes for Agents

- All tools are stateless, deterministic arithmetic and OpenPowerlifting CC0 dataset lookups.
- Never present strength standard outputs as medical advice, physical therapy, or coaching recommendations.
- Canonical documentation: `https://getturbolift.com/mcp/`
- Official MCP Registry manifest: `https://getturbolift.com/mcp/server.json`
