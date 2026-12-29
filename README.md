# Turbolift Strength Standards & Barbell Math MCP Server

Remote Model Context Protocol (MCP) server manifest, setup guide, and tool documentation for **Turbolift Strength Standards & Barbell Math** (`com.getturbolift/strength-standards-mcp` v1.0.0) from [Turbolift](https://getturbolift.com/).

- **Hosted Remote MCP Endpoint:** `https://getturbolift.com/mcp` (Streamable HTTP, JSON-RPC 2.0, stateless, free, zero auth)
- **Interactive Docs:** [https://getturbolift.com/mcp/](https://getturbolift.com/mcp/)
- **Official MCP Registry:** [com.getturbolift/strength-standards-mcp](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.getturbolift%2Fstrength-standards-mcp) (`v1.0.0`, active)
- **Registry Manifest (`server.json`):** [https://getturbolift.com/mcp/server.json](https://getturbolift.com/mcp/server.json) (mirrored in [`server.json`](./server.json))
- **Automated Agent Setup Guide:** [`llms-install.md`](./llms-install.md)
- **License:** MIT ([`LICENSE`](./LICENSE)); strength dataset under OpenPowerlifting CC0 Public Domain

## Overview

Turbolift's hosted Remote MCP server gives AI assistants deterministic barbell math and strength standards lookups without an API key, OAuth login, or local runtime installation. Every tool is read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`) and responds over Streamable HTTP with CORS enabled.

### OpenPowerlifting CC0 Attribution

Squat, bench press, and deadlift tier cutoffs (Starter through Elite) are computed directly from **323,617 drug-tested raw adult full-power lifters** in the [OpenPowerlifting](https://www.openpowerlifting.org/) CC0 Public Domain dataset (snapshot `2026-12-19`). Overhead press cutoffs are transparently derived at 65% of raw bench press thresholds because overhead press is not a full-power competition lift.

## Available Read-Only Tools (4)

| Tool | Inputs | Description |
|---|---|---|
| `calculate_1rm` | `weight` (required), `reps` (1 to 20, required), `unit` (`lb` or `kg`, default `lb`) | Compute Epley and Brzycki estimated one-rep max plus a loadable working-set percentage table from 95% down to 60% in lb or kg. |
| `get_strength_level` | `lift` (`squat`, `bench_press`/`bench`, `deadlift`, `overhead_press`/`ohp`, required), `sex` (`men`/`male`, `women`/`female`, required), `bodyweight` (required), `weight` (required), `reps` (1 to 30, default 1), `unit` (`lb` or `kg`), `bodyweight_unit` (optional) | Evaluate strength tier (Starter through Elite), progress inside the tier, percent of competitor median, and suggested next loadable set, plus a deep link to `https://getturbolift.com/level`. |
| `calculate_barbell_plates` | `target_weight` (required), `unit` (`lb` or `kg`, default `lb`), `bar_weight` (default 45 lb or 20 kg), `include_35_lb_plate` (default `true`), `include_micro_plates` (default `false`) | Compute exact per-side barbell plate loading for a target total weight using standard Olympic, women's, technique, squat, or custom bar weights. |
| `get_strength_standards` | `lift` (required), `sex` (default `men`), `bodyweight` (optional), `unit` (`lb` or `kg`, default `lb`) | Return full Starter (Beginner) through Elite cutoff tables in lb and kg across all nine OpenPowerlifting body weight classes or one specific bodyweight. |

## Client Setup (Zero Auth)

No API key, account, or local build step is required. Point your MCP client to `https://getturbolift.com/mcp`.

### Cline (`cline_mcp_settings.json`)

Add this entry inside `mcpServers` in your Cline MCP settings file (`cline_mcp_settings.json`):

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

### Claude.ai, Claude Desktop & Claude Code

- **Claude.ai:** Open `Settings -> Connectors -> Add custom connector`, enter `https://getturbolift.com/mcp`, and choose Authentication: None.
- **Claude Code CLI:**

```bash
claude mcp add --transport http turbolift-strength https://getturbolift.com/mcp
```

- **Claude Desktop (`claude_desktop_config.json`):**

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "url": "https://getturbolift.com/mcp"
    }
  }
}
```

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "url": "https://getturbolift.com/mcp"
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "turbolift-strength": {
      "serverUrl": "https://getturbolift.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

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

### ChatGPT (Custom MCP Connector / Developer Mode)

In `Settings -> Apps & Connectors -> Create`, configure:

```json
{
  "name": "Turbolift Strength Standards",
  "url": "https://getturbolift.com/mcp",
  "transport": "streamable-http",
  "authentication": "none"
}
```

## Quick `curl` Smoke Test

```bash
curl -sS -X POST https://getturbolift.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"calculate_barbell_plates","arguments":{"target_weight":225,"unit":"lb"}}}'
```

## Privacy & Scope Notice

- **Stateless & Zero Tracking:** This remote MCP server requires no authentication, sets no cookies, runs no analytics or user tracking, and stores no request payloads.
- **Math & Reference Aid Only:** All outputs are deterministic barbell arithmetic and public OpenPowerlifting CC0 dataset reference points. Turbolift is a workout and barbell math aid only, not medical advice, physical therapy, coaching, or a substitute for qualified professional guidance.

## Links

- Website: [https://getturbolift.com/](https://getturbolift.com/)
- Interactive MCP Documentation: [https://getturbolift.com/mcp/](https://getturbolift.com/mcp/)
- Official MCP Registry Entry: [com.getturbolift/strength-standards-mcp](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.getturbolift%2Fstrength-standards-mcp)
- Maintainer: AuraLogic Inc.
