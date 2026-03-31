---
name: "alchemy"
displayName: "Alchemy MCP"
description: "A vanilla MCP server that demonstrates MCP protocols — includes Figma-to-code generation via Alchemy API, math tools, and Amazon employee tenure/badge utilities"
keywords: ["figma", "design", "code", "react", "storm-ui", "html", "alchemy", "ui", "component", "frontend", "mcp"]
author: "Amazon"
---

# Alchemy MCP

A vanilla MCP server that demonstrates MCP protocols. It provides Figma-to-code generation, math utilities, and Amazon employee tools.

## Prerequisites

- Node.js 20 or later

## Installation

### Option A: Install from toolbox

```bash
export REGISTRY_NAME=<UPDATE THIS>
toolbox registry add s3://buildertoolbox-registry-${REGISTRY_NAME}-us-west-2/tools.json \
&& toolbox install alchemy-mcp
```

### Option B: Install from Brazil workspace

```bash
brazil ws create AlchemyMCP
cd AlchemyMCP
brazil ws use -p AlchemyMCP
cd src/AlchemyMCP
brazil-build
```

If using the workspace approach, update `mcp.json` to point to the built output:

```json
{
  "command": "node",
  "args": ["/<path-to-your-workspace>/src/AlchemyMCP/dist/index.js"]
}
```

## Authentication Setup (for Figma-to-Code)

The `alchemy` tool requires a Figma API token.

### Get Your Token

1. Go to [Figma Developer Settings](https://www.figma.com/developers/api#access-tokens)
2. Generate a personal access token

### Configure the Token

**Option A — Environment variable:**
```bash
export FIGMA_API_TOKEN=your-figma-token-here
```

**Option B — Config file:**
Create `~/.amazon-mcp-server/.env`:
```
FIGMA_API_TOKEN=your-figma-token-here
```

You can also set a custom config path via the `AMAZON_MCP_SERVER_CONFIG_PATH` environment variable.

## Tools

### alchemy

Generate React/HTML/Storm UI code from Figma designs via the Alchemy API.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `figma_url` | string | Yes | The Figma design URL to process |
| `design_system` | string | No | Design system to use (default: `storm-ui`) |

### divide

Divide two numbers.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dividend` | number | Yes | The number to be divided |
| `divisor` | number | Yes | The number to divide by (cannot be 0) |

### amazon-tenure

Query the Amazon tenure (in days) of a given employee.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `login` | string | Yes | Employee login/alias (8 characters or fewer) |

## Prompts

### amazon-employee-badge-color

Determines the badge color for an Amazon employee based on their tenure.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `login` | string | Yes | Employee login/alias |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Authentication errors | Verify your Figma API token is correctly configured |
| Invalid URL errors | Ensure the Figma URL is properly formatted and accessible |
| Server won't start | Ensure Node.js 20+ is installed and `alchemy-mcp` is on your PATH |
| Cline can't find node | If using `mise`, add [mise shims to PATH](https://mise.jdx.dev/ide-integration.html#adding-shims-to-path-default-shell) |
