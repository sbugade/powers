---
name: "alchemy"
displayName: "Figma to Code with Alchemy"
description: "Generate production-ready code from Figma designs using Amazon's internal Alchemy API - supports React, Storm UI, HTML, Ink, Kata, Polaris, and Stencil output formats"
keywords: ["figma", "design", "code", "react", "storm-ui", "html", "alchemy", "ui", "component", "frontend", "ink", "kata", "polaris", "stencil"]
author: "Amazon"
---

# Figma to Code with Alchemy

This power converts Figma mockups and designs into production-ready code using Amazon's internal Alchemy API.

## Authentication Setup

This tool requires a Figma API token to access Figma designs.

### Step 1: Get Your Figma API Token

1. Go to [Figma Developer Settings](https://www.figma.com/developers/api#access-tokens)
2. Generate a personal access token

### Step 2: Configure the Token

**Option A - Environment Variable:**
```bash
export FIGMA_API_TOKEN=your-figma-token-here
```

**Option B - Config File:**
Create or edit the config file at `~/.amazon-internal-mcp-server/.env`:
```
FIGMA_API_TOKEN=your-figma-token-here
```

## Usage

Use the `figma_to_code` tool to generate code from a Figma design URL:

```
figma_to_code({
  figmaUrl: "https://www.figma.com/design/abc123/Button?node-id=1-2",
  outputFormat: "react"
})
```

## Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `figmaUrl` | Yes | Valid Figma URL containing the design to convert |
| `outputFormat` | No | Output format (default: `react`) |

## Supported Output Formats

- `react` - TypeScript functional components with modern React patterns and hooks
- `storm-ui` - Storm UI component library format with theming support
- `html` - Semantic HTML5 with embedded CSS3 styling
- `ink` - Components for Ink CLI terminal applications
- `kata` - Amazon's internal Kata design system components
- `polaris` - Shopify's Polaris design system components
- `stencil` - Framework-agnostic web components

## Best Practices

- Treat generated code as a starting point, not final production code
- Replace inline styles with your project's design system tokens
- Reuse existing components from your codebase
- Validate the final UI against the Figma design for visual parity
- Complex interactions may require manual implementation

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Authentication errors | Verify your Figma API token is correctly configured |
| Invalid URL errors | Ensure the Figma URL is properly formatted and accessible |
| Generation failures | Check API service availability and network connectivity |
